
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// The `Content-Type` of the Prometheus text exposition format 0.0.4.
+ value CONTENT_TYPE ("text/plain; version=0.0.4; charset=utf-8")
// The bucket bounds a histogram gets when none are given, in seconds: from 5 ms to 10 s, the same as the official Prometheus clients.
+ value DEFAULT_BUCKETS (.{ 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10 )
// Default quantiles emitted by a `Summary`: p50, p90, p95, and p99.
+ value DEFAULT_QUANTILES (.{ 0.5, 0.9, 0.95, 0.99 )
// Default number of time buckets dividing a `Summary` sliding window.
+ value DEFAULT_SUMMARY_AGE_BUCKETS (5)
// Default sliding window duration for `Summary` quantiles (10 minutes in milliseconds).
+ value DEFAULT_SUMMARY_MAX_AGE_MS (600_000)
// Default maximum samples retained per time bucket via Algorithm R reservoir sampling.
+ value DEFAULT_SUMMARY_MAX_SAMPLES (1024)
// The `Content-Type` of the OpenMetrics 1.0 text exposition format.
+ value OPENMETRICS_CONTENT_TYPE ("application/openmetrics-text; version=1.0.0; charset=utf-8")
```

### CONTENT_TYPE

The `Content-Type` of the Prometheus text exposition format 0.0.4.

### DEFAULT_BUCKETS

The bucket bounds a histogram gets when none are given, in seconds: from 5 ms to 10 s,
the same as the official Prometheus clients.

### DEFAULT_QUANTILES

Default quantiles emitted by a `Summary`: p50, p90, p95, and p99.

### DEFAULT_SUMMARY_AGE_BUCKETS

Default number of time buckets dividing a `Summary` sliding window.

### DEFAULT_SUMMARY_MAX_AGE_MS

Default sliding window duration for `Summary` quantiles (10 minutes in milliseconds).

### DEFAULT_SUMMARY_MAX_SAMPLES

Default maximum samples retained per time bucket via Algorithm R reservoir sampling.

### OPENMETRICS_CONTENT_TYPE

The `Content-Type` of the OpenMetrics 1.0 text exposition format.

## Enums for 'main'

```js
// Exposition text format used when encoding metrics.
+ enum Format : u8 { prometheus, openmetrics }
```

### Format

Exposition text format used when encoding metrics.

- `prometheus`: Prometheus text exposition format 0.0.4 (`text/plain; version=0.0.4; charset=utf-8`).
- `openmetrics`: OpenMetrics 1.0.0 text format (`application/openmetrics-text; version=1.0.0; charset=utf-8`),
  which normalizes counter family names / `_total` suffixes, supports native `info` and `stateset`
  types, emits exemplars when recorded, and terminates with `# EOF`.

## Functions for 'main'

```js
// Adds the GC metrics to the default registry; see `Registry.add_gc_metrics`.
+ fn add_gc_metrics() void
// Adds the process metrics to the default registry; see `Registry.add_process_metrics`.
+ fn add_process_metrics() void
// Clears this thread's label lookup caches, releasing references to previously accessed labeled series.
+ fn clear_thread_cache() void
// Registers a callback collector in the default registry; see `Registry.collect_fn`.
+ fn collect_fn(names: local &[String], callback: atomic fn(Encoder)()) void
// Registers a counter in the default registry; see `Registry.counter`.
+ fn counter(name: String, help: String, labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic Counter
// Registers a callback counter in the default registry; see `Registry.counter_fn`.
+ fn counter_fn(name: String, help: String, callback: atomic fn()(f64)) void
// Registers a labeled callback counter in the default registry; see `Registry.counter_fn_labeled`.
+ fn counter_fn_labeled(name: String, help: String, labels: local &[String], callback: atomic fn()(Array[Sample])) void
// Deletes the metric group for `job` and optional `grouping` labels from a Prometheus Pushgateway at `base_url` (`DELETE`).
+ fn delete_pushed(base_url: String, job: String, grouping: ?Map[String] (null), headers: ?Headers (null), timeout_ms: uint (10000), auth: ?(PushAuth) (null)) void !PushError
// Returns the metrics of the default registry encoded in `format`.
+ fn encode(format: Format (Format.prometheus)) String
// Streams the metrics of the default registry to `out` and returns the byte count; see `Registry.encode_into`.
+ fn encode_into(out: Writer, format: Format (Format.prometheus)) uint !io:IoError
// Returns `count` bucket bounds: `start`, `start * factor`, `start * factor^2`, ...
+ fn exponential_buckets(start: f64, factor: f64, count: uint) Array[f64]
// Returns `count` exponentially spaced bucket bounds spanning from `min` to `max` inclusive.
+ fn exponential_buckets_range(min: f64, max: f64, count: uint) Array[f64]
// Registers a gauge in the default registry; see `Registry.gauge`.
+ fn gauge(name: String, help: String, labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic Gauge
// Registers a callback gauge in the default registry; see `Registry.gauge_fn`.
+ fn gauge_fn(name: String, help: String, callback: atomic fn()(f64)) void
// Registers a labeled callback gauge in the default registry; see `Registry.gauge_fn_labeled`.
+ fn gauge_fn_labeled(name: String, help: String, labels: local &[String], callback: atomic fn()(Array[Sample])) void
// Returns or creates a counter in the default registry; see `Registry.get_or_create_counter`.
+ fn get_or_create_counter(name: String, help: String, labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic Counter !MetricsError
// Returns or creates a gauge in the default registry; see `Registry.get_or_create_gauge`.
+ fn get_or_create_gauge(name: String, help: String, labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic Gauge !MetricsError
// Returns or creates a histogram in the default registry; see `Registry.get_or_create_histogram`.
+ fn get_or_create_histogram(name: String, help: String, labels: local &[String] (Array[String]{}), buckets: ?Array[f64] (null), max_series: uint (0)) atomic Histogram !MetricsError
// Returns or creates a stateset metric in the default registry; see `Registry.get_or_create_state_set`.
+ fn get_or_create_state_set(name: String, help: String, states: local &[String], labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic StateSet !MetricsError
// Returns or creates a summary in the default registry; see `Registry.get_or_create_summary`.
+ fn get_or_create_summary(name: String, help: String, labels: local &[String] (Array[String]{}), quantiles: ?Array[f64] (null), max_age_ms: uint (DEFAULT_SUMMARY_MAX_AGE_MS), age_buckets: uint (DEFAULT_SUMMARY_AGE_BUCKETS), max_samples: uint (DEFAULT_SUMMARY_MAX_SAMPLES), max_series: uint (0)) atomic Summary !MetricsError
// Returns an HTTP handler that answers with the metrics of `registry`, the default registry when not given.
+ fn handler(registry: ?atomic Registry (null), gzip: bool (true), format: ?Format (null)) atomic fn(Request)(Response)
// Returns `true` if `name` is registered in the default registry; see `Registry.has`.
+ fn has(name: String) bool
// Registers a histogram in the default registry; see `Registry.histogram`.
+ fn histogram(name: String, help: String, labels: local &[String] (Array[String]{}), buckets: ?Array[f64] (null), max_series: uint (0)) atomic Histogram
// Registers an info metric in the default registry; see `Registry.info`.
+ fn info(name: String, help: String, labels: ?Map[String] (null)) atomic Info
// Returns `count` bucket bounds: `start`, `start + width`, `start + 2 * width`, ...
+ fn linear_buckets(start: f64, width: f64, count: uint) Array[f64]
// Returns a middleware for `http.Server.add_middleware` that counts every request, tracks in-flight requests, times each request by method and status code (and optional `route` label), and answers `GET`/`HEAD <path>` with the metrics.
+ fn middleware(registry: ?atomic Registry (null), path: String ("/metrics"), buckets: ?Array[f64] (null), gzip: bool (true), prefix: String (""), route: ?atomic fn(Request)(String) (null), format: ?Format (null), skip: ?atomic fn(Request)(bool) (null), measure_sizes: bool (false)) atomic fn(Request, atomic fn(Request)(Response))(Response)
// Returns the metrics of the default registry in the OpenMetrics 1.0 text exposition format.
+ fn openmetrics() String
// Pushes all metrics of `registry` (the default registry when `null`) to a Prometheus Pushgateway at `base_url` under `job` and optional `grouping` labels, replacing any previously pushed metrics in that group (`PUT`).
+ fn push(base_url: String, job: String, registry: ?atomic Registry (null), grouping: ?Map[String] (null), headers: ?Headers (null), timeout_ms: uint (10000), auth: ?(PushAuth) (null), format: Format (Format.prometheus)) void !PushError
// Pushes all metrics of `registry` (the default registry when `null`) to a Prometheus Pushgateway at `base_url` under `job` and optional `grouping` labels, adding to or updating existing metrics in that group without deleting others (`POST`).
+ fn push_add(base_url: String, job: String, registry: ?atomic Registry (null), grouping: ?Map[String] (null), headers: ?Headers (null), timeout_ms: uint (10000), auth: ?(PushAuth) (null), format: Format (Format.prometheus)) void !PushError
// Registers a custom `Collector` in the default registry; see `Registry.register`.
+ fn register(collector: $T, names: local &[String]) void
// Registers a stateset metric in the default registry; see `Registry.state_set`.
+ fn state_set(name: String, help: String, states: local &[String], labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic StateSet
// Registers a summary in the default registry; see `Registry.summary`.
+ fn summary(name: String, help: String, labels: local &[String] (Array[String]{}), quantiles: ?Array[f64] (null), max_age_ms: uint (DEFAULT_SUMMARY_MAX_AGE_MS), age_buckets: uint (DEFAULT_SUMMARY_AGE_BUCKETS), max_samples: uint (DEFAULT_SUMMARY_MAX_SAMPLES), max_series: uint (0)) atomic Summary
// Returns the metrics of the default registry in the Prometheus text exposition format 0.0.4.
+ fn text() String
// Fallible version of `add_gc_metrics` on the default registry.
+ fn try_add_gc_metrics() void !MetricsError
// Fallible version of `add_process_metrics` on the default registry.
+ fn try_add_process_metrics() void !MetricsError
// Fallible version of `collect_fn` on the default registry; see `Registry.try_collect_fn`.
+ fn try_collect_fn(names: local &[String], callback: atomic fn(Encoder)()) void !MetricsError
// Fallible version of `counter` on the default registry; see `Registry.try_counter`.
+ fn try_counter(name: String, help: String, labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic Counter !MetricsError
// Fallible version of `counter_fn` on the default registry; see `Registry.try_counter_fn`.
+ fn try_counter_fn(name: String, help: String, callback: atomic fn()(f64)) void !MetricsError
// Fallible version of `counter_fn_labeled` on the default registry; see `Registry.try_counter_fn_labeled`.
+ fn try_counter_fn_labeled(name: String, help: String, labels: local &[String], callback: atomic fn()(Array[Sample])) void !MetricsError
// Fallible version of `gauge` on the default registry; see `Registry.try_gauge`.
+ fn try_gauge(name: String, help: String, labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic Gauge !MetricsError
// Fallible version of `gauge_fn` on the default registry; see `Registry.try_gauge_fn`.
+ fn try_gauge_fn(name: String, help: String, callback: atomic fn()(f64)) void !MetricsError
// Fallible version of `gauge_fn_labeled` on the default registry; see `Registry.try_gauge_fn_labeled`.
+ fn try_gauge_fn_labeled(name: String, help: String, labels: local &[String], callback: atomic fn()(Array[Sample])) void !MetricsError
// Fallible version of `histogram` on the default registry; see `Registry.try_histogram`.
+ fn try_histogram(name: String, help: String, labels: local &[String] (Array[String]{}), buckets: ?Array[f64] (null), max_series: uint (0)) atomic Histogram !MetricsError
// Fallible version of `info` on the default registry; see `Registry.try_info`.
+ fn try_info(name: String, help: String, labels: ?Map[String] (null)) atomic Info !MetricsError
// Fallible version of `register` on the default registry; see `Registry.try_register`.
+ fn try_register(collector: $T, names: local &[String]) void !MetricsError
// Fallible version of `state_set` on the default registry; see `Registry.try_state_set`.
+ fn try_state_set(name: String, help: String, states: local &[String], labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic StateSet !MetricsError
// Fallible version of `summary` on the default registry; see `Registry.try_summary`.
+ fn try_summary(name: String, help: String, labels: local &[String] (Array[String]{}), quantiles: ?Array[f64] (null), max_age_ms: uint (DEFAULT_SUMMARY_MAX_AGE_MS), age_buckets: uint (DEFAULT_SUMMARY_AGE_BUCKETS), max_samples: uint (DEFAULT_SUMMARY_MAX_SAMPLES), max_series: uint (0)) atomic Summary !MetricsError
// Removes a metric or collector from the default registry; see `Registry.unregister`.
+ fn unregister(name: String) bool
// Streams the metrics of the default registry to `out`; see `Registry.write`.
+ fn write(out: Writer, format: Format (Format.prometheus)) void !io:IoError
// Appends the metrics of the default registry to `out`; see `Registry.write_buffer`.
+ fn write_buffer(out: ByteBuffer, format: Format (Format.prometheus)) uint
```

### add_gc_metrics

Adds the GC metrics to the default registry; see `Registry.add_gc_metrics`.

### add_process_metrics

Adds the process metrics to the default registry; see `Registry.add_process_metrics`.

### clear_thread_cache

Clears this thread's label lookup caches, releasing references to previously accessed
labeled series.

Useful after discarding temporary registries on a long-lived thread.

### collect_fn

Registers a callback collector in the default registry; see `Registry.collect_fn`.

### counter

Registers a counter in the default registry; see `Registry.counter`.

### counter_fn

Registers a callback counter in the default registry; see `Registry.counter_fn`.

### counter_fn_labeled

Registers a labeled callback counter in the default registry; see `Registry.counter_fn_labeled`.

### delete_pushed

Deletes the metric group for `job` and optional `grouping` labels from a Prometheus
Pushgateway at `base_url` (`DELETE`).

### encode

Returns the metrics of the default registry encoded in `format`.

### encode_into

Streams the metrics of the default registry to `out` and returns the byte count;
see `Registry.encode_into`.

### exponential_buckets

Returns `count` bucket bounds: `start`, `start * factor`, `start * factor^2`, ...

Panics when `start <= 0`, `factor <= 1`, inputs are not finite, or bounds overflow
to infinity.

### exponential_buckets_range

Returns `count` exponentially spaced bucket bounds spanning from `min` to `max`
inclusive.

Requires `count >= 2`, finite `min > 0`, and finite `max > min`.

### gauge

Registers a gauge in the default registry; see `Registry.gauge`.

### gauge_fn

Registers a callback gauge in the default registry; see `Registry.gauge_fn`.

### gauge_fn_labeled

Registers a labeled callback gauge in the default registry; see `Registry.gauge_fn_labeled`.

### get_or_create_counter

Returns or creates a counter in the default registry; see `Registry.get_or_create_counter`.

### get_or_create_gauge

Returns or creates a gauge in the default registry; see `Registry.get_or_create_gauge`.

### get_or_create_histogram

Returns or creates a histogram in the default registry; see `Registry.get_or_create_histogram`.

### get_or_create_state_set

Returns or creates a stateset metric in the default registry; see `Registry.get_or_create_state_set`.

### get_or_create_summary

Returns or creates a summary in the default registry; see `Registry.get_or_create_summary`.

### handler

Returns an HTTP handler that answers with the metrics of `registry`, the default
registry when not given.

When `gzip` is `true` (the default) and the client sends `Accept-Encoding: gzip`, the
response body is gzip-compressed with `Content-Encoding: gzip`.
When `format` is `null` (the default), negotiates OpenMetrics 1.0 vs Prometheus 0.0.4
from the request's `Accept` header (defaulting to Prometheus 0.0.4).

```valk
router.add("GET", "/metrics", metrics.handler())
```

### has

Returns `true` if `name` is registered in the default registry; see `Registry.has`.

### histogram

Registers a histogram in the default registry; see `Registry.histogram`.

### info

Registers an info metric in the default registry; see `Registry.info`.

### linear_buckets

Returns `count` bucket bounds: `start`, `start + width`, `start + 2 * width`, ...

Panics when `start` or `width` is not finite, when `width <= 0`, or when bounds
overflow to infinity.

### middleware

Returns a middleware for `http.Server.add_middleware` that counts every request,
tracks in-flight requests, times each request by method and status code (and optional
`route` label), and answers `GET`/`HEAD <path>` with the metrics.

It registers (or reuses if already present) `<prefix>http_requests_total` (counter),
`<prefix>http_request_duration_seconds` (histogram with `buckets`, `DEFAULT_BUCKETS`
when not given), and `<prefix>http_requests_in_flight` (gauge) in `registry` (the
default registry when not given). Requests for `path` are not counted; an empty `path`
serves no metrics.

Optional settings:
- `route`: callback returning a bounded route label (e.g. `"/users/:id"`).
- `format`: force `Format.prometheus` or `Format.openmetrics`, or `null` to negotiate via `Accept`.
- `skip`: callback returning `true` for requests that should bypass instrumentation (e.g. `/healthz`).
- `measure_sizes`: when `true`, also records `<prefix>http_request_size_bytes` and
  `<prefix>http_response_size_bytes` histograms.

```valk
server.add_middleware(metrics.middleware())
```

### openmetrics

Returns the metrics of the default registry in the OpenMetrics 1.0 text exposition format.

### push

Pushes all metrics of `registry` (the default registry when `null`) to a Prometheus
Pushgateway at `base_url` under `job` and optional `grouping` labels, replacing any
previously pushed metrics in that group (`PUT`).

Throws `PushError` on invalid `job`/label names, transport errors, or non-2xx HTTP
responses.

### push_add

Pushes all metrics of `registry` (the default registry when `null`) to a Prometheus
Pushgateway at `base_url` under `job` and optional `grouping` labels, adding to or
updating existing metrics in that group without deleting others (`POST`).

### register

Registers a custom `Collector` in the default registry; see `Registry.register`.

### state_set

Registers a stateset metric in the default registry; see `Registry.state_set`.

### summary

Registers a summary in the default registry; see `Registry.summary`.

### text

Returns the metrics of the default registry in the Prometheus text exposition format 0.0.4.

### try_add_gc_metrics

Fallible version of `add_gc_metrics` on the default registry.

### try_add_process_metrics

Fallible version of `add_process_metrics` on the default registry.

### try_collect_fn

Fallible version of `collect_fn` on the default registry; see `Registry.try_collect_fn`.

### try_counter

Fallible version of `counter` on the default registry; see `Registry.try_counter`.

### try_counter_fn

Fallible version of `counter_fn` on the default registry; see `Registry.try_counter_fn`.

### try_counter_fn_labeled

Fallible version of `counter_fn_labeled` on the default registry; see `Registry.try_counter_fn_labeled`.

### try_gauge

Fallible version of `gauge` on the default registry; see `Registry.try_gauge`.

### try_gauge_fn

Fallible version of `gauge_fn` on the default registry; see `Registry.try_gauge_fn`.

### try_gauge_fn_labeled

Fallible version of `gauge_fn_labeled` on the default registry; see `Registry.try_gauge_fn_labeled`.

### try_histogram

Fallible version of `histogram` on the default registry; see `Registry.try_histogram`.

### try_info

Fallible version of `info` on the default registry; see `Registry.try_info`.

### try_register

Fallible version of `register` on the default registry; see `Registry.try_register`.

### try_state_set

Fallible version of `state_set` on the default registry; see `Registry.try_state_set`.

### try_summary

Fallible version of `summary` on the default registry; see `Registry.try_summary`.

### unregister

Removes a metric or collector from the default registry; see `Registry.unregister`.

### write

Streams the metrics of the default registry to `out`; see `Registry.write`.

### write_buffer

Appends the metrics of the default registry to `out`; see `Registry.write_buffer`.

## Classes for 'main'

```js
// Anything that can write Prometheus metrics into an `Encoder` during a scrape.
+ interface Collector {
    // Writes this collector's metrics to `out`.
    + fn collect(out: Encoder) void
}
```

### Collector

Anything that can write Prometheus metrics into an `Encoder` during a scrape.

Built-in metrics (`Counter`, `Gauge`, `Histogram`, `Summary`, `Info`, `StateSet`)
implement this interface; implement it on your own class and register it with
`Registry.register` or `Registry.try_register` for dynamic metrics (for example,
database pool or cache statistics).

#### collect

Writes this collector's metrics to `out`.

```js
// A value that only goes up, such as requests served or bytes sent.
+ class Counter is Collector {
    // Adds `amount`, which may not be negative or NaN.
    + fn add(amount: f64) void
    // Adds `amount` directly on the atomic integer fast path without float conversion.
    + fn add_u64(amount: u64) void
    // Adds `amount` and attaches an OpenMetrics 1.0 exemplar with `exemplar_labels`.
    + fn add_with_exemplar(amount: f64, exemplar_labels: Map[String]) void
    // Removes all labeled series from a labeled metric, freeing their memory and cardinality slots. Panics on an unlabeled metric or a child series.
    + fn clear() void
    // Writes this counter and all of its series to `out`.
    + fn collect(out: Encoder) void
    // Adds 1.
    + fn inc() void
    // Adds 1 and attaches an OpenMetrics 1.0 exemplar with `exemplar_labels`.
    + fn inc_with_exemplar(exemplar_labels: Map[String]) void
    // Removes the labeled series for `values`, returning `true` if it existed.
    + fn remove(values: local &[String]) bool
    // On a labeled parent metric, removes all labeled series; on an unlabeled counter or child series, resets its value to 0.
    + fn reset() void
    // Returns the number of active series (1 for an unlabeled counter or child series).
    + fn series_count() uint
    // Fallible version of `add`; throws `.missing_labels` on a labeled parent metric or `.negative_counter` when `amount` is negative or NaN.
    + fn try_add(amount: f64) void !MetricsError
    // Fallible version of `add_with_exemplar`.
    + fn try_add_with_exemplar(amount: f64, exemplar_labels: Map[String]) void !MetricsError
    // Fallible version of `inc_with_exemplar`.
    + fn try_inc_with_exemplar(exemplar_labels: Map[String]) void !MetricsError
    // Fallible version of `with`; throws `MetricsError` instead of panicking.
    + fn try_with(values: local &[String]) atomic Counter !MetricsError
    // Returns the current value.
    + fn value() f64
    // Returns the series for these label values, one for each label name in order, and creates it on first use.
    + fn with(values: local &[String]) atomic Counter
}
```

### Counter

A value that only goes up, such as requests served or bytes sent.

Made with `metrics.counter` or `Registry.counter`. All methods are safe to call from
any thread at once. A counter with label names holds one series per combination of
label values: `with` returns it.

```valk
shared requests: atomic metrics.Counter (metrics.counter("app_requests_total", "Requests handled.", .{ "method" }))

requests.with(.{ "GET" }).inc()
```

#### add

Adds `amount`, which may not be negative or NaN.

#### add_u64

Adds `amount` directly on the atomic integer fast path without float conversion.

Prefer this for high-frequency byte or item counters.

#### add_with_exemplar

Adds `amount` and attaches an OpenMetrics 1.0 exemplar with `exemplar_labels`.

Panics on a labeled parent metric, negative/NaN `amount`, or invalid exemplar labels.

#### clear

Removes all labeled series from a labeled metric, freeing their memory and
cardinality slots. Panics on an unlabeled metric or a child series.

#### collect

Writes this counter and all of its series to `out`.

#### inc

Adds 1.

#### inc_with_exemplar

Adds 1 and attaches an OpenMetrics 1.0 exemplar with `exemplar_labels`.

Panics on a labeled parent metric or invalid exemplar labels.

#### remove

Removes the labeled series for `values`, returning `true` if it existed.

Invalidates cached lookups on all threads. Panics on an unlabeled metric, a child
series, or a label count mismatch.

#### reset

On a labeled parent metric, removes all labeled series; on an unlabeled counter
or child series, resets its value to 0.

#### series_count

Returns the number of active series (1 for an unlabeled counter or child series).

#### try_add

Fallible version of `add`; throws `.missing_labels` on a labeled parent metric or
`.negative_counter` when `amount` is negative or NaN.

#### try_add_with_exemplar

Fallible version of `add_with_exemplar`.

#### try_inc_with_exemplar

Fallible version of `inc_with_exemplar`.

#### try_with

Fallible version of `with`; throws `MetricsError` instead of panicking.

#### value

Returns the current value.

#### with

Returns the series for these label values, one for each label name in order, and
creates it on first use.

A repeated call does not allocate; keep the result to skip the lookup altogether.
Panics when called on an unlabeled metric or child series, when the number of
values does not match the label names, or when `max_series` is exceeded.

```js
// Writes metrics in the Prometheus text exposition format 0.0.4 or OpenMetrics 1.0.0.
+ class Encoder {
    // Writes `# HELP`, `# TYPE ... counter`, and one unlabeled float sample.
    + fn counter(name: String, help: String, value: f64) void
    // Writes `# HELP`, `# TYPE ... counter`, and one unlabeled integer sample.
    + fn counter_u64(name: String, help: String, value: u64) void
    // Writes `# HELP`, `# TYPE ... gauge`, and one unlabeled float sample.
    + fn gauge(name: String, help: String, value: f64) void
    // Writes `# HELP`, `# TYPE ... gauge`, and one unlabeled integer sample.
    + fn gauge_u64(name: String, help: String, value: u64) void
    // Writes `# HELP <name> <help>` and `# TYPE <name> <kind>` lines.
    + fn header(name: String, help: String, kind: String) void
    // Returns `true` when encoding in OpenMetrics 1.0 format.
    + fn is_openmetrics() bool
    // Writes one floating-point sample line, with optional label names and values.
    + fn sample(name: String, value: f64, label_names: local &[String] (Array[String]{}), label_values: local &[String] (Array[String]{})) void
    // Writes one unsigned integer sample line without float conversion, preserving exact 64-bit precision.
    + fn sample_u64(name: String, value: u64, label_names: local &[String] (Array[String]{}), label_values: local &[String] (Array[String]{})) void
    // Writes `# UNIT <name> <unit>` in OpenMetrics 1.0 format (no-op in Prometheus 0.0.4).
    + fn unit(name: String, unit: String) void
}
```

### Encoder

Writes metrics in the Prometheus text exposition format 0.0.4 or OpenMetrics 1.0.0.

Passed to `Collector.collect` and `Registry.collect_fn`. Escapes HELP text and label
values automatically and formats NaN, `+Inf`, `-Inf`, floats and unsigned integers.
When writing to an `io.Writer`, flushes in small chunks without materializing the
full output as a `String`.

#### counter

Writes `# HELP`, `# TYPE ... counter`, and one unlabeled float sample.

#### counter_u64

Writes `# HELP`, `# TYPE ... counter`, and one unlabeled integer sample.

#### gauge

Writes `# HELP`, `# TYPE ... gauge`, and one unlabeled float sample.

#### gauge_u64

Writes `# HELP`, `# TYPE ... gauge`, and one unlabeled integer sample.

#### header

Writes `# HELP <name> <help>` and `# TYPE <name> <kind>` lines.

In OpenMetrics 1.0 format, counter family names strip any trailing `_total`,
`# TYPE` precedes `# HELP`, and `info`/`stateset` are preserved natively.
In Prometheus 0.0.4 format, `info` and `stateset` map to `gauge`.

#### is_openmetrics

Returns `true` when encoding in OpenMetrics 1.0 format.

#### sample

Writes one floating-point sample line, with optional label names and values.

Panics when `label_names` and `label_values` do not have the same length.

#### sample_u64

Writes one unsigned integer sample line without float conversion, preserving exact
64-bit precision.

Panics when `label_names` and `label_values` do not have the same length.

#### unit

Writes `# UNIT <name> <unit>` in OpenMetrics 1.0 format (no-op in Prometheus 0.0.4).

```js
// An OpenMetrics 1.0 exemplar attached to a counter or histogram bucket sample.
+ struct Exemplar {
    // Exemplar label names (in order).
    + label_names: Array[String]
    // Exemplar label values (matching `label_names`).
    + label_values: Array[String]
    // Unix timestamp in seconds when the exemplar was recorded.
    + timestamp: f64
    // Observed value (increment amount for counters, observation for histograms).
    + value: f64
}
```

### Exemplar

An OpenMetrics 1.0 exemplar attached to a counter or histogram bucket sample.

Exemplars are emitted only in OpenMetrics 1.0 output (`Format.openmetrics`) and omitted
in Prometheus 0.0.4 output.

#### label_names

Exemplar label names (in order).

#### label_values

Exemplar label values (matching `label_names`).

#### timestamp

Unix timestamp in seconds when the exemplar was recorded.

#### value

Observed value (increment amount for counters, observation for histograms).

```js
// A value that goes up and down, such as connections in use or items in a queue.
+ class Gauge is Collector {
    // Adds `amount`, which may be negative.
    + fn add(amount: f64) void
    // Removes all labeled series from a labeled metric, freeing their memory and cardinality slots. Panics on an unlabeled metric or a child series.
    + fn clear() void
    // Writes this gauge and all of its series to `out`.
    + fn collect(out: Encoder) void
    // Subtracts 1.
    + fn dec() void
    // Adds 1.
    + fn inc() void
    // Removes the labeled series for `values`, returning `true` if it existed.
    + fn remove(values: local &[String]) bool
    // On a labeled parent metric, removes all labeled series; on an unlabeled gauge or child series, resets its value to 0.
    + fn reset() void
    // Returns the number of active series (1 for an unlabeled gauge or child series).
    + fn series_count() uint
    // Sets the value.
    + fn set(value: f64) void
    // Sets the value to the current Unix time in seconds.
    + fn set_to_current_time() void
    // Subtracts `amount`.
    + fn sub(amount: f64) void
    // Increments the gauge while `work` runs, decrementing it on exit without allocating a closure.
    + fn track(work: local fn()()) void
    // Increments the gauge now and returns an `InProgressGuard` that decrements it on `finish()`. Use with `defer guard.finish()`.
    + fn track_in_progress() InProgressGuard
    // Fallible version of `with`; throws `MetricsError` instead of panicking.
    + fn try_with(values: local &[String]) atomic Gauge !MetricsError
    // Returns the current value.
    + fn value() f64
    // Returns the series for these label values, one for each label name in order, and creates it on first use.
    + fn with(values: local &[String]) atomic Gauge
}
```

### Gauge

A value that goes up and down, such as connections in use or items in a queue.

Made with `metrics.gauge` or `Registry.gauge`. All methods are safe to call from any
thread at once. A gauge with label names holds one series per combination of label
values: `with` returns it.

```valk
shared queued: atomic metrics.Gauge (metrics.gauge("app_jobs_queued", "Jobs waiting to run."))

queued.inc()
queued.dec()
```

#### add

Adds `amount`, which may be negative.

#### clear

Removes all labeled series from a labeled metric, freeing their memory and
cardinality slots. Panics on an unlabeled metric or a child series.

#### collect

Writes this gauge and all of its series to `out`.

#### dec

Subtracts 1.

#### inc

Adds 1.

#### remove

Removes the labeled series for `values`, returning `true` if it existed.

Invalidates cached lookups on all threads. Panics on an unlabeled metric, a child
series, or a label count mismatch.

#### reset

On a labeled parent metric, removes all labeled series; on an unlabeled gauge or
child series, resets its value to 0.

#### series_count

Returns the number of active series (1 for an unlabeled gauge or child series).

#### set

Sets the value.

#### set_to_current_time

Sets the value to the current Unix time in seconds.

#### sub

Subtracts `amount`.

#### track

Increments the gauge while `work` runs, decrementing it on exit without allocating
a closure.

#### track_in_progress

Increments the gauge now and returns an `InProgressGuard` that decrements it on
`finish()`. Use with `defer guard.finish()`.

#### try_with

Fallible version of `with`; throws `MetricsError` instead of panicking.

#### value

Returns the current value.

#### with

Returns the series for these label values, one for each label name in order, and
creates it on first use.

A repeated call does not allocate; keep the result to skip the lookup altogether.
Panics when called on an unlabeled metric or child series, when the number of
values does not match the label names, or when `max_series` is exceeded.

```js
// Counts observations, such as request durations or response sizes, in buckets.
+ class Histogram is Collector {
    // Returns the cumulative bucket counts in order of the configured upper bounds, followed by `+Inf` (the total count).
    + fn bucket_counts() Array[u64]
    // Removes all labeled series from a labeled metric, freeing their memory and cardinality slots. Panics on an unlabeled metric or a child series.
    + fn clear() void
    // Writes this histogram and all of its series to `out`.
    + fn collect(out: Encoder) void
    // Returns the number of observations.
    + fn count() u64
    // Records one observation.
    + fn observe(value: f64) void
    // Records the seconds since `start_ns`, a reading of `time.mono_ns()`.
    + fn observe_since(start_ns: uint) void
    // Records one observation and attaches an OpenMetrics 1.0 exemplar to the matching bucket. Panics on a labeled parent metric or invalid exemplar labels.
    + fn observe_with_exemplar(value: f64, exemplar_labels: Map[String]) void
    // Removes the labeled series for `values`, returning `true` if it existed.
    + fn remove(values: local &[String]) bool
    // On a labeled parent metric, removes all labeled series; on an unlabeled histogram or child series, zeroes all bucket counts and the sum.
    + fn reset() void
    // Returns the number of active series (1 for an unlabeled histogram or child series).
    + fn series_count() uint
    // Starts a monotonic `Timer` that records elapsed seconds into this histogram when `timer.observe()` is called.
    + fn start_timer() Timer
    // Returns the sum of all observations.
    + fn sum() f64
    // Runs `work`, observes its elapsed duration in seconds, and returns the duration without allocating a closure.
    + fn time(work: local fn()()) f64
    // Fallible version of `observe_with_exemplar`.
    + fn try_observe_with_exemplar(value: f64, exemplar_labels: Map[String]) void !MetricsError
    // Fallible version of `with`; throws `MetricsError` instead of panicking.
    + fn try_with(values: local &[String]) atomic Histogram !MetricsError
    // Returns the series for these label values, one for each label name in order, and creates it on first use.
    + fn with(values: local &[String]) atomic Histogram
}
```

### Histogram

Counts observations, such as request durations or response sizes, in buckets.

Made with `metrics.histogram` or `Registry.histogram`. The output has a cumulative
`_bucket` series per upper bound plus `+Inf`, and `_sum` and `_count`. All methods are
safe to call from any thread at once. A histogram with label names holds one series
per combination of label values: `with` returns it.

```valk
shared latency: atomic metrics.Histogram (metrics.histogram("app_job_seconds", "Time spent per job."))

let timer = latency.start_timer()
defer timer.observe()
run_job()
```

#### bucket_counts

Returns the cumulative bucket counts in order of the configured upper bounds,
followed by `+Inf` (the total count).

#### clear

Removes all labeled series from a labeled metric, freeing their memory and
cardinality slots. Panics on an unlabeled metric or a child series.

#### collect

Writes this histogram and all of its series to `out`.

#### count

Returns the number of observations.

#### observe

Records one observation.

#### observe_since

Records the seconds since `start_ns`, a reading of `time.mono_ns()`.

Clamps to `0.0` if `start_ns` is in the future.

#### observe_with_exemplar

Records one observation and attaches an OpenMetrics 1.0 exemplar to the matching
bucket. Panics on a labeled parent metric or invalid exemplar labels.

#### remove

Removes the labeled series for `values`, returning `true` if it existed.

Invalidates cached lookups on all threads. Panics on an unlabeled metric, a child
series, or a label count mismatch.

#### reset

On a labeled parent metric, removes all labeled series; on an unlabeled histogram
or child series, zeroes all bucket counts and the sum.

#### series_count

Returns the number of active series (1 for an unlabeled histogram or child series).

#### start_timer

Starts a monotonic `Timer` that records elapsed seconds into this histogram when
`timer.observe()` is called.

#### sum

Returns the sum of all observations.

#### time

Runs `work`, observes its elapsed duration in seconds, and returns the duration
without allocating a closure.

#### try_observe_with_exemplar

Fallible version of `observe_with_exemplar`.

#### try_with

Fallible version of `with`; throws `MetricsError` instead of panicking.

#### with

Returns the series for these label values, one for each label name in order, and
creates it on first use.

A repeated call does not allocate; keep the result to skip the lookup altogether.
Panics when called on an unlabeled metric or child series, when the number of
values does not match the label names, or when `max_series` is exceeded.

```js
// Guard returned by `Gauge.track_in_progress()` that decrements the gauge when `finish()` is called.
+ class InProgressGuard {
    // Decrements the tracked gauge once. Subsequent calls are no-ops.
    + fn finish() void
}
```

### InProgressGuard

Guard returned by `Gauge.track_in_progress()` that decrements the gauge when `finish()`
is called.

Designed for use with `defer`:
```valk
let guard = in_flight.track_in_progress()
defer guard.finish()
```

#### finish

Decrements the tracked gauge once. Subsequent calls are no-ops.

```js
// Exposes static or rarely-changing metadata labels (such as build version, commit, or runtime details) with constant value `1`.
+ class Info is Collector {
    // Writes this info metric to `out`.
    + fn collect(out: Encoder) void
    // Returns a copy of the current key-value labels.
    + fn get() Map[String]
    // Replaces the info metric's key-value labels. Panics if any label name is invalid.
    + fn set(labels: Map[String]) void
    // Fallible version of `set`; throws `.invalid_label` if any label name is invalid.
    + fn try_set(labels: Map[String]) void !MetricsError
}
```

### Info

Exposes static or rarely-changing metadata labels (such as build version, commit, or
runtime details) with constant value `1`.

In OpenMetrics 1.0 format (`Format.openmetrics`), emits native `# TYPE <base> info`
with sample `<base>_info{...} 1`. In Prometheus 0.0.4 format, emits
`# TYPE <base>_info gauge` with sample `<base>_info{...} 1`.

#### collect

Writes this info metric to `out`.

#### get

Returns a copy of the current key-value labels.

#### set

Replaces the info metric's key-value labels. Panics if any label name is invalid.

#### try_set

Fallible version of `set`; throws `.invalid_label` if any label name is invalid.

```js
// Error returned by fallible metric registration and lookup operations.
+ union MetricsError {
    invalid_name
    invalid_label
    invalid_buckets
    invalid_quantiles
    invalid_states
    invalid_state
    invalid_exemplar
    duplicate_name
    type_mismatch
    missing_labels
    unexpected_labels
    label_count_mismatch
    too_many_series
    negative_counter

    + fn to_string() String
}
```

### MetricsError

Error returned by fallible metric registration and lookup operations.

- `invalid_name`: metric name is empty or contains invalid characters.
- `invalid_label`: label name is invalid, starts with `__`, is duplicated, collides with
  a registry constant label, or is a reserved label (`le`, `quantile`, or a stateset's own name).
- `invalid_buckets`: histogram bucket bounds contain NaN, `-Inf`, are not strictly increasing,
  or have bounds after `+Inf`.
- `invalid_quantiles`: summary quantiles contain NaN, values outside `[0, 1]`, or duplicates,
  or the sliding window configuration is invalid.
- `invalid_states`: stateset has an empty or duplicate state list.
- `invalid_state`: unknown state name passed to `StateSet.try_set()`.
- `invalid_exemplar`: exemplar label name is invalid or total label length exceeds 128 bytes.
- `duplicate_name`: a metric or reserved suffix (`_bucket`, `_sum`, `_count`, `_info`) with
  that name is already registered.
- `type_mismatch`: `get_or_create_*` found an existing metric with a different type or label set.
- `missing_labels`: an operation requires label values or at least one metric name.
- `unexpected_labels`: `with()` / `try_with()` was called on an unlabeled metric or an already-labeled series.
- `label_count_mismatch`: the number of label values does not match the metric's label names.
- `too_many_series`: creating a new labeled series would exceed `max_series`.
- `negative_counter`: a negative or NaN amount was passed to `Counter.try_add()`.

```js
// Authentication credentials for Prometheus Pushgateway requests.
+ union PushAuth {
    basic(String, String)
    bearer(String)
}
```

### PushAuth

Authentication credentials for Prometheus Pushgateway requests.

```js
// Error returned by Prometheus Pushgateway operations (`push`, `push_add`, `delete_pushed`).
+ union PushError {
    invalid_job
    invalid_label
    status(uint)
    http(HttpError) $auto

    + fn to_string() String
}
```

### PushError

Error returned by Prometheus Pushgateway operations (`push`, `push_add`, `delete_pushed`).

- `invalid_job`: the job name is empty.
- `invalid_label`: a grouping label name is not a valid Prometheus label name.
- `status`: the Pushgateway answered with a non-2xx HTTP status code.
- `http`: an underlying HTTP transport or protocol error.

```js
// Reusable client for pushing or deleting metrics on a Prometheus Pushgateway.
+ class Pusher {
    // Configures HTTP Basic authentication and returns `this`.
    + fn basic_auth(username: String, password: String) Pusher
    // Configures HTTP Bearer token authentication and returns `this`.
    + fn bearer_auth(token: String) Pusher
    // Deletes this metric group from the Pushgateway (`DELETE`).
    + fn delete() void !PushError
    // Sets the exposition format (`Format.prometheus` or `Format.openmetrics`) and returns `this`.
    + fn format(fmt: Format) Pusher
    // Adds or replaces a Pushgateway grouping key label and returns `this`.
    + fn grouping(name: String, value: String) Pusher
    // Adds a custom HTTP header sent with every Pushgateway request and returns `this`.
    + fn header(name: String, value: String) Pusher
    // Creates a new `Pusher` targeting `base_url` for `job` and `registry` (the default registry when `null`).
    + static fn new(base_url: String, job: String, registry: ?atomic Registry (null)) Pusher
    // Replaces all metrics in this group on the Pushgateway (`PUT`).
    + fn push() void !PushError
    // Adds or updates metrics in this group on the Pushgateway without deleting others (`POST`).
    + fn push_add() void !PushError
    // Sets the HTTP request timeout in milliseconds and returns `this`.
    + fn timeout(timeout_ms: uint) Pusher
}
```

### Pusher

Reusable client for pushing or deleting metrics on a Prometheus Pushgateway.

```valk
let pusher = metrics.Pusher.new("http://pushgateway:9091", "nightly_job", r)
    .grouping("instance", "worker-1")
    .bearer_auth("secret")
pusher.push() !!
```

#### basic_auth

Configures HTTP Basic authentication and returns `this`.

#### bearer_auth

Configures HTTP Bearer token authentication and returns `this`.

#### delete

Deletes this metric group from the Pushgateway (`DELETE`).

#### format

Sets the exposition format (`Format.prometheus` or `Format.openmetrics`) and returns `this`.

#### grouping

Adds or replaces a Pushgateway grouping key label and returns `this`.

#### header

Adds a custom HTTP header sent with every Pushgateway request and returns `this`.

#### new

Creates a new `Pusher` targeting `base_url` for `job` and `registry` (the default
registry when `null`).

#### push

Replaces all metrics in this group on the Pushgateway (`PUT`).

#### push_add

Adds or updates metrics in this group on the Pushgateway without deleting others (`POST`).

#### timeout

Sets the HTTP request timeout in milliseconds and returns `this`.

```js
// A set of metrics that are written out together.
+ class Registry {
    // Adds Valk's garbage collector metrics: `valk_gc_heap_bytes`, `valk_gc_heap_peak_bytes`, `valk_gc_shared_pause_last_seconds`, and `valk_gc_shared_pause_max_seconds`.
    + fn add_gc_metrics() void
    // Adds the standard process metrics: `process_cpu_seconds_total`, `process_start_time_seconds`, and on Linux also `process_resident_memory_bytes`, `process_virtual_memory_bytes`, `process_open_fds`, `process_max_fds`, and `process_threads`.
    + fn add_process_metrics() void
    // Registers a callback collector that writes directly to an `Encoder` on each scrape, avoiding intermediate allocations.
    + fn collect_fn(names: local &[String], callback: atomic fn(Encoder)()) void
    // Registers a counter; with `labels`, one series per combination of their values.
    + fn counter(name: String, help: String, labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic Counter
    // Registers a counter whose value `callback` returns each time the metrics are written; the value should never go down.
    + fn counter_fn(name: String, help: String, callback: atomic fn()(f64)) void
    // Registers a labeled counter whose samples `callback` returns on each scrape.
    + fn counter_fn_labeled(name: String, help: String, labels: local &[String], callback: atomic fn()(Array[Sample])) void
    // Returns every metric encoded in `format` (`Format.prometheus` or `Format.openmetrics`), in the order they were registered.
    + fn encode(format: Format (Format.prometheus)) String
    // Streams every metric in the chosen `format` (Prometheus 0.0.4 by default) directly to `out` and returns the number of bytes written.
    + fn encode_into(out: Writer, format: Format (Format.prometheus)) uint !io:IoError
    // Registers a gauge; with `labels`, one series per combination of their values.
    + fn gauge(name: String, help: String, labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic Gauge
    // Registers a gauge whose value `callback` returns each time the metrics are written.
    + fn gauge_fn(name: String, help: String, callback: atomic fn()(f64)) void
    // Registers a labeled gauge whose samples `callback` returns on each scrape.
    + fn gauge_fn_labeled(name: String, help: String, labels: local &[String], callback: atomic fn()(Array[Sample])) void
    // Returns the existing counter named `name`, or registers and returns a new one.
    + fn get_or_create_counter(name: String, help: String, labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic Counter !MetricsError
    // Returns the existing gauge named `name`, or registers and returns a new one.
    + fn get_or_create_gauge(name: String, help: String, labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic Gauge !MetricsError
    // Returns the existing histogram named `name`, or registers and returns a new one.
    + fn get_or_create_histogram(name: String, help: String, labels: local &[String] (Array[String]{}), buckets: ?Array[f64] (null), max_series: uint (0)) atomic Histogram !MetricsError
    // Returns the existing stateset named `name`, or registers and returns a new one.
    + fn get_or_create_state_set(name: String, help: String, states: local &[String], labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic StateSet !MetricsError
    // Returns the existing summary named `name`, or registers and returns a new one.
    + fn get_or_create_summary(name: String, help: String, labels: local &[String] (Array[String]{}), quantiles: ?Array[f64] (null), max_age_ms: uint (DEFAULT_SUMMARY_MAX_AGE_MS), age_buckets: uint (DEFAULT_SUMMARY_AGE_BUCKETS), max_samples: uint (DEFAULT_SUMMARY_MAX_SAMPLES), max_series: uint (0)) atomic Summary !MetricsError
    // Returns `true` if a metric named `name` is currently registered.
    + fn has(name: String) bool
    // Registers a histogram; with `labels`, one series per combination of their values.
    + fn histogram(name: String, help: String, labels: local &[String] (Array[String]{}), buckets: ?Array[f64] (null), max_series: uint (0)) atomic Histogram
    // Registers an `Info` metric exposing static metadata `labels` with constant value `1`.
    + fn info(name: String, help: String, labels: ?Map[String] (null)) atomic Info
    // Copies all registrations currently in `other` into this registry, checking for name collisions across all metrics and reserved suffixes. Live updates to metrics from `other` continue to be reflected here. Panics on collision.
    + fn merge(other: atomic Registry) void
    // Creates an empty registry with optional `namespace`, `subsystem`, and `const_labels`.
    + static fn new(namespace: String (""), subsystem: String (""), const_labels: ?Map[String] (null)) atomic Registry
    // Returns every metric in the OpenMetrics 1.0 text exposition format, terminated with `# EOF`.
    + fn openmetrics() String
    // Registers a custom `Collector` owning the given metric `names`.
    + fn register(collector: $T, names: local &[String]) void
    // Registers a `StateSet` (enum) metric tracking one active state among `states`.
    + fn state_set(name: String, help: String, states: local &[String], labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic StateSet
    // Creates a scoped view sharing this registry's underlying storage, with an additional `prefix` and/or `const_labels` merged with this registry's prefix and constant labels.
    + fn sub_registry(prefix: String (""), const_labels: ?Map[String] (null)) atomic Registry
    // Registers a summary tracking streaming sliding-window quantiles (default: p50, p90, p95, p99 over a 10-minute window divided into 5 time buckets).
    + fn summary(name: String, help: String, labels: local &[String] (Array[String]{}), quantiles: ?Array[f64] (null), max_age_ms: uint (DEFAULT_SUMMARY_MAX_AGE_MS), age_buckets: uint (DEFAULT_SUMMARY_AGE_BUCKETS), max_samples: uint (DEFAULT_SUMMARY_MAX_SAMPLES), max_series: uint (0)) atomic Summary
    // Returns every metric in the Prometheus text exposition format 0.0.4, in the order they were registered.
    + fn text() String
    // Fallible version of `add_gc_metrics`; throws `.duplicate_name` if already added.
    + fn try_add_gc_metrics() void !MetricsError
    // Fallible version of `add_process_metrics`; throws `.duplicate_name` if already added.
    + fn try_add_process_metrics() void !MetricsError
    // Fallible version of `collect_fn`; throws `MetricsError` instead of panicking.
    + fn try_collect_fn(names: local &[String], callback: atomic fn(Encoder)()) void !MetricsError
    // Fallible version of `counter`; throws `MetricsError` instead of panicking.
    + fn try_counter(name: String, help: String, labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic Counter !MetricsError
    // Fallible version of `counter_fn`; throws `MetricsError` instead of panicking.
    + fn try_counter_fn(name: String, help: String, callback: atomic fn()(f64)) void !MetricsError
    // Fallible version of `counter_fn_labeled`; throws `MetricsError` instead of panicking.
    + fn try_counter_fn_labeled(name: String, help: String, labels: local &[String], callback: atomic fn()(Array[Sample])) void !MetricsError
    // Fallible version of `gauge`; throws `MetricsError` instead of panicking.
    + fn try_gauge(name: String, help: String, labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic Gauge !MetricsError
    // Fallible version of `gauge_fn`; throws `MetricsError` instead of panicking.
    + fn try_gauge_fn(name: String, help: String, callback: atomic fn()(f64)) void !MetricsError
    // Fallible version of `gauge_fn_labeled`; throws `MetricsError` instead of panicking.
    + fn try_gauge_fn_labeled(name: String, help: String, labels: local &[String], callback: atomic fn()(Array[Sample])) void !MetricsError
    // Fallible version of `histogram`; throws `MetricsError` instead of panicking.
    + fn try_histogram(name: String, help: String, labels: local &[String] (Array[String]{}), buckets: ?Array[f64] (null), max_series: uint (0)) atomic Histogram !MetricsError
    // Fallible version of `info`; throws `MetricsError` instead of panicking.
    + fn try_info(name: String, help: String, labels: ?Map[String] (null)) atomic Info !MetricsError
    // Fallible version of `merge`; throws `.duplicate_name` without modifying this registry if any metric name or reserved suffix collides.
    + fn try_merge(other: atomic Registry) void !MetricsError
    // Fallible version of `Registry.new`; throws `MetricsError` on invalid namespace, subsystem, or constant label names.
    + static fn try_new(namespace: String (""), subsystem: String (""), const_labels: ?Map[String] (null)) atomic Registry !MetricsError
    // Fallible version of `register`; throws `MetricsError` instead of panicking.
    + fn try_register(collector: $T, names: local &[String]) void !MetricsError
    // Fallible version of `state_set`; throws `MetricsError` instead of panicking.
    + fn try_state_set(name: String, help: String, states: local &[String], labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic StateSet !MetricsError
    // Fallible version of `sub_registry`; throws `MetricsError` on invalid prefix or constant label names.
    + fn try_sub_registry(prefix: String (""), const_labels: ?Map[String] (null)) atomic Registry !MetricsError
    // Fallible version of `summary`; throws `MetricsError` instead of panicking.
    + fn try_summary(name: String, help: String, labels: local &[String] (Array[String]{}), quantiles: ?Array[f64] (null), max_age_ms: uint (DEFAULT_SUMMARY_MAX_AGE_MS), age_buckets: uint (DEFAULT_SUMMARY_AGE_BUCKETS), max_samples: uint (DEFAULT_SUMMARY_MAX_SAMPLES), max_series: uint (0)) atomic Summary !MetricsError
    // Removes the metric or collector that registered `name`, freeing its name(s) and any reserved suffixes. Returns `true` if found and removed.
    + fn unregister(name: String) bool
    // Streams every metric in the chosen `format` (Prometheus 0.0.4 by default) directly to `out`.
    + fn write(out: Writer, format: Format (Format.prometheus)) void !io:IoError
    // Appends every metric in the chosen `format` (Prometheus 0.0.4 by default) to `out` and returns the number of bytes written.
    + fn write_buffer(out: ByteBuffer, format: Format (Format.prometheus)) uint
}
```

### Registry

A set of metrics that are written out together.

Most programs use the default registry through the module functions; a registry of
your own keeps a separate set, for example per test or subsystem. Registries may carry
an optional `namespace`, `subsystem`, and `const_labels` attached to every registered
metric, and can be scoped with `sub_registry` or combined with `merge`.

Safe to use from any thread. Registering two metrics with the same name panics (use
`try_*` or `get_or_create_*` for fallible registration).

#### add_gc_metrics

Adds Valk's garbage collector metrics: `valk_gc_heap_bytes`,
`valk_gc_heap_peak_bytes`, `valk_gc_shared_pause_last_seconds`, and
`valk_gc_shared_pause_max_seconds`.

#### add_process_metrics

Adds the standard process metrics: `process_cpu_seconds_total`,
`process_start_time_seconds`, and on Linux also `process_resident_memory_bytes`,
`process_virtual_memory_bytes`, `process_open_fds`, `process_max_fds`, and
`process_threads`.

#### collect_fn

Registers a callback collector that writes directly to an `Encoder` on each scrape,
avoiding intermediate allocations.

#### counter

Registers a counter; with `labels`, one series per combination of their values.

When `max_series` is non-zero, at most that many labeled series may exist at once.

#### counter_fn

Registers a counter whose value `callback` returns each time the metrics are
written; the value should never go down.

The callback runs like the one of `gauge_fn`.

#### counter_fn_labeled

Registers a labeled counter whose samples `callback` returns on each scrape.

Each `Sample.labels` must match `labels` in length; samples with the wrong length
are skipped.

#### encode

Returns every metric encoded in `format` (`Format.prometheus` or `Format.openmetrics`),
in the order they were registered.

#### encode_into

Streams every metric in the chosen `format` (Prometheus 0.0.4 by default) directly
to `out` and returns the number of bytes written.

Fast-paths `out is ByteBuffer`; for any other `io.Writer`, streams in 4 KiB chunks
without materializing the full output as a `String`.

#### gauge

Registers a gauge; with `labels`, one series per combination of their values.

When `max_series` is non-zero, at most that many labeled series may exist at once.

#### gauge_fn

Registers a gauge whose value `callback` returns each time the metrics are written.

The callback runs on the thread that writes the metrics after the registry lock has
been released.

#### gauge_fn_labeled

Registers a labeled gauge whose samples `callback` returns on each scrape.

Each `Sample.labels` must match `labels` in length; samples with the wrong length
are skipped.

#### get_or_create_counter

Returns the existing counter named `name`, or registers and returns a new one.

Throws `.type_mismatch` if `name` is already registered as another metric type or
with different label names.

#### get_or_create_gauge

Returns the existing gauge named `name`, or registers and returns a new one.

Throws `.type_mismatch` if `name` is already registered as another metric type or
with different label names.

#### get_or_create_histogram

Returns the existing histogram named `name`, or registers and returns a new one.

Throws `.type_mismatch` if `name` is already registered as another metric type or
with different label names.

#### get_or_create_state_set

Returns the existing stateset named `name`, or registers and returns a new one.

#### get_or_create_summary

Returns the existing summary named `name`, or registers and returns a new one.

#### has

Returns `true` if a metric named `name` is currently registered.

#### histogram

Registers a histogram; with `labels`, one series per combination of their values.

`buckets` are the upper bounds in increasing order, without `+Inf`, which is always
added; `DEFAULT_BUCKETS` when not given. See `linear_buckets`, `exponential_buckets`
and `exponential_buckets_range`. When `max_series` is non-zero, at most that many
labeled series may exist at once.

#### info

Registers an `Info` metric exposing static metadata `labels` with constant value `1`.

#### merge

Copies all registrations currently in `other` into this registry, checking for name
collisions across all metrics and reserved suffixes. Live updates to metrics from
`other` continue to be reflected here. Panics on collision.

#### new

Creates an empty registry with optional `namespace`, `subsystem`, and `const_labels`.

Metric names registered on this registry are prefixed with `<namespace>_<subsystem>_`
(omitting empty parts), and `const_labels` are attached to every sample.
Panics if `namespace`, `subsystem`, or any constant label name is invalid.

#### openmetrics

Returns every metric in the OpenMetrics 1.0 text exposition format, terminated
with `# EOF`.

#### register

Registers a custom `Collector` owning the given metric `names`.

`collector` must be `atomic` (thread-safe) and implement `collect(out: Encoder)`.
Panics if `names` is empty, any name is invalid, or any name is already registered.

#### state_set

Registers a `StateSet` (enum) metric tracking one active state among `states`.

#### sub_registry

Creates a scoped view sharing this registry's underlying storage, with an additional
`prefix` and/or `const_labels` merged with this registry's prefix and constant labels.

Metrics registered through the sub-registry appear when scraping either the parent
or the sub-registry, and duplicate detection spans both.

#### summary

Registers a summary tracking streaming sliding-window quantiles (default: p50, p90,
p95, p99 over a 10-minute window divided into 5 time buckets).

Set `max_age_ms: 0` for a non-expiring reservoir window.

#### text

Returns every metric in the Prometheus text exposition format 0.0.4, in the order
they were registered.

#### try_add_gc_metrics

Fallible version of `add_gc_metrics`; throws `.duplicate_name` if already added.

#### try_add_process_metrics

Fallible version of `add_process_metrics`; throws `.duplicate_name` if already added.

#### try_collect_fn

Fallible version of `collect_fn`; throws `MetricsError` instead of panicking.

#### try_counter

Fallible version of `counter`; throws `MetricsError` instead of panicking.

#### try_counter_fn

Fallible version of `counter_fn`; throws `MetricsError` instead of panicking.

#### try_counter_fn_labeled

Fallible version of `counter_fn_labeled`; throws `MetricsError` instead of panicking.

#### try_gauge

Fallible version of `gauge`; throws `MetricsError` instead of panicking.

#### try_gauge_fn

Fallible version of `gauge_fn`; throws `MetricsError` instead of panicking.

#### try_gauge_fn_labeled

Fallible version of `gauge_fn_labeled`; throws `MetricsError` instead of panicking.

#### try_histogram

Fallible version of `histogram`; throws `MetricsError` instead of panicking.

#### try_info

Fallible version of `info`; throws `MetricsError` instead of panicking.

#### try_merge

Fallible version of `merge`; throws `.duplicate_name` without modifying this
registry if any metric name or reserved suffix collides.

#### try_new

Fallible version of `Registry.new`; throws `MetricsError` on invalid namespace,
subsystem, or constant label names.

#### try_register

Fallible version of `register`; throws `MetricsError` instead of panicking.

#### try_state_set

Fallible version of `state_set`; throws `MetricsError` instead of panicking.

#### try_sub_registry

Fallible version of `sub_registry`; throws `MetricsError` on invalid prefix or
constant label names.

#### try_summary

Fallible version of `summary`; throws `MetricsError` instead of panicking.

#### unregister

Removes the metric or collector that registered `name`, freeing its name(s) and
any reserved suffixes. Returns `true` if found and removed.

#### write

Streams every metric in the chosen `format` (Prometheus 0.0.4 by default) directly
to `out`.

#### write_buffer

Appends every metric in the chosen `format` (Prometheus 0.0.4 by default) to `out`
and returns the number of bytes written.

Reuse a `ByteBuffer` across scrapes by calling `out.clear()` beforehand to avoid
allocating on every scrape.

```js
// One labeled measurement returned by `gauge_fn_labeled` or `counter_fn_labeled`.
+ struct Sample {
    // Label values in the same order as the metric's label names.
    + labels: Array[String]
    // Sample value.
    + value: f64
}
```

### Sample

One labeled measurement returned by `gauge_fn_labeled` or `counter_fn_labeled`.

#### labels

Label values in the same order as the metric's label names.

#### value

Sample value.

```js
// Exposes a discrete set of mutually exclusive states (an enum), where exactly one state has value `1` and all others have value `0`.
+ class StateSet is Collector {
    // Removes all labeled series from a labeled metric. Panics on an unlabeled metric or child series.
    + fn clear() void
    // Writes this stateset and all of its series to `out`.
    + fn collect(out: Encoder) void
    // Removes the labeled series for `values`, returning `true` if it existed.
    + fn remove(values: local &[String]) bool
    // On a labeled parent metric, removes all labeled series; on an unlabeled stateset or child series, resets the active state to the first configured state.
    + fn reset() void
    // Returns the number of active series (1 for an unlabeled stateset or child series).
    + fn series_count() uint
    // Sets the active state to `state`. Panics on a labeled parent metric or unknown state.
    + fn set(state: String) void
    // Returns the name of the currently active state.
    + fn state() String
    // Returns the configured list of valid state names.
    + fn states() Array[String]
    // Fallible version of `set`; throws `.missing_labels` on a labeled parent metric or `.invalid_state` when `state` is not in the configured state list.
    + fn try_set(state: String) void !MetricsError
    // Fallible version of `with`; throws `MetricsError` instead of panicking.
    + fn try_with(values: local &[String]) atomic StateSet !MetricsError
    // Returns the series for these label values, creating it on first use.
    + fn with(values: local &[String]) atomic StateSet
}
```

### StateSet

Exposes a discrete set of mutually exclusive states (an enum), where exactly one
state has value `1` and all others have value `0`.

In OpenMetrics 1.0 format (`Format.openmetrics`), emits native `# TYPE <name> stateset`.
In Prometheus 0.0.4 format, emits `# TYPE <name> gauge`. State transitions use a single
lock-free atomic store.

#### clear

Removes all labeled series from a labeled metric. Panics on an unlabeled metric
or child series.

#### collect

Writes this stateset and all of its series to `out`.

#### remove

Removes the labeled series for `values`, returning `true` if it existed.

#### reset

On a labeled parent metric, removes all labeled series; on an unlabeled stateset
or child series, resets the active state to the first configured state.

#### series_count

Returns the number of active series (1 for an unlabeled stateset or child series).

#### set

Sets the active state to `state`. Panics on a labeled parent metric or unknown state.

#### state

Returns the name of the currently active state.

#### states

Returns the configured list of valid state names.

#### try_set

Fallible version of `set`; throws `.missing_labels` on a labeled parent metric or
`.invalid_state` when `state` is not in the configured state list.

#### try_with

Fallible version of `with`; throws `MetricsError` instead of panicking.

#### with

Returns the series for these label values, creating it on first use.

```js
// Tracks streaming sliding-window quantiles (such as p50, p90, p95, p99) alongside total observation count and sum.
+ class Summary is Collector {
    // Removes all labeled series from a labeled metric. Panics on an unlabeled metric or child series.
    + fn clear() void
    // Writes this summary and all of its series to `out`.
    + fn collect(out: Encoder) void
    // Returns the total number of observations.
    + fn count() u64
    // Records one observation.
    + fn observe(value: f64) void
    // Records the seconds since `start_ns`, a reading of `time.mono_ns()`.
    + fn observe_since(start_ns: uint) void
    // Computes quantile `q` (in `[0.0, 1.0]`) over the active sliding window.
    + fn quantile(q: f64) f64
    // Removes the labeled series for `values`, returning `true` if it existed.
    + fn remove(values: local &[String]) bool
    // On a labeled parent metric, removes all labeled series; on an unlabeled summary or child series, zeroes count, sum, and sliding window samples.
    + fn reset() void
    // Returns the number of active series (1 for an unlabeled summary or child series).
    + fn series_count() uint
    // Starts a monotonic `Timer` that records elapsed seconds into this summary when `timer.observe()` is called.
    + fn start_timer() Timer
    // Returns the sum of all observations.
    + fn sum() f64
    // Runs `work`, observes its elapsed duration in seconds, and returns the duration without allocating a closure.
    + fn time(work: local fn()()) f64
    // Fallible version of `with`; throws `MetricsError` instead of panicking.
    + fn try_with(values: local &[String]) atomic Summary !MetricsError
    // Returns the series for these label values, one for each label name in order, and creates it on first use.
    + fn with(values: local &[String]) atomic Summary
}
```

### Summary

Tracks streaming sliding-window quantiles (such as p50, p90, p95, p99) alongside total
observation count and sum.

Made with `metrics.summary` or `Registry.summary`. Uses time-bucketed reservoir
sampling with strictly bounded memory per series. `_count` and `_sum` are cumulative
over the lifetime of the series, while quantiles reflect observations within the
configured sliding window (`max_age_ms`).

```valk
shared rpc_dur: atomic metrics.Summary (metrics.summary("app_rpc_seconds", "RPC latency."))

let timer = rpc_dur.start_timer()
defer timer.observe()
```

#### clear

Removes all labeled series from a labeled metric. Panics on an unlabeled metric
or child series.

#### collect

Writes this summary and all of its series to `out`.

#### count

Returns the total number of observations.

#### observe

Records one observation.

#### observe_since

Records the seconds since `start_ns`, a reading of `time.mono_ns()`.

Clamps to `0.0` if `start_ns` is in the future.

#### quantile

Computes quantile `q` (in `[0.0, 1.0]`) over the active sliding window.

Returns `NaN` if the window has no observations or `q` is outside `[0.0, 1.0]`.

#### remove

Removes the labeled series for `values`, returning `true` if it existed.

#### reset

On a labeled parent metric, removes all labeled series; on an unlabeled summary or
child series, zeroes count, sum, and sliding window samples.

#### series_count

Returns the number of active series (1 for an unlabeled summary or child series).

#### start_timer

Starts a monotonic `Timer` that records elapsed seconds into this summary when
`timer.observe()` is called.

#### sum

Returns the sum of all observations.

#### time

Runs `work`, observes its elapsed duration in seconds, and returns the duration
without allocating a closure.

#### try_with

Fallible version of `with`; throws `MetricsError` instead of panicking.

#### with

Returns the series for these label values, one for each label name in order, and
creates it on first use.

```js
// Timer started by `Histogram.start_timer()` or `Summary.start_timer()`.
+ class Timer {
    // Cancels the timer so a subsequent or deferred `observe()` does nothing.
    + fn discard() void
    // Returns elapsed seconds since the timer was started without recording an observation.
    + fn elapsed() f64
    // Records the elapsed seconds into the target histogram or summary and returns them.
    + fn observe() f64
    // Records the elapsed seconds into the target histogram with an OpenMetrics 1.0 exemplar and returns the duration.
    + fn observe_with_exemplar(exemplar_labels: Map[String]) f64
}
```

### Timer

Timer started by `Histogram.start_timer()` or `Summary.start_timer()`.

Designed for both explicit and deferred timing:
```valk
let timer = latency.start_timer()
defer timer.observe()
```

#### discard

Cancels the timer so a subsequent or deferred `observe()` does nothing.

#### elapsed

Returns elapsed seconds since the timer was started without recording an observation.

#### observe

Records the elapsed seconds into the target histogram or summary and returns them.

Subsequent calls return the recorded duration without observing again, so
`defer timer.observe()` is safe even after an explicit call.

#### observe_with_exemplar

Records the elapsed seconds into the target histogram with an OpenMetrics 1.0
exemplar and returns the duration.

## Globals for 'main'

```js
// The registry that `metrics.counter`, `metrics.gauge`, `metrics.histogram` and the other module functions use.
+ shared default_registry : Registry
```

### default_registry

The registry that `metrics.counter`, `metrics.gauge`, `metrics.histogram` and the
other module functions use.
