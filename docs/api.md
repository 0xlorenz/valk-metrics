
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

## Classes for 'main'

```js
// Anything that can write Prometheus metrics into an `Encoder` during a scrape.
+ interface Collector {
    // Writes this collector's metrics to `out`.
    + fn collect(out: Encoder) void
}
```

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

```js
// One labeled measurement returned by `gauge_fn_labeled` or `counter_fn_labeled`.
+ struct Sample {
    // Label values in the same order as the metric's label names.
    + labels: Array[String]
    // Sample value.
    + value: f64
}
```

## Globals for 'main'

```js
// The registry that `metrics.counter`, `metrics.gauge`, `metrics.histogram` and the other module functions use.
+ shared default_registry : Registry
```
