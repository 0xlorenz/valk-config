# valk-config

Layered, typed configuration and `.env` loading for Valk — merge JSON, TOML, YAML, `.env`, env vars, and CLI flags into `$tag`-annotated structs with secret redaction and hot-reload.

**[Example](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-config
```

## Quick start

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

Or load a single file (`.json`, `.toml`, `.yaml`, `.yml`, `.env`) or environment prefix in one line:

```rust
let cfg = config.load_file[AppConfig]("config.toml") ! panic(E.message)
let env_cfg = config.load_env[AppConfig]("APP_") ! panic(E.message)
```

## Highlights

- **Layered deep merging** — Combine defaults, JSON, TOML, YAML, `.env`, profile overlays, directories/globs, env vars, and CLI flags in precedence order with full provenance (`source_of`, `history_of`, `diff`).
- **Complete `.env` toolkit** — Parse, load, and format `.env` files with BOM/CRLF handling, multiline quotes, `export` prefixes, POSIX `${VAR:-default}` interpolation, and zero-copy `DotenvScanner`.
- **Strict validation & hooks** — Reject typos with `load_strict[T]()` / `unknown_keys[T]()`, collect every error at once via `validate[T](true)`, and run custom `validate()` or `from_config_string` hooks.
- **Built-in secret redaction** — Mark fields `$tag(secret)` to emit `"[REDACTED]"` in `redact_debug`, `redact_toml`, `redact_yaml`, `to_redacted_*`, and type error messages.
- **Rich type coercion** — Coerce env/`.env`/CLI strings into `bool`, ints, floats, enums, `time.Duration` (`"1h30m"`), `ByteSize` (`"512MiB"`), `DateTime`, `Url`, collections, and nested structs.
- **Hot-reload & DoS limits** — Watch files via `Reloader[T]` with `on_change`/`on_error` callbacks and atomic-rename debouncing; bounded file reads (`16 MiB`), entry counts, and interpolation depth by default.

<details>
<summary><strong>Ergonomic vs. high-performance APIs</strong></summary>

Both API layers enforce identical bounds checks and DoS limits:

| Use case | Ergonomic API | Zero-Copy / Streaming API |
| :--- | :--- | :--- |
| Parse `.env` | `parse_dotenv(text)`, `parse_dotenv_with(...)` | `DotenvScanner.new(bytes, opts)` (`local &[u8]` slices + `reset`), `parse_dotenv_bytes(bytes, opts)` |
| Format `.env` | `format_dotenv(map)`, `write_dotenv_file(path, map)` | `format_dotenv_into(map, writer)`, `format_dotenv_in(map, slice)` |
| Expand `${VAR}` | `expand_string(text, vars)`, `loader.expand_env(vars)` | `expand_string_into(text, writer, vars)` |
| Add layers | `add_json`, `add_toml`, `add_yaml`, `add_dotenv`, `add_file`, `add_profile_file`, `add_dir`, `add_glob`, `add_args` | `add_json_bytes`, `add_toml_bytes`, `add_yaml_bytes`, `add_dotenv_bytes` (`local &[u8]`) |
| Export & redact | `redact_debug`, `redact_toml`, `redact_yaml`, `loader.to_*` | `redact_debug_into`/`_in`, `redact_toml_into`, `redact_yaml_into`, `loader.to_*_into(writer)` |
| Reuse loaders | `Loader.new()`, `sub(prefix)`, `merge(other)` | `loader.clear()` / `reset()`, `loader.clone()` |

</details>

<details>
<summary><strong>Field tags, coercion, hot-reload & errors reference</strong></summary>

**Field tags (`$tag(...)` or backticks):** `config: "name"` (falls back to `json`/`toml`/`yaml`), `config: "-"` (skip), `env: "VAR_NAME"`, `secret`, `required`, `omitempty`.

**Coercion (for env, `.env`, CLI, `set`):**
- `bool` (`true`/`1`/`yes`/`on` vs `false`/`0`/`no`/`off`), range-checked ints & floats, integer/string enums.
- `valk.time.Duration` (`"30s"`, `"1h30m"`, `"500ms"`, `"2d3h"`, `"1.5s"`, or ms; `config.parse_duration`).
- `config.ByteSize` (`"10MB"`, `"512MiB"`, `"1.5GB"`, `"64Ki"`, `"4096"`; `config.parse_size`).
- `valk.time.DateTime` (ISO 8601), `valk.url.Url`, comma-separated `Array`/`HashSet`/`Deque`, `HashMap`/`FlatMap`, `?T`, `json.Value`.

**`.env` interpolation:** Supports `${VAR}`, `${VAR:-default}`, `${VAR-default}`, `${VAR:+alt}`, `${VAR+alt}`, `${VAR:?err}`, `${VAR?err}`, config references (`${db.host}`), and `\$`/`$$` escapes. Use `loader.use_process_env(false)` for hermetic tests.

**Hot-reload (`Reloader[T]`):**
```rust
let reloader = config.Reloader[AppConfig].from_files(Array[String]{ "config.toml" }, "APP_") ! panic(E.message)
defer { reloader.close() }
reloader.on_change(fn(old_cfg: AppConfig, new_cfg: AppConfig) { println("v" + reloader.version) })
reloader.on_error(fn(err: config.Error) { println(err.message) })
let changed = reloader.check() ! panic(E.message) // or: co reloader.watch(50)
```

**Limits (`DotenvOptions` / `LoaderOptions`):** `max_file_bytes` (`16 MiB`), `max_entries` (`100_000`), `max_value_bytes` (`1 MiB`), `max_interpolation_depth` (`16`), `max_depth` (`64`).

**Errors (`config.Error` with `message`, `path`, `source`, `line`):** `.io`, `.syntax`, `.format`, `.missing`, `.type`.

</details>

## Development

```sh
make test     # Run the test suite
make lint     # Lint with --deny-warnings
make example  # Run the included example
make docs     # Regenerate docs/api.md and docs/api-full.md
```

## License

[MIT](LICENSE).
