
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// Default maximum container nesting depth for config merging, decoding, and validation.
+ value DEFAULT_MAX_DEPTH (64)
// Default maximum number of entries parsed from a `.env` input or config document. Pass `0` to disable.
+ value DEFAULT_MAX_ENTRIES (100_000)
// Default maximum config or `.env` input size in bytes (16 MiB). Pass `0` to disable.
+ value DEFAULT_MAX_FILE_BYTES (16 * 1024 * 1024)
// Default maximum nested `${...}` interpolation depth in `.env` values.
+ value DEFAULT_MAX_INTERPOLATION_DEPTH (16)
// Default maximum expanded value size in bytes for a single `.env` entry (1 MiB). Pass `0` to disable.
+ value DEFAULT_MAX_VALUE_BYTES (1 * 1024 * 1024)
// Hard upper bound on container nesting depth to protect the coroutine stack.
+ value MAX_DEPTH_CEILING (256)
// Hard upper bound on `.env` interpolation recursion depth.
+ value MAX_INTERPOLATION_DEPTH_CEILING (64)
```

## Enums for 'main'

```js
// Kind of leaf-level configuration change reported by `Loader.diff`.
+ enum DiffKind : u8 { added, removed, changed }
```

## Functions for 'main'

```js
// Expands `${VAR}` placeholders and `$$` escapes in `text`.
+ fn expand_string(text: local &[u8], vars: ?Map[String] (null), use_process_env: bool (true), options: DotenvOptions (DotenvOptions{})) String !Error
// Expands `${VAR}` placeholders and `$$` escapes in `text` directly into `out`, returning the number of bytes written.
+ fn expand_string_into(text: local &[u8], out: Writer, vars: ?Map[String] (null), use_process_env: bool (true), options: DotenvOptions (DotenvOptions{})) uint !Error
// Serializes `values` into `.env` format with proper quoting and escaping for round-trip parsing.
+ fn format_dotenv(values: Map[String], sort_keys: bool (true)) String
// Serializes `values` in `.env` format into a caller-provided mutable byte slice `out` and returns the number of bytes written.
+ fn format_dotenv_in(values: Map[String], out: local mut &[u8], sort_keys: bool (true)) uint !io:IoError
// Serializes `values` in `.env` format directly to an `io.Writer` and returns the bytes written.
+ fn format_dotenv_into(values: Map[String], out: Writer, sort_keys: bool (true)) uint !io:IoError
// Reads a `.env` file, parses it, and sets variables in the process environment.
+ fn load_dotenv(path: String (".env"), override_existing: bool (false)) Map[String] !Error
// Loads a `.env` file into the process environment if it exists.
+ fn load_dotenv_if_exists(path: String (".env"), override_existing: bool (false)) Map[String] !Error
// Loads a `.env` file into the process environment if it exists, enforcing `options`.
+ fn load_dotenv_if_exists_with(path: String (".env"), override_existing: bool (false), options: DotenvOptions (DotenvOptions{})) Map[String] !Error
// Reads a `.env` file with custom `DotenvOptions`, parses it, and sets variables in the process environment.
+ fn load_dotenv_with(path: String (".env"), override_existing: bool (false), options: DotenvOptions (DotenvOptions{})) Map[String] !Error
// Loads configuration directly from process environment variables into `T`.
+ fn load_env[T](prefix: String (""), separator: String ("__")) T !Error
// Loads a single configuration file (`.json`, `.toml`, `.yaml`, `.yml`, or `.env`) into `T`.
+ fn load_file[T](path: String) T !Error
// Parses `.env` formatted text into a map of key-value strings.
+ fn parse_dotenv(text: String) Map[String] !Error
// Parses `.env` formatted bytes (`local &[u8]`, `String`, or `ByteBuffer`) into a map of key-value strings, enforcing limits from `options`.
+ fn parse_dotenv_bytes(input: local &[u8], options: DotenvOptions (DotenvOptions{}), source: String (".env")) Map[String] !Error
// Parses `.env` input with explicit `base_env` fallback and hermetic `use_process_env` control.
+ fn parse_dotenv_with(text: String | local &[u8], base_env: ?Map[String] (null), use_process_env: bool (true), options: ?DotenvOptions (null), source: String (".env")) Map[String] !Error
// Parses a human-readable duration string into a `time.Duration`.
+ fn parse_duration(text: local &[u8]) Duration !Error
// Parses a human-readable byte size string into a `ByteSize`.
+ fn parse_size(text: local &[u8]) ByteSize !Error
// Formats `data` as JSON with all `$tag(secret)` fields replaced by `"[REDACTED]"`.
+ fn redact_debug(data: $T, pretty: bool (false)) String
// Streams `data` encoded as redacted JSON into a caller-provided mutable byte slice `out` and returns the number of bytes written.
+ fn redact_debug_in(data: $T, out: local mut &[u8], pretty: bool (false)) uint !io:IoError
// Streams `data` encoded as redacted JSON directly to an `io.Writer` and returns the bytes written, without building an intermediate `json.Value` DOM tree.
+ fn redact_debug_into(data: $T, out: Writer, pretty: bool (false)) uint !io:IoError
// Formats `data` as TOML with all `$tag(secret)` fields replaced by `"[REDACTED]"`.
+ fn redact_toml(data: $T, options: EncodeOptions (.{})) String
// Writes `data` encoded as redacted TOML directly to `out` and returns the bytes written.
+ fn redact_toml_into(data: $T, out: Writer, options: EncodeOptions (.{})) uint !io:IoError
// Converts `data` into a `json.Value` with all `$tag(secret)` fields replaced by `"[REDACTED]"`.
+ fn redact_value(data: $T) Value
// Formats `data` as YAML with all `$tag(secret)` fields replaced by `"[REDACTED]"`.
+ fn redact_yaml(data: $T, options: EncodeOptions (.{})) String
// Writes `data` encoded as redacted YAML directly to `out` and returns the bytes written.
+ fn redact_yaml_into(data: $T, out: Writer, options: EncodeOptions (.{})) uint !io:IoError
// Formats `values` in `.env` format and writes the result to `path`.
+ fn write_dotenv_file(path: String, values: Map[String], sort_keys: bool (true)) void !Error
```

## Classes for 'main'

```js
// A byte count / data size value supporting SI decimal (`KB`, `MB`, `GB`, `TB`, `PB`) and IEC binary (`KiB`, `MiB`, `GiB`, `TiB`, `PiB`) units.
+ struct ByteSize {
    // Raw size in bytes.
    + bytes: u64

    + fn equals(other: ByteSize) bool
    // Returns the size in decimal gigabytes (`bytes / 1000^3`).
    + fn gb() float
    // Returns the size in binary gibibytes (`bytes / 1024^3`).
    + fn gib() float
    + fn greater_or_equal(other: ByteSize) bool
    + fn greater_than(other: ByteSize) bool
    // Returns the size in decimal kilobytes (`bytes / 1000`).
    + fn kb() float
    // Returns the size in binary kibibytes (`bytes / 1024`).
    + fn kib() float
    + fn less_or_equal(other: ByteSize) bool
    + fn less_than(other: ByteSize) bool
    // Returns the size in decimal megabytes (`bytes / 1000^2`).
    + fn mb() float
    // Returns the size in binary mebibytes (`bytes / 1024^2`).
    + fn mib() float
    + fn minus(other: ByteSize) ByteSize
    // Creates a `ByteSize` from a raw byte count.
    + static fn of_bytes(n: u64) ByteSize
    // Creates a `ByteSize` from decimal gigabytes (`1000^3` bytes).
    + static fn of_gb(n: u64) ByteSize
    // Creates a `ByteSize` from binary gibibytes (`1024^3` bytes).
    + static fn of_gib(n: u64) ByteSize
    // Creates a `ByteSize` from decimal kilobytes (`1000` bytes).
    + static fn of_kb(n: u64) ByteSize
    // Creates a `ByteSize` from binary kibibytes (`1024` bytes).
    + static fn of_kib(n: u64) ByteSize
    // Creates a `ByteSize` from decimal megabytes (`1000^2` bytes).
    + static fn of_mb(n: u64) ByteSize
    // Creates a `ByteSize` from binary mebibytes (`1024^2` bytes).
    + static fn of_mib(n: u64) ByteSize
    // Creates a `ByteSize` from decimal terabytes (`1000^4` bytes).
    + static fn of_tb(n: u64) ByteSize
    // Creates a `ByteSize` from binary tebibytes (`1024^4` bytes).
    + static fn of_tib(n: u64) ByteSize
    // Parses a human-readable byte size string (such as `"10MB"`, `"512MiB"`, `"1.5GB"`, `"4096"`).
    + static fn parse(text: local &[u8]) ByteSize !Error
    + fn plus(other: ByteSize) ByteSize
    // Formats this size as a compact round-trippable string (such as `"512MiB"`, `"10MB"`, or `"1536B"`).
    + fn to_string() String
    // Formats this size into a caller-provided byte slice `out` with zero heap allocations.
    + fn to_string_in(out: local mut &[u8]) uint !io:IoError
    // Formats this size directly to an `io.Writer` and returns the bytes written.
    + fn to_string_into(out: Writer) uint !io:IoError
}
```

```js
// A single leaf-level difference between two `Loader` snapshots returned by `Loader.diff`.
+ struct ConfigDiff {
    // Whether the key was added, removed, or changed.
    + kind: DiffKind
    // Source label in the target loader (`""` when `kind == DiffKind.removed`).
    + new_source: String
    // New value (`null` when `kind == DiffKind.removed`).
    + new_value: Value
    // Source label in the base loader (`""` when `kind == DiffKind.added`).
    + old_source: String
    // Previous value (`null` when `kind == DiffKind.added`).
    + old_value: Value
    // Dotted key path of the differing entry.
    + path: String
}
```

```js
// A single `.env` entry yielded by `DotenvScanner.next()`.
+ local struct DotenvEntry {
    // The parsed variable name.
    + key: local &[u8]
    // 1-based line number where this entry started.
    + line: uint
    // The parsed variable value.
    + value: local &[u8]

    // Copies `key` into an owned `String`.
    + fn key_string() String
    // Copies `value` into an owned `String`.
    + fn value_string() String
}
```

```js
// Safety limits and environment behavior for `.env` parsing and scanning.
+ struct DotenvOptions {
    // Maximum input length in bytes (default `DEFAULT_MAX_FILE_BYTES`; `0` disables).
    + max_bytes: uint
    // Maximum number of entries allowed (default `DEFAULT_MAX_ENTRIES`; `0` disables).
    + max_entries: uint
    // Maximum nested `${...}` interpolation depth (default `DEFAULT_MAX_INTERPOLATION_DEPTH`, clamped to `MAX_INTERPOLATION_DEPTH_CEILING`).
    + max_interpolation_depth: uint
    // Maximum expanded byte length of any single value (default `DEFAULT_MAX_VALUE_BYTES`; `0` disables).
    + max_value_bytes: uint
    // Whether `${VAR}` interpolation falls back to the process environment (`core.getenv`) when not found in earlier entries or `base_env` (default `true`).
    + use_process_env: bool
}
```

```js
// Zero-copy, pull-based streaming `.env` scanner over a borrowed byte slice (`local &[u8]`, `String`, or `ByteBuffer`).
+ local struct DotenvScanner {
    // Number of entries yielded so far.
    + get count: uint
    // Whether the scanner has reached the end of input.
    + get done: bool
    // Current 1-based line number of the scanner cursor.
    + get line: uint
    // Creates a streaming scanner over `input` (accepts `String`, `ByteBuffer`, or `local &[u8]`).
    + static fn new(input: local &[u8], options: DotenvOptions (DotenvOptions{}), base_env: ?Map[String] (null), source: String (".env")) DotenvScanner !Error
    // Reads and returns the next `.env` entry, or `null` at the end of input.
    + fn next() ?DotenvEntry !Error
    // Rewinds this scanner back to the start of its current input while reusing internal buffers.
    + fn reset() void
    // Returns a scanner over a new `input` slice while reusing this scanner's internal scratch buffer and interpolation map capacity.
    + fn reuse(input: local &[u8], options: DotenvOptions (DotenvOptions{}), base_env: ?Map[String] (null), source: String (".env")) DotenvScanner !Error
}
```

```js
// Thrown when loading, parsing, or decoding configuration fails.
+ union Error {
    io(String, String, String)
    syntax(String, String, uint)
    format(String, String)
    missing(String, String, String)
    type(String, String, String)

    + get line: uint
    + get message: String
    + get path: String
    + get source: String
    + fn to_string() String
}
```

```js
// Layered configuration builder that merges JSON, TOML, YAML, `.env`, environment variables, typed defaults, and explicit overrides in priority order (later sources override earlier ones).
+ class Loader {
    // Parses CLI flag overrides from `args` (such as `core.args()`) and merges them as the next override layer.
    + fn add_args(args: Array[String], prefix: String ("--"), separator: String (".")) Loader
    // Seeds the loader with default values extracted from a typed Valk class or struct `obj`.
    + fn add_defaults(obj: $T, source: String ("defaults")) Loader
    // Loads all supported configuration files (`.json`, `.toml`, `.yaml`, `.yml`, `.env`, `.env.*`) from `dir_path` in ascending sorted path order.
    + fn add_dir(dir_path: String, required: bool (true), recursive: bool (false)) Loader !Error
    // Parses `.env` text and merges its entries as the next configuration layer.
    + fn add_dotenv(text: String, prefix: String (""), separator: String ("__"), source: String (".env")) Loader !Error
    // Parses `.env` bytes (`local &[u8]`, `String`, or `ByteBuffer`) and merges its entries as the next configuration layer.
    + fn add_dotenv_bytes(data: local &[u8], prefix: String (""), separator: String ("__"), source: String (".env")) Loader !Error
    // Reads and merges a `.env` file as the next configuration layer.
    + fn add_dotenv_file(path: String (".env"), required: bool (false), prefix: String (""), separator: String ("__")) Loader !Error
    // Reads process environment variables as the next configuration layer.
    + fn add_env(prefix: String (""), separator: String ("__")) Loader
    // Adds a map of environment-style variables as the next configuration layer.
    + fn add_env_map(values: Map[String], prefix: String (""), separator: String ("__"), source: String ("env")) Loader
    // Reads and merges a configuration file, dispatching by extension.
    + fn add_file(path: String, required: bool (true)) Loader !Error
    // Loads all configuration files matching `pattern` (via `fs.glob`) in sorted order.
    + fn add_glob(pattern: String, required: bool (false)) Loader !Error
    // Parses JSON text and deep-merges it as the next configuration layer.
    + fn add_json(text: String, source: String ("json")) Loader !Error
    // Parses JSON directly from a borrowed byte slice (`local &[u8]`, `String`, or `ByteBuffer`) and deep-merges it as the next configuration layer.
    + fn add_json_bytes(data: local &[u8], source: String ("json")) Loader !Error
    // Reads and merges a JSON configuration file.
    + fn add_json_file(path: String, required: bool (true)) Loader !Error
    // Merges a map of string overrides (for example from CLI flags) as the next layer.
    + fn add_map(values: Map[String], separator: String (".")) Loader
    // Reads and merges a profile-specific configuration file derived from `base_path` and `profile`.
    + fn add_profile_file(base_path: String, profile: String, required: bool (false)) Loader !Error
    // Parses TOML text and deep-merges it as the next configuration layer.
    + fn add_toml(text: String, source: String ("toml")) Loader !Error
    // Parses TOML directly from a borrowed byte slice (`local &[u8]`, `String`, or `ByteBuffer`) and deep-merges it as the next configuration layer.
    + fn add_toml_bytes(data: local &[u8], source: String ("toml")) Loader !Error
    // Reads and merges a TOML configuration file.
    + fn add_toml_file(path: String, required: bool (true)) Loader !Error
    // Parses YAML text and deep-merges it as the next configuration layer.
    + fn add_yaml(text: String, source: String ("yaml")) Loader !Error
    // Parses YAML directly from a borrowed byte slice (`local &[u8]`, `String`, or `ByteBuffer`) and deep-merges it as the next configuration layer.
    + fn add_yaml_bytes(data: local &[u8], source: String ("yaml")) Loader !Error
    // Reads and merges a YAML configuration file.
    + fn add_yaml_file(path: String, required: bool (true)) Loader !Error
    // Clears all merged values, provenance metadata, and captured environment variables while preserving `options`, allowing this `Loader` to be reused.
    + fn clear() Loader
    // Returns an independent deep copy of this loader so callers can branch a shared base configuration across tests or requests without mutating the original.
    + fn clone() Loader
    // Computes a sorted leaf-level diff from `this` (old) to `other` (new).
    + fn diff(other: Loader) Array[ConfigDiff]
    // Expands `${VAR}`, `${VAR:-default}`, `${VAR-default}`, `${VAR:+alt}`, `${VAR+alt}`, `${VAR:?err}`, `${VAR?err}`, and `$$` escapes across all string values currently in this loader.
    + fn expand_env(extra_vars: ?Map[String] (null)) Loader !Error
    // Returns the list of configuration file paths loaded into this loader, in load order.
    + fn files() Array[String]
    // Returns a cloned `json.Value` at dotted path `path`, or `null` when absent.
    + fn get(path: String) ?(Value)
    // Returns the boolean value at dotted path `path`, coercing strings from env/override layers, or `null` when absent or not a valid boolean.
    + fn get_bool(path: String) ?bool
    // Returns the `time.Duration` at dotted path `path` (from a duration string or numeric milliseconds), or `null` when absent or invalid.
    + fn get_duration(path: String) ?Duration
    // Returns the floating-point value at dotted path `path`, coercing strings from env/override layers, or `null` when absent or not a valid number.
    + fn get_float(path: String) ?float
    // Returns the integer value at dotted path `path`, coercing strings from env/override layers, or `null` when absent or not a valid integer.
    + fn get_int(path: String) ?int
    // Returns the `ByteSize` at dotted path `path` (from a size string like `"512MiB"` or a non-negative byte count), or `null` when absent or invalid.
    + fn get_size(path: String) ?ByteSize
    // Returns the string value at dotted path `path`, or `null` when absent or not a string.
    + fn get_string(path: String) ?String
    // Returns whether dotted path `path` exists in the merged configuration tree.
    + fn has(path: String) bool
    // Returns the ordered list of every source label that wrote `path` (earliest to latest), or an empty array when `path` is absent.
    + fn history_of(path: String) Array[String]
    // Returns all leaf dotted key paths present in the merged configuration tree in sorted order.
    + fn keys() Array[String]
    // Returns the ordered list of layer labels merged into this loader.
    + fn layers() Array[String]
    // Decodes the merged configuration into a class or struct `T`.
    + fn load[T]() T !Error
    // Decodes the merged configuration into `T`, failing with `.type` if any unrecognized key is present in the configuration tree.
    + fn load_strict[T]() T !Error
    // Deep-merges another `Loader` on top of `this` without mutating `other`.
    + fn merge(other: Loader) Loader !Error
    // Creates an empty configuration loader with default safety limits.
    + static fn new() Loader
    // Returns a cloned `json.Value` snapshot of this loader with all `$tag(secret)` fields declared on schema `T` replaced by `"[REDACTED]"`.
    + fn redact_value[T]() Value
    // Removes the entry at dotted path `path` (and any nested child metadata if it was an object). Returns `true` if a matching key existed and was removed.
    + fn remove(path: String) bool
    // Alias for `clear()` to reset this loader for reuse while preserving `options`.
    + fn reset() Loader
    // Sets a single string override at dotted path `key` (such as `"db.port"`).
    + fn set(key: String, value: String) Loader
    // Replaces this loader's `LoaderOptions` and returns `this` for chaining.
    + fn set_options(options: LoaderOptions) Loader
    // Sets a typed `json.Value` override at dotted path `key`.
    + fn set_value(key: String, value: Value) Loader
    // Returns the source label that last wrote `path`, or `null` when absent.
    + fn source_of(path: String) ?String
    // Returns a map from every leaf dotted key path to the source label that last wrote it.
    + fn sources() Map[String]
    // Returns a new independent `Loader` scoped to the nested object at dotted path `prefix`.
    + fn sub(prefix: String) Loader
    // Flattens the merged configuration tree into `.env` format (`PREFIX_KEY__SUB=value`).
    + fn to_dotenv(prefix: String (""), separator: String ("__"), sort_keys: bool (true)) String
    // Exports the merged configuration tree as a JSON string.
    + fn to_json(pretty: bool (false)) String
    // Streams the merged configuration tree as JSON directly to `out` and returns bytes written.
    + fn to_json_into(out: Writer, pretty: bool (false)) uint !io:IoError
    // Exports the merged configuration tree as JSON with all `$tag(secret)` fields declared on schema `T` replaced by `"[REDACTED]"`.
    + fn to_redacted_json[T](pretty: bool (false)) String
    // Exports the merged configuration tree as TOML with all `$tag(secret)` fields declared on schema `T` replaced by `"[REDACTED]"`.
    + fn to_redacted_toml[T](options: EncodeOptions (.{})) String
    // Exports the merged configuration tree as YAML with all `$tag(secret)` fields declared on schema `T` replaced by `"[REDACTED]"`.
    + fn to_redacted_yaml[T](options: EncodeOptions (.{})) String
    // Exports the merged configuration tree as a TOML string.
    + fn to_toml(options: EncodeOptions (.{})) String
    // Streams the merged configuration tree as TOML directly to `out` and returns bytes written.
    + fn to_toml_into(out: Writer, options: EncodeOptions (.{})) uint !io:IoError
    // Exports the merged configuration tree as a YAML string.
    + fn to_yaml(options: EncodeOptions (.{})) String
    // Streams the merged configuration tree as YAML directly to `out` and returns bytes written.
    + fn to_yaml_into(out: Writer, options: EncodeOptions (.{})) uint !io:IoError
    // Returns all dotted key paths in the merged configuration that do not match any field in `T`.
    + fn unknown_keys[T]() Array[String]
    // Controls whether `$tag(env)` lookups and `.env` interpolation may read the process environment (`core.getenv`). Set to `false` for hermetic loading in tests or sandboxes.
    + fn use_process_env(enabled: bool) Loader
    // Validates the merged configuration against `T` and returns all errors found instead of stopping at the first failure.
    + fn validate[T](strict: bool (false)) Array[Error]
    // Returns a deep-cloned `json.Value` snapshot of the merged configuration tree.
    + fn value() Value
    // Creates an empty configuration loader with custom `LoaderOptions`.
    + static fn with_options(options: LoaderOptions) Loader
}
```

```js
// Safety limits and environment behavior for `Loader`.
+ struct LoaderOptions {
    // Whether `load`, `load_strict`, and `validate` automatically expand `${VAR}` / `${VAR:-default}` / `${VAR:?err}` placeholders and `$$` escapes across all string values (default `false`).
    + expand_env: bool
    // Maximum nesting depth for parsing, merging, decoding, and validation (default `DEFAULT_MAX_DEPTH`, clamped to `MAX_DEPTH_CEILING`).
    + max_depth: uint
    // Maximum number of entries parsed per input document (default `DEFAULT_MAX_ENTRIES`; `0` disables).
    + max_entries: uint
    // Maximum file or input size in bytes (default `DEFAULT_MAX_FILE_BYTES`; `0` disables).
    + max_file_bytes: uint
    // Maximum nested `${...}` interpolation depth in `.env` layers (default `DEFAULT_MAX_INTERPOLATION_DEPTH`).
    + max_interpolation_depth: uint
    // Maximum expanded byte length of any single `.env` value (default `DEFAULT_MAX_VALUE_BYTES`; `0` disables).
    + max_value_bytes: uint
    // Whether `$tag(env)` lookups and `.env` interpolation may fall back to the process environment (`core.getenv`, default `true`).
    + use_process_env: bool
}
```

```js
// Live configuration holder with atomic hot-reload and filesystem watching.
+ class Reloader[T] {
    // Checks whether any watched file has changed (modified, created, replaced, or deleted) since the last load and reloads if so.
    + fn check() bool !Error
    // Stops watching and releases the underlying OS filesystem watcher.
    + fn close() void
    // Whether `close()` has been called on this reloader.
    + get closed: bool
    // Returns the latest valid loaded configuration.
    + get current: T
    // Convenience constructor that reloads `paths` in order into a fresh `Loader` (plus an optional `env_prefix` layer) and decodes into `T`.
    + static fn from_files(paths: Array[String], env_prefix: String (""), strict: bool (false), required: bool (true), options: LoaderOptions (LoaderOptions{})) Reloader[T] !Error
    // Creates a reloader that watches `paths` and builds configuration via `load_fn`.
    + static fn new(paths: Array[String], load_fn: fn()(T !Error)) Reloader[T] !Error
    // Registers a callback invoked with `(previous, current)` after every successful reload.
    + fn on_change(cb: fn(T, T)()) Reloader[T]
    // Registers a callback invoked when a reload triggered by `watch()` fails.
    + fn on_error(cb: fn(Error)()) Reloader[T]
    // Returns the watched file paths in order.
    + get paths: Array[String]
    // Unconditionally reloads configuration via `load_fn`, updates `current` and `version`, refreshes file snapshots, and invokes `on_change` callbacks.
    + fn reload() T !Error
    // Monotonically increasing reload counter (starts at `1` after initial load).
    + get version: uint
    // Continuously watches files for changes until `close()` is called.
    + fn watch(debounce_ms: uint (50)) void
    // Waits up to `timeout_ms` (`0` = forever) for a filesystem change to any watched file, debounces rapid saves for `debounce_ms`, and reloads when a change is observed.
    + fn watch_once(timeout_ms: uint (0), debounce_ms: uint (50)) bool !Error
}
```
