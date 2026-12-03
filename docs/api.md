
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

## Functions for 'main'

```js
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
+ fn parse_duration(text: String) Duration !Error
// Formats `data` as JSON with all `$tag(secret)` fields replaced by `"[REDACTED]"`.
+ fn redact_debug(data: $T, pretty: bool (false)) String
// Streams `data` encoded as redacted JSON into a caller-provided mutable byte slice `out` and returns the number of bytes written.
+ fn redact_debug_in(data: $T, out: local mut &[u8], pretty: bool (false)) uint !io:IoError
// Streams `data` encoded as redacted JSON directly to an `io.Writer` and returns the bytes written, without building an intermediate `json.Value` DOM tree.
+ fn redact_debug_into(data: $T, out: Writer, pretty: bool (false)) uint !io:IoError
// Converts `data` into a `json.Value` with all `$tag(secret)` fields replaced by `"[REDACTED]"`.
+ fn redact_value(data: $T) Value
```

## Classes for 'main'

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
    // Seeds the loader with default values extracted from a typed Valk class or struct `obj`.
    + fn add_defaults(obj: $T, source: String ("defaults")) Loader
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
    // Parses JSON text and deep-merges it as the next configuration layer.
    + fn add_json(text: String, source: String ("json")) Loader !Error
    // Parses JSON directly from a borrowed byte slice (`local &[u8]`, `String`, or `ByteBuffer`) and deep-merges it as the next configuration layer.
    + fn add_json_bytes(data: local &[u8], source: String ("json")) Loader !Error
    // Reads and merges a JSON configuration file.
    + fn add_json_file(path: String, required: bool (true)) Loader !Error
    // Merges a map of string overrides (for example from CLI flags) as the next layer.
    + fn add_map(values: Map[String], separator: String (".")) Loader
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
    // Returns a cloned `json.Value` at dotted path `path`, or `null` when absent.
    + fn get(path: String) ?(Value)
    // Returns the boolean value at dotted path `path`, coercing strings from env/override layers, or `null` when absent or not a valid boolean.
    + fn get_bool(path: String) ?bool
    // Returns the floating-point value at dotted path `path`, coercing strings from env/override layers, or `null` when absent or not a valid number.
    + fn get_float(path: String) ?float
    // Returns the integer value at dotted path `path`, coercing strings from env/override layers, or `null` when absent or not a valid integer.
    + fn get_int(path: String) ?int
    // Returns the string value at dotted path `path`, or `null` when absent or not a string.
    + fn get_string(path: String) ?String
    // Returns whether dotted path `path` exists in the merged configuration tree.
    + fn has(path: String) bool
    // Returns all leaf dotted key paths present in the merged configuration tree in sorted order.
    + fn keys() Array[String]
    // Decodes the merged configuration into a class or struct `T`.
    + fn load[T]() T !Error
    // Decodes the merged configuration into `T`, failing with `.type` if any unrecognized key is present in the configuration tree.
    + fn load_strict[T]() T !Error
    // Creates an empty configuration loader with default safety limits.
    + static fn new() Loader
    // Sets a single string override at dotted path `key` (such as `"db.port"`).
    + fn set(key: String, value: String) Loader
    // Replaces this loader's `LoaderOptions` and returns `this` for chaining.
    + fn set_options(options: LoaderOptions) Loader
    // Sets a typed `json.Value` override at dotted path `key`.
    + fn set_value(key: String, value: Value) Loader
    // Returns the source label that last wrote `path`, or `null` when absent.
    + fn source_of(path: String) ?String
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
