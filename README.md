# valk-config

`.env` parsing/loading/serialization and layered typed configuration (JSON, TOML, YAML, `.env`, environment variables, CLI flags, typed defaults, profiles, directories/globs, interpolation, hot-reload, and overrides) into `$tag`-annotated classes and structs for [Valk](https://valk-lang.dev).

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-config
```

## Quick Start

```rust
use config
use valk.time

enum LogLevel : int {
    debug (1)
    info (2)
    warn (3)
    error (4)
}

class DatabaseConfig {
    host: String ("localhost")
    port: uint (5432)
    timeout: time.Duration (time.Duration.of_seconds(5))
    password: String ("") $tag(env: "DB_PASSWORD", secret, required)
}

class AppConfig {
    name: String ("service")
    debug: bool (false)
    level: LogLevel (LogLevel.info)
    features: Array[String] (.{})
    db: DatabaseConfig
    internal: String ("local") $tag(config: "-")
}

fn main() {
    let loader = config.Loader.new()
    loader.add_file("config.toml") ! panic(E.message)
    loader.add_profile_file("config.toml", "production") ! panic(E.message)
    loader.add_dotenv_file(".env") ! panic(E.message)
    loader.add_env("APP_")
    loader.add_args(core.args())
    loader.set("db.port", "6432")

    let cfg = loader.load_strict[AppConfig]() ! panic(E.message)
    println(config.redact_debug(cfg, true))
}
```

Or load a single file (`.json`, `.toml`, `.yaml`, `.yml`, or `.env`) or process environment directly:

```rust
let cfg = config.load_file[AppConfig]("config.toml") ! panic(E.message)
let env_cfg = config.load_env[AppConfig]("APP_") ! panic(E.message)
```

## Two Complementary Safe APIs

`valk-config` provides both an ergonomic high-level API and a zero-copy / streaming high-performance API, with both sets enforcing identical bounds checks and DoS limits:

| Use case | Simple / Ergonomic API | High-Performance / Streaming API |
|---|---|---|
| Parse `.env` | `parse_dotenv(text)`, `parse_dotenv_with(...)` | `DotenvScanner.new(bytes, opts)` (zero-copy slices + `reset`/`reuse`), `parse_dotenv_bytes(bytes, opts)` |
| Format `.env` | `format_dotenv(map, sort_keys: true)`, `write_dotenv_file(path, map)` | `format_dotenv_into(map, writer)`, `format_dotenv_in(map, slice)` |
| Expand `${VAR}` | `expand_string(text, vars)`, `loader.expand_env(vars)` | `expand_string_into(text, writer, vars)` |
| Add config layers | `add_json`, `add_toml`, `add_yaml`, `add_dotenv`, `add_file`, `add_profile_file`, `add_dir`, `add_glob`, `add_args` | `add_json_bytes`, `add_toml_bytes`, `add_yaml_bytes`, `add_dotenv_bytes` (accept `local &[u8]`) |
| Export & redact | `redact_debug`, `redact_toml`, `redact_yaml`, `loader.to_json`/`to_toml`/`to_yaml`/`to_dotenv` | `redact_debug_into`/`_in`, `redact_toml_into`, `redact_yaml_into`, `loader.to_*_into(writer)` |
| Reuse / branch loaders | `Loader.new()`, `Loader.with_options(opts)`, `loader.sub(prefix)`, `loader.merge(other)` | `loader.clear()` / `reset()` (reuse buffers), `loader.clone()` (branch shared base config) |

## `.env` Parsing, Loading & Serialization

```rust
// Parse .env text without modifying the process environment
let vars = config.parse_dotenv(text) ! panic(E.message)

// Hermetic parse with explicit fallback map (no shell env leakage)
let isolated = config.parse_dotenv_with(text, base_env, false) ! panic(E.message)

// Zero-copy streaming scan over a byte slice / ByteBuffer
let scanner = config.DotenvScanner.new(buf.view(0, buf.length)) ! panic(E.message)
while true {
    let entry = scanner.next() ! panic(E.message)
    if !isset(entry) : break
    // entry.key and entry.value are borrowed local &[u8] slices
    println(entry.key_string() + "=" + entry.value_string())
}

// Load .env into the process environment (does not overwrite existing vars by default)
config.load_dotenv(".env") ! panic(E.message)
config.load_dotenv_if_exists(".env", false) ! panic(E.message)
config.load_dotenv_with(".env", false, config.DotenvOptions { max_entries: 1000 }) ! panic(E.message)

// Serialize back to .env format (sorted deterministically by default)
let env_text = config.format_dotenv(vars)
config.format_dotenv_into(vars, writer) ! panic("write failed")
config.write_dotenv_file(".env.generated", vars) ! panic(E.message)
```

Supported `.env` syntax:
- UTF-8 BOM stripping, CRLF / LF / bare CR line endings, `#` comments, and blank lines
- Optional `export KEY=VALUE` prefix (while preserving literal keys named `export` such as `export = value`)
- Unquoted values (trimmed, inline `# comment` after whitespace stripped)
- Single-quoted (`'...'`) and backtick-quoted (`` `...` ``) literal strings (multiline supported, no escapes or interpolation)
- Double-quoted strings (`"..."`, multiline supported, `\n`, `\r`, `\t`, `\"`, `\\`, `\$`)
- POSIX variable interpolation with `\$` and `$$` escapes and short-circuit evaluation: `${VAR}`, `${VAR:-default}`, `${VAR-default}`, `${VAR:+alt}`, `${VAR+alt}`, `${VAR:?error}`, `${VAR?error}`

## Layered Configuration

`Loader` merges layers in the exact order they are added (later sources win). Nested objects/tables are deep-merged, so overriding `db.port` via `APP_DB__PORT=6432` preserves `db.host` from `config.toml`. Within a single layer, distinct keys (such as `api-v1` and `api_v1` in a `Map[V]`) are preserved exactly, while cross-layer merging normalizes ASCII case and `-`/`_`.

- `loader.add_defaults(obj, source: "defaults")` — seed layers from a Valk struct/class
- `loader.add_json(text)` / `add_json_bytes(data)` / `add_json_file(path, required: true)`
- `loader.add_toml(text)` / `add_toml_bytes(data)` / `add_toml_file(path, required: true)`
- `loader.add_yaml(text)` / `add_yaml_bytes(data)` / `add_yaml_file(path, required: true)`
- `loader.add_dotenv(text)` / `add_dotenv_bytes(data)` / `add_dotenv_file(path: ".env", required: false)`
- `loader.add_file(path, required: true)` — dispatches `.json`, `.toml`, `.yaml`, `.yml`, `.env`, and `.env.*`
- `loader.add_profile_file(base_path, profile, required: false)` — loads profile overlays (e.g. `config.prod.toml`, `.env.staging`)
- `loader.add_dir(dir_path, required: true, recursive: false)` / `add_glob(pattern, required: false)` — load sorted config files from directories or globs
- `loader.add_env(prefix: "", separator: "__")` / `add_env_map(values, prefix, separator, source)`
- `loader.add_args(args, prefix: "--", separator: ".")` — parse CLI flags (`--key=val`, `--key val`, `--flag`, `--no-flag`, stops at `--`)
- `loader.add_map(values, separator: ".")` / `set(key, value)` / `set_value(key, json_val)` / `remove(path)`
- `loader.expand_env(extra_vars)` / `LoaderOptions { expand_env: true }` — expand `${VAR}`, `${VAR:-default}`, `${VAR:?err}`, config references (`${db.host}`), and `$$` escapes across all string values
- `loader.merge(other)` / `loader.sub(prefix)` / `loader.diff(other)` — compose, slice subtrees, and diff config snapshots
- `loader.use_process_env(false)` — disable `core.getenv` fallback for hermetic tests and sandboxes
- `loader.clear()` / `reset()` / `clone()` — reset for reuse or branch a base configuration
- Inspection & provenance helpers: `source_of(path)`, `history_of(path)`, `sources()`, `layers()`, `files()`, `has(path)`, `get(path)`, `get_string(path)`, `get_int(path)`, `get_float(path)`, `get_bool(path)`, `get_duration(path)`, `get_size(path)`, `keys()`, `value()`
- Snapshot export & schema redaction: `to_json`/`to_json_into`, `to_toml`/`to_toml_into`, `to_yaml`/`to_yaml_into`, `to_dotenv`, `redact_value[T]()`, `to_redacted_json[T]()`, `to_redacted_toml[T]()`, `to_redacted_yaml[T]()`

## Hot-Reload (`Reloader[T]`)

```rust
let reloader = config.Reloader[AppConfig].from_files(
    Array[String]{ "config.toml", "config.local.yaml" },
    "APP_",
) ! panic(E.message)
defer { reloader.close() }

reloader.on_change(fn(old_cfg: AppConfig, new_cfg: AppConfig) {
    println("Reloaded config v" + reloader.version)
})
reloader.on_error(fn(err: config.Error) {
    println("Keeping previous config after invalid reload: " + err.message)
})

// Poll on demand or watch continuously in a coroutine (handles atomic editor renames + debouncing)
let changed = reloader.check() ! panic(E.message)
// co reloader.watch(50)
```

## Strict Decoding, Multi-Error Validation & Hooks

```rust
// Reject typos / unrecognized keys (fails with .type on unknown keys)
let cfg = loader.load_strict[AppConfig]() ! panic(E.message)

// Inspect unrecognized keys directly
let typos = loader.unknown_keys[AppConfig]()

// Collect ALL missing, type, unknown-key, and hook validation errors at once
let errs = loader.validate[AppConfig](true)
```

If any decoded class or struct defines a `+ fn validate() !ErrT` method, it is automatically invoked after decoding (both in `load` / `load_strict` and `validate`). Custom leaf types can also define `+ static fn from_config_string(text: String) SELF !ErrT` (for detailed error messages) or `from_json_value` / `to_json_string`.

## Field Tags

Both `$tag(...)` and backtick shorthand (`` `...` ``) are supported:

- `$tag(config: "name")` — rename the configuration key (falls back to `json`, `toml`, `yaml`, then `prop.name`)
- `$tag(config: "-")` — skip the field during decoding, `add_defaults`, and redaction
- `$tag(env: "VAR_NAME")` — bind an explicit environment variable (or `.env` entry) to the field
- `$tag(secret)` — replace the value with `"[REDACTED]"` in `redact_debug` / `redact_debug_into` / `redact_debug_in` / `redact_value`, and redact values in type error messages
- `$tag(required)` — require the field to be present and non-empty even if it has a default value
- `$tag(omitempty)` — fall back to the field's default value when missing or `null`

## Supported Types & Coercion

Strings coming from environment variables, `.env`, `add_map`, and `set` coerce automatically into target field types (while JSON, TOML, and YAML stay strictly typed):

- `bool`: `true`/`1`/`yes`/`on` vs `false`/`0`/`no`/`off` (case-insensitive)
- Signed & unsigned integers (`int`, `uint`, `i8`..`i64`, `u8`..`u64`) with range validation
- Floating-point numbers (`f32`, `f64`) with `f32` overflow checking
- Integer enums (numeric values or variant names) and string enums (underlying values or variant names)
- `valk.time.Duration` (human-readable strings like `"30s"`, `"1h30m"`, `"500ms"`, `"2d3h"`, `"1.5s"`, `"-250ms"`, or numeric milliseconds; also exposed as `config.parse_duration`)
- `config.ByteSize` (human-readable SI & IEC sizes like `"10MB"`, `"512MiB"`, `"1.5GB"`, `"64Ki"`, `"4096"`, or non-negative byte integers; also exposed as `config.parse_size`)
- `valk.time.DateTime` (ISO 8601 strings and native TOML/YAML timestamps)
- `valk.url.Url`
- `Array[T]`, `HashSet[T]`, `Deque[T]`: comma-separated strings (e.g. `APP_PORTS=80,443,8080`) or native arrays
- Nested structs/classes, `HashMap[String|int, V]`, `FlatMap[String|int, V]`, nullable `?T`, `json.Value`, and custom `from_config_string` / `from_json_value` hooks

## Safety & Resource Limits

All file reads, `.env` parsing/interpolation, config parsing, merging, decoding, and redaction enforce safe defaults via `DotenvOptions` and `LoaderOptions`:

- `max_file_bytes` / `max_bytes`: `16 MiB` (`DEFAULT_MAX_FILE_BYTES`, streamed with bounded reads)
- `max_entries`: `100_000` (`DEFAULT_MAX_ENTRIES`)
- `max_value_bytes`: `1 MiB` (`DEFAULT_MAX_VALUE_BYTES`, protects against billion-laughs `.env` expansion)
- `max_interpolation_depth`: `16` (`DEFAULT_MAX_INTERPOLATION_DEPTH`, clamped at `64`)
- `max_depth`: `64` (`DEFAULT_MAX_DEPTH`, clamped at `256`)

## Errors

`config.Error` is a tagged union with variants `.io(message, path, source)`, `.syntax(message, source, line)`, `.format(message, source)`, `.missing(message, path, source)`, and `.type(message, path, source)`, with `E.message`, `E.path`, `E.source`, `E.line`, and `E.to_string()` getters:

```rust
let cfg = loader.load[AppConfig]() ! {
    match E {
        .missing(msg, path, _) => println("missing " + path + ": " + msg)
        .type(msg, path, src) => println("invalid " + path + " (" + src + "): " + msg)
        default => println(E.message)
    }
    return
}
```

## API Reference & Development

See [docs/api.md](docs/api.md) and [docs/api-full.md](docs/api-full.md) for the complete API reference.

`make test` runs the test suite, `make lint` checks the sources with `--deny-warnings`, `make example` runs the example, and `make docs` regenerates the API docs.

## License

[MIT](LICENSE).
