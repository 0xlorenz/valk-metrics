
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// The `Content-Type` of the text exposition format.
+ value CONTENT_TYPE ("text/plain; version=0.0.4; charset=utf-8")
// The bucket bounds a histogram gets when none are given, in seconds: from 5 ms to 10 s, the same as the official Prometheus clients.
+ value DEFAULT_BUCKETS (.{ 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10 )
```

### CONTENT_TYPE

The `Content-Type` of the text exposition format.

### DEFAULT_BUCKETS

The bucket bounds a histogram gets when none are given, in seconds: from 5 ms to 10 s,
the same as the official Prometheus clients.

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
+ fn delete_pushed(base_url: String, job: String, grouping: ?Map[String] (null), headers: ?Headers (null), timeout_ms: uint (10000)) void !PushError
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
// Returns an HTTP handler that answers with the metrics of `registry`, the default registry when not given.
+ fn handler(registry: ?atomic Registry (null), gzip: bool (true)) atomic fn(Request)(Response)
// Returns `true` if `name` is registered in the default registry; see `Registry.has`.
+ fn has(name: String) bool
// Registers a histogram in the default registry; see `Registry.histogram`.
+ fn histogram(name: String, help: String, labels: local &[String] (Array[String]{}), buckets: ?Array[f64] (null), max_series: uint (0)) atomic Histogram
// Returns `count` bucket bounds: `start`, `start + width`, `start + 2 * width`, ...
+ fn linear_buckets(start: f64, width: f64, count: uint) Array[f64]
// Returns a middleware for `http.Server.add_middleware` that counts every request, tracks in-flight requests, times each request by method and status code (and optional `route` label), and answers `GET`/`HEAD <path>` with the metrics.
+ fn middleware(registry: ?atomic Registry (null), path: String ("/metrics"), buckets: ?Array[f64] (null), gzip: bool (true), prefix: String (""), route: ?atomic fn(Request)(String) (null)) atomic fn(Request, atomic fn(Request)(Response))(Response)
// Pushes all metrics of `registry` (the default registry when `null`) to a Prometheus Pushgateway at `base_url` under `job` and optional `grouping` labels, replacing any previously pushed metrics in that group (`PUT`).
+ fn push(base_url: String, job: String, registry: ?atomic Registry (null), grouping: ?Map[String] (null), headers: ?Headers (null), timeout_ms: uint (10000)) void !PushError
// Pushes all metrics of `registry` (the default registry when `null`) to a Prometheus Pushgateway at `base_url` under `job` and optional `grouping` labels, adding to or updating existing metrics in that group without deleting others (`POST`).
+ fn push_add(base_url: String, job: String, registry: ?atomic Registry (null), grouping: ?Map[String] (null), headers: ?Headers (null), timeout_ms: uint (10000)) void !PushError
// Registers a custom `Collector` in the default registry; see `Registry.register`.
+ fn register(collector: $T, names: local &[String]) void
// Returns the metrics of the default registry in the text exposition format 0.0.4.
+ fn text() String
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
// Fallible version of `register` on the default registry; see `Registry.try_register`.
+ fn try_register(collector: $T, names: local &[String]) void !MetricsError
// Removes a metric or collector from the default registry; see `Registry.unregister`.
+ fn unregister(name: String) bool
// Streams the metrics of the default registry to `out`; see `Registry.write`.
+ fn write(out: Writer) void !io:IoError
// Appends the metrics of the default registry to `out`; see `Registry.write_buffer`.
+ fn write_buffer(out: ByteBuffer) uint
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

### handler

Returns an HTTP handler that answers with the metrics of `registry`, the default
registry when not given.

When `gzip` is `true` (the default) and the client sends `Accept-Encoding: gzip`, the
response body is gzip-compressed with `Content-Encoding: gzip`.

```valk
router.add("GET", "/metrics", metrics.handler())
```

### has

Returns `true` if `name` is registered in the default registry; see `Registry.has`.

### histogram

Registers a histogram in the default registry; see `Registry.histogram`.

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

Pass `route` to attach a bounded route label (for example, a normalized route pattern
rather than a raw path with user IDs) as the `route` label. When `gzip` is `true` (the
default), responses to `path` negotiate gzip encoding via `Accept-Encoding`.

```valk
server.add_middleware(metrics.middleware())
```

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

### text

Returns the metrics of the default registry in the text exposition format 0.0.4.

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

### try_register

Fallible version of `register` on the default registry; see `Registry.try_register`.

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

Built-in metrics (`Counter`, `Gauge`, `Histogram`) implement this interface; implement
it on your own class and register it with `Registry.register` or `Registry.try_register`
for dynamic metrics (for example, database pool or cache statistics).

#### collect

Writes this collector's metrics to `out`.

```js
// A value that only goes up, such as requests served or bytes sent.
+ class Counter is Collector {
    // Adds `amount`, which may not be negative or NaN.
    + fn add(amount: f64) void
    // Adds `amount` directly on the atomic integer fast path without float conversion.
    + fn add_u64(amount: u64) void
    // Writes this counter and all of its series to `out`.
    + fn collect(out: Encoder) void
    // Adds 1.
    + fn inc() void
    // Removes the labeled series for `values`, returning `true` if it existed.
    + fn remove(values: local &[String]) bool
    // Removes all labeled series from this metric, freeing their memory and cardinality slots. Panics on an unlabeled metric or a child series.
    + fn reset() void
    // Returns the number of active series (1 for an unlabeled counter or child series).
    + fn series_count() uint
    // Fallible version of `add`; throws `.missing_labels` on a labeled parent metric or `.negative_counter` when `amount` is negative or NaN.
    + fn try_add(amount: f64) void !MetricsError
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

#### collect

Writes this counter and all of its series to `out`.

#### inc

Adds 1.

#### remove

Removes the labeled series for `values`, returning `true` if it existed.

Invalidates cached lookups on all threads. Panics on an unlabeled metric, a child
series, or a label count mismatch.

#### reset

Removes all labeled series from this metric, freeing their memory and cardinality
slots. Panics on an unlabeled metric or a child series.

#### series_count

Returns the number of active series (1 for an unlabeled counter or child series).

#### try_add

Fallible version of `add`; throws `.missing_labels` on a labeled parent metric or
`.negative_counter` when `amount` is negative or NaN.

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
// Writes metrics in the Prometheus text exposition format 0.0.4.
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
    // Writes one floating-point sample line, with optional label names and values.
    + fn sample(name: String, value: f64, label_names: local &[String] (Array[String]{}), label_values: local &[String] (Array[String]{})) void
    // Writes one unsigned integer sample line without float conversion, preserving exact 64-bit precision.
    + fn sample_u64(name: String, value: u64, label_names: local &[String] (Array[String]{}), label_values: local &[String] (Array[String]{})) void
}
```

### Encoder

Writes metrics in the Prometheus text exposition format 0.0.4.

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

#### sample

Writes one floating-point sample line, with optional label names and values.

Panics when `label_names` and `label_values` do not have the same length.

#### sample_u64

Writes one unsigned integer sample line without float conversion, preserving exact
64-bit precision.

Panics when `label_names` and `label_values` do not have the same length.

```js
// A value that goes up and down, such as connections in use or items in a queue.
+ class Gauge is Collector {
    // Adds `amount`, which may be negative.
    + fn add(amount: f64) void
    // Writes this gauge and all of its series to `out`.
    + fn collect(out: Encoder) void
    // Subtracts 1.
    + fn dec() void
    // Adds 1.
    + fn inc() void
    // Removes the labeled series for `values`, returning `true` if it existed.
    + fn remove(values: local &[String]) bool
    // Removes all labeled series from this metric, freeing their memory and cardinality slots. Panics on an unlabeled metric or a child series.
    + fn reset() void
    // Returns the number of active series (1 for an unlabeled gauge or child series).
    + fn series_count() uint
    // Sets the value.
    + fn set(value: f64) void
    // Sets the value to the current Unix time in seconds.
    + fn set_to_current_time() void
    // Subtracts `amount`.
    + fn sub(amount: f64) void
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

Removes all labeled series from this metric, freeing their memory and cardinality
slots. Panics on an unlabeled metric or a child series.

#### series_count

Returns the number of active series (1 for an unlabeled gauge or child series).

#### set

Sets the value.

#### set_to_current_time

Sets the value to the current Unix time in seconds.

#### sub

Subtracts `amount`.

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
    // Writes this histogram and all of its series to `out`.
    + fn collect(out: Encoder) void
    // Returns the number of observations.
    + fn count() u64
    // Records one observation.
    + fn observe(value: f64) void
    // Records the seconds since `start_ns`, a reading of `time.mono_ns()`.
    + fn observe_since(start_ns: uint) void
    // Removes the labeled series for `values`, returning `true` if it existed.
    + fn remove(values: local &[String]) bool
    // Removes all labeled series from this metric, freeing their memory and cardinality slots. Panics on an unlabeled metric or a child series.
    + fn reset() void
    // Returns the number of active series (1 for an unlabeled histogram or child series).
    + fn series_count() uint
    // Returns the sum of all observations.
    + fn sum() f64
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

let start = time.mono_ns()
run_job()
latency.observe_since(start)
```

#### bucket_counts

Returns the cumulative bucket counts in order of the configured upper bounds,
followed by `+Inf` (the total count).

#### collect

Writes this histogram and all of its series to `out`.

#### count

Returns the number of observations.

#### observe

Records one observation.

#### observe_since

Records the seconds since `start_ns`, a reading of `time.mono_ns()`.

Clamps to `0.0` if `start_ns` is in the future.

#### remove

Removes the labeled series for `values`, returning `true` if it existed.

Invalidates cached lookups on all threads. Panics on an unlabeled metric, a child
series, or a label count mismatch.

#### reset

Removes all labeled series from this metric, freeing their memory and cardinality
slots. Panics on an unlabeled metric or a child series.

#### series_count

Returns the number of active series (1 for an unlabeled histogram or child series).

#### sum

Returns the sum of all observations.

#### try_with

Fallible version of `with`; throws `MetricsError` instead of panicking.

#### with

Returns the series for these label values, one for each label name in order, and
creates it on first use.

A repeated call does not allocate; keep the result to skip the lookup altogether.
Panics when called on an unlabeled metric or child series, when the number of
values does not match the label names, or when `max_series` is exceeded.

```js
// Error returned by fallible metric registration and lookup operations.
+ union MetricsError {
    invalid_name
    invalid_label
    invalid_buckets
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
- `invalid_label`: label name is invalid, starts with `__`, is duplicated, or is `le` on a histogram.
- `invalid_buckets`: histogram bucket bounds contain NaN, `-Inf`, are not strictly increasing,
  or have bounds after `+Inf`.
- `duplicate_name`: a metric or histogram sample suffix with that name is already registered.
- `type_mismatch`: `get_or_create_*` found an existing metric with a different type or label set.
- `missing_labels`: an operation requires label values or at least one metric name.
- `unexpected_labels`: `with()` / `try_with()` was called on an unlabeled metric or an already-labeled series.
- `label_count_mismatch`: the number of label values does not match the metric's label names.
- `too_many_series`: creating a new labeled series would exceed `max_series`.
- `negative_counter`: a negative or NaN amount was passed to `Counter.try_add()`.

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
// A set of metrics that are written out together.
+ class Registry {
    // Adds Valk's garbage collector metrics: `valk_gc_heap_bytes`, `valk_gc_heap_peak_bytes`, `valk_gc_shared_pause_last_seconds`, and `valk_gc_shared_pause_max_seconds`.
    + fn add_gc_metrics() void
    // Adds the standard process metrics: `process_cpu_seconds_total`, `process_start_time_seconds`, and on Linux also `process_resident_memory_bytes`, `process_virtual_memory_bytes`, `process_open_fds` and `process_max_fds`.
    + fn add_process_metrics() void
    // Registers a callback collector that writes directly to an `Encoder` on each scrape, avoiding intermediate allocations.
    + fn collect_fn(names: local &[String], callback: atomic fn(Encoder)()) void
    // Registers a counter; with `labels`, one series per combination of their values.
    + fn counter(name: String, help: String, labels: local &[String] (Array[String]{}), max_series: uint (0)) atomic Counter
    // Registers a counter whose value `callback` returns each time the metrics are written; the value should never go down.
    + fn counter_fn(name: String, help: String, callback: atomic fn()(f64)) void
    // Registers a labeled counter whose samples `callback` returns on each scrape.
    + fn counter_fn_labeled(name: String, help: String, labels: local &[String], callback: atomic fn()(Array[Sample])) void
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
    // Returns `true` if a metric named `name` is currently registered.
    + fn has(name: String) bool
    // Registers a histogram; with `labels`, one series per combination of their values.
    + fn histogram(name: String, help: String, labels: local &[String] (Array[String]{}), buckets: ?Array[f64] (null), max_series: uint (0)) atomic Histogram
    // Creates an empty registry.
    + static fn new() atomic Registry
    // Registers a custom `Collector` owning the given metric `names`.
    + fn register(collector: $T, names: local &[String]) void
    // Returns every metric in the text exposition format 0.0.4, in the order they were registered.
    + fn text() String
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
    // Fallible version of `register`; throws `MetricsError` instead of panicking.
    + fn try_register(collector: $T, names: local &[String]) void !MetricsError
    // Removes the metric or collector that registered `name`, freeing its name(s) and any reserved histogram suffixes. Returns `true` if found and removed.
    + fn unregister(name: String) bool
    // Streams every metric in the text exposition format 0.0.4 directly to `out`.
    + fn write(out: Writer) void !io:IoError
    // Appends every metric in the text exposition format 0.0.4 to `out` and returns the number of bytes written.
    + fn write_buffer(out: ByteBuffer) uint
}
```

### Registry

A set of metrics that are written out together.

Most programs use the default registry through the module functions; a registry of
your own keeps a separate set, for example per test. It is safe to use from any
thread. Registering two metrics with the same name panics (use `try_*` or
`get_or_create_*` for fallible registration).

#### add_gc_metrics

Adds Valk's garbage collector metrics: `valk_gc_heap_bytes`,
`valk_gc_heap_peak_bytes`, `valk_gc_shared_pause_last_seconds`, and
`valk_gc_shared_pause_max_seconds`.

#### add_process_metrics

Adds the standard process metrics: `process_cpu_seconds_total`,
`process_start_time_seconds`, and on Linux also `process_resident_memory_bytes`,
`process_virtual_memory_bytes`, `process_open_fds` and `process_max_fds`.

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

#### has

Returns `true` if a metric named `name` is currently registered.

#### histogram

Registers a histogram; with `labels`, one series per combination of their values.

`buckets` are the upper bounds in increasing order, without `+Inf`, which is always
added; `DEFAULT_BUCKETS` when not given. See `linear_buckets`, `exponential_buckets`
and `exponential_buckets_range`. When `max_series` is non-zero, at most that many
labeled series may exist at once.

#### new

Creates an empty registry.

#### register

Registers a custom `Collector` owning the given metric `names`.

`collector` must be `atomic` (thread-safe) and implement `collect(out: Encoder)`.
Panics if `names` is empty, any name is invalid, or any name is already registered.

#### text

Returns every metric in the text exposition format 0.0.4, in the order they were
registered.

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

#### try_register

Fallible version of `register`; throws `MetricsError` instead of panicking.

#### unregister

Removes the metric or collector that registered `name`, freeing its name(s) and
any reserved histogram suffixes. Returns `true` if found and removed.

#### write

Streams every metric in the text exposition format 0.0.4 directly to `out`.

When `out` is a `ByteBuffer`, writes directly into it; for any other `io.Writer`,
streams in small chunks without materializing the full output as a `String`.

#### write_buffer

Appends every metric in the text exposition format 0.0.4 to `out` and returns the
number of bytes written.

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

## Globals for 'main'

```js
// The registry that `metrics.counter`, `metrics.gauge`, `metrics.histogram` and the other module functions use.
+ shared default_registry : Registry
```

### default_registry

The registry that `metrics.counter`, `metrics.gauge`, `metrics.histogram` and the
other module functions use.
