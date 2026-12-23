# valk-metrics

Prometheus metrics for [Valk](https://valk-lang.dev) services: counters, gauges and histograms
with labels, updated from any thread with atomics, written in the text exposition format 0.0.4.
Includes an HTTP middleware with gzip negotiation, in-flight request tracking and route labels,
custom collectors, Pushgateway helpers, and process and GC metrics.

Requires Valk 0.9.1 or newer.

## Install

```
vman install github.com/0xlorenz/valk-metrics
```

## Example

```rust
use metrics
use valk.http
use valk.time

shared jobs: atomic metrics.Counter (metrics.counter("app_jobs_total", "Jobs handled, by queue.", .{ "queue" }))
shared queued: atomic metrics.Gauge (metrics.gauge("app_jobs_queued", "Jobs waiting to run."))
shared job_seconds: atomic metrics.Histogram (metrics.histogram("app_job_seconds", "Time spent per job."))

fn handler(req: http.Request) http.Response {
    let start = time.mono_ns()
    queued.inc()
    jobs.with(.{ "mail" }).inc()
    queued.dec()
    job_seconds.observe_since(start)
    return http.Response.text("done")
}

fn main() {
    metrics.add_process_metrics()
    metrics.add_gc_metrics()

    let server = http.Server.new("0.0.0.0", 8080, handler)
    // Counts, times, and tracks in-flight requests, and answers GET /metrics (with gzip)
    server.add_middleware(metrics.middleware())
    server.start() !!
}
```

`curl localhost:8080/metrics`:

```
# HELP app_jobs_total Jobs handled, by queue.
# TYPE app_jobs_total counter
app_jobs_total{queue="mail"} 1
...
# HELP http_requests_total HTTP requests answered, by method and status code.
# TYPE http_requests_total counter
http_requests_total{method="GET",status="200"} 1
# HELP http_request_duration_seconds Time spent answering HTTP requests, by method and status code.
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{method="GET",status="200",le="0.005"} 1
...
# HELP http_requests_in_flight Current number of HTTP requests being served.
# TYPE http_requests_in_flight gauge
http_requests_in_flight 0
```

## Metrics

`metrics.counter`, `metrics.gauge` and `metrics.histogram` register a metric in the default
registry and return it as `atomic`, so every thread can use it; keep it in a `shared` global as
above, or pass it to the code that needs it. A name can be registered once (histogram names also
reserve `_bucket`, `_sum` and `_count`).

| | Methods |
|---|---|
| `Counter` | `inc()`, `add_u64(n)`, `add(amount)`, `try_add(amount)`, `value()`, `with(values)`, `try_with(values)`, `remove(values)`, `reset()`, `series_count()` |
| `Gauge` | `set(v)`, `inc()`, `dec()`, `add(v)`, `sub(v)`, `set_to_current_time()`, `value()`, `with(values)`, `try_with(values)`, `remove(values)`, `reset()`, `series_count()` |
| `Histogram` | `observe(v)`, `observe_since(start_ns)`, `count()`, `sum()`, `bucket_counts()`, `with(values)`, `try_with(values)`, `remove(values)`, `reset()`, `series_count()` |

Histograms take their upper bounds with `buckets:`; the default is `metrics.DEFAULT_BUCKETS`
(5 ms to 10 s), and `metrics.linear_buckets(start, width, count)`,
`metrics.exponential_buckets(start, factor, count)`, and
`metrics.exponential_buckets_range(min, max, count)` make others. `+Inf` is always added.

```rust
let sizes = metrics.histogram("app_upload_bytes", "Upload sizes.", buckets: metrics.exponential_buckets(1024, 4, 8))
```

### Callback Metrics & Custom Collectors

`gauge_fn` and `counter_fn` take a callback that returns a scalar value on each scrape;
`gauge_fn_labeled` and `counter_fn_labeled` return an `Array[metrics.Sample]` for labeled series:

```rust
metrics.gauge_fn("app_cache_entries", "Entries in the cache.", fn() f64 { return cache_size() })
```

For dynamic multi-metric or zero-allocation collection, implement `metrics.Collector` and register
it with `register` / `try_register`, or pass a streaming callback to `collect_fn`:

```rust
metrics.collect_fn(.{ "db_pool_connections" }, fn(out: metrics.Encoder) {
    out.header("db_pool_connections", "Database pool connections.", "gauge")
    out.sample_u64("db_pool_connections", active_conns(), .{ "state" }, .{ "active" })
    out.sample_u64("db_pool_connections", idle_conns(), .{ "state" }, .{ "idle" })
})
```

The registry lock is released before collectors and callbacks run, so concurrent scrapes do not
serialize and callbacks cannot deadlock by querying the registry.

## Labels & Cardinality Safety

A metric with label names holds one series per combination of values; `with` returns it, and
creates it the first time:

```rust
let requests = metrics.counter("app_requests_total", "Requests.", .{ "method", "status" }, max_series: 1000)
requests.with(.{ "GET", "200" }).inc()

// Or keep the series and skip the lookup
let ok = requests.with(.{ "GET", "200" })
ok.inc()
```

A repeated `with` does not allocate and takes no lock: each thread keeps a bounded cache of the
series it used. Calling `inc()`/`value()`/`count()`/`sum()` on a metric that has labels, calling
`with()` on an unlabeled metric or already-labeled child series, or passing the wrong number of
values panics (use `try_with` for non-panicking lookups returning `MetricsError`).

- Pass `max_series: N` to bound cardinality against label-explosion DoS.
- Call `remove(values)` to delete one series or `reset()` to clear all labeled series (all threads'
  caches are invalidated automatically).
- Call `metrics.clear_thread_cache()` to release thread-local cached series references on demand.

## Fallible Registration

For dynamic or plugin workloads where panicking is undesirable, every registration function has a
non-panicking `try_*` variant returning `!metrics.MetricsError`, plus `get_or_create_counter`,
`get_or_create_gauge` and `get_or_create_histogram`, and `unregister(name)` / `has(name)`:

```rust
let c = registry.try_counter("dynamic_events_total", "Events.", .{ "kind" }, max_series: 500) ! {
    // handle MetricsError
}
```

## Simple vs High-Performance APIs

| Use case | Simple API | High-performance API |
|---|---|---|
| Incrementing counters | `c.inc()`, `c.add(n)` | `c.add_u64(n)` (direct integer atomic fast path; exact 64-bit output) |
| Labeled updates | `c.with(.{ "GET", "200" }).inc()` | Hold child handle (`let ok = c.with(...)`) once; zero lookup cost |
| Scraping / formatting | `metrics.text()`, `registry.text()` | `registry.write_buffer(buf)` (reuse a `ByteBuffer`) or `registry.write(out)` (streams in 4 KiB chunks) |
| Dynamic metrics | `gauge_fn`, `gauge_fn_labeled` | `collect_fn` / `Collector` writing directly to `metrics.Encoder` |

## Serving & Pushgateway

- `server.add_middleware(metrics.middleware())` counts requests in `http_requests_total`, times
  them in `http_request_duration_seconds`, tracks active requests in `http_requests_in_flight`,
  and answers `GET`/`HEAD /metrics` (with automatic gzip compression when the client sends
  `Accept-Encoding: gzip`). Options: `registry`, `path` (`""` serves nothing), `buckets`, `gzip`
  (`true` by default), `prefix`, and `route` (callback returning a bounded route label). Attaching
  middleware multiple times to the same registry with the same prefix reuses existing metrics.
  Methods outside the standard ones are counted as `other`. Static files and `fast` handlers do not
  pass through middleware.
- `metrics.handler(registry, gzip)` is a handler that answers with the metrics (with optional gzip
  negotiation), for a router or dedicated server: `router.add("GET", "/metrics", metrics.handler())`.
- `metrics.text()` and `registry.text()` return the text; `metrics.write_buffer(buf)` /
  `registry.write_buffer(buf)` reuse a `ByteBuffer`; `metrics.write(out)` / `registry.write(out)`
  stream directly to any `io.Writer`.
- `metrics.push(url, job, registry, grouping)`, `metrics.push_add(...)`, and
  `metrics.delete_pushed(...)` push or delete batch-job metrics on a Prometheus Pushgateway.

`metrics.add_process_metrics()` adds `process_cpu_seconds_total`, `process_start_time_seconds`,
`process_resident_memory_bytes`, `process_virtual_memory_bytes`, `process_open_fds` and
`process_max_fds`. `metrics.add_gc_metrics()` adds `valk_gc_heap_bytes`,
`valk_gc_heap_peak_bytes`, `valk_gc_shared_pause_last_seconds`, and
`valk_gc_shared_pause_max_seconds`.

## Registries

`metrics.Registry.new()` makes a separate set with the same methods as the module functions
(`counter`, `gauge`, `histogram`, `try_*`, `get_or_create_*`, `gauge_fn`, `counter_fn`,
`gauge_fn_labeled`, `counter_fn_labeled`, `register`, `collect_fn`, `unregister`, `has`,
`add_process_metrics`, `add_gc_metrics`, `text`, `write_buffer`, `write`). The middleware,
handler, and push helpers take one as an optional argument.

## Benchmarks

Nanoseconds per call on each thread, with all threads updating the same metric, and calls
per second of all threads together. Ryzen 5 7600X, `make bench`; the Prometheus Go client
(client_golang 1.24.1, Go 1.27.1) for reference.

| | valk-metrics 1 thread | 4 threads | 8 threads | Go client 1 thread | 4 threads | 8 threads |
|---|---|---|---|---|---|---|
| `counter.inc()` | 1.3 ns | 17.8 ns (225M/s) | 47.8 ns (167M/s) | 1.5 ns | 21.0 ns (190M/s) | 49.2 ns (162M/s) |
| `counter.add(0.5)` | 3.0 ns | 42.3 ns (94M/s) | 133 ns (60M/s) | 3.3 ns | 76.4 ns (52M/s) | 192 ns (41M/s) |
| `gauge.add(1)` | 3.0 ns | 46.4 ns (86M/s) | 184 ns (44M/s) | 3.2 ns | 68.9 ns (57M/s) | 189 ns (42M/s) |
| `histogram.observe()` | 6.9 ns | 73.9 ns (54M/s) | 185 ns (43M/s) | 6.7 ns | 249 ns (16M/s) | 552 ns (14M/s) |
| `with("GET", "200").inc()` | 27.1 ns | 64.0 ns (63M/s) | 113 ns (71M/s) | 28.5 ns | 232 ns (17M/s) | 409 ns (19M/s) |
| `with("GET", "200").observe()` | 31.4 ns | 145 ns (28M/s) | 321 ns (25M/s) | 36.7 ns | 270 ns (14M/s) | 478 ns (16M/s) |

## Not supported

Summaries (quantiles), exemplars, native histograms, and the OpenMetrics and protobuf formats.
Process metrics other than the start time are only read on Linux.

## Development

`make test` runs the suite, `make example` runs the example, `make bench` the benchmarks,
`make lint` checks the sources and `make docs` regenerates the API documentation.
`make check-format` checks the output with Python's `prometheus_client` parser, and with
`promtool check metrics` when it is installed.

## License

[MIT](LICENSE).
