# valk-metrics

Fast, lock-free Prometheus and OpenMetrics instrumentation for [Valk](https://valk-lang.dev) — counters, gauges, histograms, summaries, HTTP middleware, and Pushgateway support in pure Valk.

**[Example](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-metrics
```

## Quick start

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
    // Tracks request count, latency, and in-flight requests, and serves GET /metrics
    server.add_middleware(metrics.middleware())
    server.start() !!
}
```

`curl localhost:8080/metrics`:

```text
# HELP app_jobs_total Jobs handled, by queue.
# TYPE app_jobs_total counter
app_jobs_total{queue="mail"} 1
# HELP http_requests_total HTTP requests answered, by method and status code.
# TYPE http_requests_total counter
http_requests_total{method="GET",status="200"} 1
# HELP http_requests_in_flight Current number of HTTP requests being served.
# TYPE http_requests_in_flight gauge
http_requests_in_flight 0
```

## Highlights

- **All core metric types** — Thread-safe `Counter`, `Gauge`, `Histogram`, sliding-window quantile `Summary`, `Info`, and `StateSet`, plus `gauge_fn`/`counter_fn` callbacks and custom streaming `Collector`s.
- **Built for high concurrency** — Atomic updates with lock-free thread-local series caching (~1.3 ns/inc single-threaded, 225M/s across 4 threads).
- **Prometheus 0.0.4 & OpenMetrics 1.0** — Automatic `Accept` negotiation, gzip compression, `# UNIT`, exemplars, and reusable-buffer / streaming encoding.
- **Drop-in HTTP & Pushgateway** — `metrics.middleware()` instruments requests and serves `GET`/`HEAD /metrics`; `metrics.handler()` mounts on any router; `Pusher` pushes batch jobs with Basic/Bearer auth.
- **Cardinality & failure safety** — Bound label growth with `max_series`, remove or reset series on demand, and use non-panicking `try_*` / `get_or_create_*` registration for dynamic workloads.
- **Process, GC & scoped registries** — Built-in `add_process_metrics()`, `add_gc_metrics()`, `Registry.new(namespace, subsystem, const_labels)`, `sub_registry()`, and atomic `merge()`.

<details>
<summary><strong>Ergonomic vs. high-performance APIs</strong></summary>

| Use case | Ergonomic API | High-performance API |
| :--- | :--- | :--- |
| Incrementing counters | `c.inc()`, `c.add(n)` | `c.add_u64(n)` (integer atomic fast path; exact 64-bit output) |
| Labeled updates | `c.with(.{ "GET", "200" }).inc()` | Cache the child handle (`let ok = c.with(...)`) once; zero lookup cost |
| Scraping / formatting | `metrics.text()`, `metrics.openmetrics()` | `registry.write_buffer(buf)` (reuse `ByteBuffer`) or `registry.encode_into(out)` (4 KiB chunks) |
| Dynamic metrics | `gauge_fn`, `gauge_fn_labeled` | `collect_fn` / `Collector` writing directly to `metrics.Encoder` |
| Timing & guards | `start_timer()` / `track_in_progress()` | `h.time(local fn)` / `g.track(local fn)` (zero closure allocation) |

</details>

<details>
<summary><strong>Metric methods, HTTP options, Pushgateway & limitations</strong></summary>

| Type | Key methods |
| :--- | :--- |
| `Counter` | `inc()`, `add_u64(n)`, `add(amount)`, `try_add(amount)`, `inc_with_exemplar(labels)`, `add_with_exemplar(amount, labels)`, `value()`, `with(values)`, `try_with(values)`, `remove(values)`, `clear()`, `reset()`, `series_count()` |
| `Gauge` | `set(v)`, `inc()`, `dec()`, `add(v)`, `sub(v)`, `set_to_current_time()`, `track_in_progress()`, `track(fn)`, `value()`, `with(values)`, `try_with(values)`, `remove(values)`, `clear()`, `reset()`, `series_count()` |
| `Histogram` | `observe(v)`, `observe_with_exemplar(v, labels)`, `observe_since(start_ns)`, `start_timer()`, `time(fn)`, `count()`, `sum()`, `bucket_counts()`, `with(values)`, `try_with(values)`, `remove(values)`, `clear()`, `reset()`, `series_count()` |
| `Summary` | `observe(v)`, `observe_since(start_ns)`, `start_timer()`, `time(fn)`, `count()`, `sum()`, `quantile(q)`, `with(values)`, `try_with(values)`, `remove(values)`, `clear()`, `reset()`, `series_count()` |
| `Info` | `set(labels)`, `try_set(labels)`, `get()` |
| `StateSet` | `set(state)`, `try_set(state)`, `state()`, `states()`, `with(values)`, `try_with(values)`, `remove(values)`, `clear()`, `reset()`, `series_count()` |

- **Buckets & summaries**: `DEFAULT_BUCKETS` (5 ms–10 s), `linear_buckets`, `exponential_buckets`, `exponential_buckets_range` (`+Inf` always added). Summaries use a bounded time-bucketed reservoir (`max_age_ms`, `age_buckets`, `max_samples`).
- **Labels & registration**: Pass `max_series: N` to guard against cardinality explosions, `clear_thread_cache()` to release cached series handles, and `try_*` / `get_or_create_*` / `unregister(name)` / `has(name)` for dynamic metrics.
- **HTTP middleware options**: `registry`, `path` (`""` disables serving), `buckets`, `gzip` (`true`), `prefix`, `route` callback, `format` (`Format.prometheus` / `Format.openmetrics`), `skip` callback, and `measure_sizes` (`http_request_size_bytes` / `http_response_size_bytes`).
- **Pushgateway**: `metrics.push(...)`, `metrics.push_add(...)`, `metrics.delete_pushed(...)`, and reusable `metrics.Pusher` with grouping keys, `PushAuth.basic` / `PushAuth.bearer`, custom headers, and optional OpenMetrics format.
- **Process & GC metrics**: `add_process_metrics()` registers CPU, start time, RSS/VSZ memory, open/max FDs, and thread count; `add_gc_metrics()` registers `valk_gc_heap_bytes`, `valk_gc_heap_peak_bytes`, and shared GC pause metrics.
- **Not supported**: Native (sparse exponential) histograms, protobuf exposition format, and non-Linux process metrics other than start time.

</details>

<details>
<summary><strong>Benchmarks (vs. Prometheus Go client)</strong></summary>

Nanoseconds per call on each thread (all threads updating the same metric) and combined throughput on Ryzen 5 7600X (`make bench`), compared with `client_golang` 1.24.1 (Go 1.27.1):

| Operation | valk-metrics 1T | 4T | 8T | Go client 1T | 4T | 8T |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `counter.inc()` | 1.3 ns | 17.8 ns (225M/s) | 47.8 ns (167M/s) | 1.5 ns | 21.0 ns (190M/s) | 49.2 ns (162M/s) |
| `counter.add(0.5)` | 3.0 ns | 42.3 ns (94M/s) | 133 ns (60M/s) | 3.3 ns | 76.4 ns (52M/s) | 192 ns (41M/s) |
| `gauge.add(1)` | 3.0 ns | 46.4 ns (86M/s) | 184 ns (44M/s) | 3.2 ns | 68.9 ns (57M/s) | 189 ns (42M/s) |
| `histogram.observe()` | 6.9 ns | 73.9 ns (54M/s) | 185 ns (43M/s) | 6.7 ns | 249 ns (16M/s) | 552 ns (14M/s) |
| `with("GET", "200").inc()` | 27.1 ns | 64.0 ns (63M/s) | 113 ns (71M/s) | 28.5 ns | 232 ns (17M/s) | 409 ns (19M/s) |
| `with("GET", "200").observe()` | 31.4 ns | 145 ns (28M/s) | 321 ns (25M/s) | 36.7 ns | 270 ns (14M/s) | 478 ns (16M/s) |

</details>

## Development

```sh
make test          # Run the test suite
make lint          # Lint with --deny-warnings
make example       # Run the HTTP metrics example
make bench         # Run multithreaded benchmarks
make check-format  # Validate output with prometheus_client & promtool
make docs          # Regenerate docs/api.md and docs/api-full.md
```

## License

[MIT](LICENSE).
