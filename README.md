# valk-metrics

Prometheus and OpenMetrics instrumentation for [Valk](https://valk-lang.dev) services: counters,
gauges, histograms, streaming sliding-window quantile summaries, info, and stateset metrics with
labels, updated from any thread with atomics, written in Prometheus text exposition format 0.0.4
or OpenMetrics 1.0 (with exemplars and content negotiation). Includes an HTTP middleware with gzip
and format negotiation, in-flight request tracking, route labels, request/response size histograms,
custom collectors, Pushgateway client with basic/bearer auth, and process and GC metrics.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-metrics
```

## Example

```rust
use metrics
use valk.http

shared jobs: atomic metrics.Counter (metrics.counter("app_jobs_total", "Jobs handled, by queue.", .{ "queue" }))
shared queued: atomic metrics.Gauge (metrics.gauge("app_jobs_queued", "Jobs waiting to run."))
shared job_seconds: atomic metrics.Histogram (metrics.histogram("app_job_seconds", "Time spent per job."))

fn handler(req: http.Request) http.Response {
    let guard = queued.track_in_progress()
    defer guard.finish()
    let timer = job_seconds.start_timer()
    defer timer.observe()
    jobs.with(.{ "mail" }).inc()
    return http.Response.text("done")
}

fn main() {
    metrics.add_process_metrics()
    metrics.add_gc_metrics()

    let server = http.Server.new("0.0.0.0", 8080, handler)
    // Counts, times, and tracks in-flight requests, and answers GET /metrics (with gzip + OpenMetrics negotiation)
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

`metrics.counter`, `metrics.gauge`, `metrics.histogram`, `metrics.summary`, `metrics.info`, and
`metrics.state_set` register a metric in the default registry and return it as `atomic`, so every
thread can use it; keep it in a `shared` global as above, or pass it to the code that needs it. A
name can be registered once (histogram names also reserve `_bucket`, `_sum` and `_count`; summary
names reserve `_sum` and `_count`).

| | Methods |
|---|---|
| `Counter` | `inc()`, `add_u64(n)`, `add(amount)`, `try_add(amount)`, `inc_with_exemplar(labels)`, `add_with_exemplar(amount, labels)`, `value()`, `with(values)`, `try_with(values)`, `remove(values)`, `clear()`, `reset()`, `series_count()` |
| `Gauge` | `set(v)`, `inc()`, `dec()`, `add(v)`, `sub(v)`, `set_to_current_time()`, `track_in_progress()`, `track(fn)`, `value()`, `with(values)`, `try_with(values)`, `remove(values)`, `clear()`, `reset()`, `series_count()` |
| `Histogram` | `observe(v)`, `observe_with_exemplar(v, labels)`, `observe_since(start_ns)`, `start_timer()`, `time(fn)`, `count()`, `sum()`, `bucket_counts()`, `with(values)`, `try_with(values)`, `remove(values)`, `clear()`, `reset()`, `series_count()` |
| `Summary` | `observe(v)`, `observe_since(start_ns)`, `start_timer()`, `time(fn)`, `count()`, `sum()`, `quantile(q)`, `with(values)`, `try_with(values)`, `remove(values)`, `clear()`, `reset()`, `series_count()` |
| `Info` | `set(labels)`, `try_set(labels)`, `get()` |
| `StateSet` | `set(state)`, `try_set(state)`, `state()`, `states()`, `with(values)`, `try_with(values)`, `remove(values)`, `clear()`, `reset()`, `series_count()` |

Histograms take their upper bounds with `buckets:`; the default is `metrics.DEFAULT_BUCKETS`
(5 ms to 10 s), and `metrics.linear_buckets(start, width, count)`,
`metrics.exponential_buckets(start, factor, count)`, and
`metrics.exponential_buckets_range(min, max, count)` make others. `+Inf` is always added.

```rust
let sizes = metrics.histogram("app_upload_bytes", "Upload sizes.", buckets: metrics.exponential_buckets(1024, 4, 8))
let rpc_dur = metrics.summary("app_rpc_seconds", "RPC latency.", quantiles: .{ 0.5, 0.9, 0.95, 0.99 })
let build = metrics.info("app_build", "Build metadata.", Map[String]{ "version" => "1.0.0" })
let mode = metrics.state_set("app_mode", "Current mode.", .{ "starting", "ready", "draining" })
```

Summaries use a bounded time-bucketed reservoir sliding window (`max_age_ms`, `age_buckets`,
`max_samples`) so memory stays O(1) while quantiles reflect recent observations and `_sum`/`_count`
track lifetime totals.

### Timers & In-Progress Guards

- `let timer = h.start_timer(); defer timer.observe()` (also on `Summary`) measures monotonic
  elapsed seconds; `timer.observe()` is idempotent, `timer.elapsed()` reads elapsed time without
  observing, `timer.observe_with_exemplar(labels)` attaches an exemplar, and `timer.discard()`
  cancels a deferred observation.
- `h.time(fn() { ... })` and `s.time(fn() { ... })` take a `local fn` (zero closure allocation).
- `let guard = g.track_in_progress(); defer guard.finish()` increments on entry and decrements once
  on `finish()`; `g.track(fn() { ... })` runs a `local fn` while incremented.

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
- Call `remove(values)` to delete one series, `clear()` to remove all labeled series, or `reset()`
  (removes all series on a labeled parent, or zeroes the value on an unlabeled metric / child series).
- Call `metrics.clear_thread_cache()` to release thread-local cached series references on demand.

## Fallible Registration

For dynamic or plugin workloads where panicking is undesirable, every registration function has a
non-panicking `try_*` variant returning `!metrics.MetricsError`, plus `get_or_create_counter`,
`get_or_create_gauge`, `get_or_create_histogram`, `get_or_create_summary`,
`get_or_create_state_set`, and `unregister(name)` / `has(name)`:

```rust
let c = registry.try_counter("dynamic_events_total", "Events.", .{ "kind" }, max_series: 500) ! {
    // handle MetricsError
}
```

## Prometheus 0.0.4 & OpenMetrics 1.0

- `metrics.text()` / `registry.text()` encode Prometheus text exposition format 0.0.4 (`CONTENT_TYPE`).
- `metrics.openmetrics()` / `registry.openmetrics()` encode OpenMetrics 1.0
  (`OPENMETRICS_CONTENT_TYPE`) with `_total` normalization, native `info` and `stateset` types,
  `# UNIT`, recorded exemplars, and `# EOF`.
- `registry.encode(format)`, `registry.write_buffer(buf, format)`, `registry.encode_into(out, format)`
  (returns byte count, fast-paths `ByteBuffer`), and `registry.write(out, format)` support both
  `Format.prometheus` and `Format.openmetrics`.

## Simple vs High-Performance APIs

| Use case | Simple API | High-performance API |
|---|---|---|
| Incrementing counters | `c.inc()`, `c.add(n)` | `c.add_u64(n)` (direct integer atomic fast path; exact 64-bit output) |
| Labeled updates | `c.with(.{ "GET", "200" }).inc()` | Hold child handle (`let ok = c.with(...)`) once; zero lookup cost |
| Scraping / formatting | `metrics.text()`, `metrics.openmetrics()` | `registry.write_buffer(buf)` (reuse a `ByteBuffer`) or `registry.encode_into(out)` (streams in 4 KiB chunks) |
| Dynamic metrics | `gauge_fn`, `gauge_fn_labeled` | `collect_fn` / `Collector` writing directly to `metrics.Encoder` |

## Serving & Pushgateway

- `server.add_middleware(metrics.middleware())` counts requests in `http_requests_total`, times
  them in `http_request_duration_seconds`, tracks active requests in `http_requests_in_flight`,
  and answers `GET`/`HEAD /metrics` with automatic gzip and OpenMetrics/Prometheus `Accept`
  negotiation. Options: `registry`, `path` (`""` serves nothing), `buckets`, `gzip` (`true`),
  `prefix`, `route` (bounded route label callback), `format` (force Prometheus or OpenMetrics),
  `skip` (bypass instrumentation for e.g. `/healthz`), and `measure_sizes` (adds
  `http_request_size_bytes` and `http_response_size_bytes` histograms).
- `metrics.handler(registry, gzip, format)` is a standalone handler for a router or dedicated
  server: `router.add("GET", "/metrics", metrics.handler())`.
- `metrics.push(...)`, `metrics.push_add(...)`, `metrics.delete_pushed(...)`, and the reusable
  `metrics.Pusher` client push or delete batch-job metrics on a Prometheus Pushgateway with
  grouping keys, `PushAuth.basic(user, pass)` / `PushAuth.bearer(token)`, custom headers, and
  optional OpenMetrics format.

`metrics.add_process_metrics()` adds `process_cpu_seconds_total`, `process_start_time_seconds`,
`process_resident_memory_bytes`, `process_virtual_memory_bytes`, `process_open_fds`,
`process_max_fds`, and `process_threads`. `metrics.add_gc_metrics()` adds `valk_gc_heap_bytes`,
`valk_gc_heap_peak_bytes`, `valk_gc_shared_pause_last_seconds`, and
`valk_gc_shared_pause_max_seconds`.

## Registries

`metrics.Registry.new(namespace, subsystem, const_labels)` creates a registry with optional metric
name prefixing and constant labels attached to every sample. Use `registry.sub_registry(prefix, const_labels)`
for a scoped view sharing the same underlying storage and duplicate detection, or
`registry.merge(other)` / `registry.try_merge(other)` to combine separate registries with
all-or-nothing collision checking.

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

Native (sparse exponential) histograms and the protobuf exposition format.
Process metrics other than the start time are only read on Linux.

## Development

`make test` runs the suite, `make example` runs the example, `make bench` the benchmarks,
`make lint` checks the sources and `make docs` regenerates the API documentation.
`make check-format` checks the output with Python's `prometheus_client` parser, and with
`promtool check metrics` when it is installed.

## License

[MIT](LICENSE).
