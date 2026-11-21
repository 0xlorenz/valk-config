
# Documentation

Namespaces: [main](#main)

---

# main

## Functions for 'main'

```js
// Reads a `.env` file, parses it, and sets variables in the process environment.
+ fn load_dotenv(path: String (".env"), override_existing: bool (false)) Map[String] !Error
// Loads a `.env` file into the process environment if it exists.
+ fn load_dotenv_if_exists(path: String (".env"), override_existing: bool (false)) Map[String] !Error
// Loads configuration directly from process environment variables into `T`.
+ fn load_env[T](prefix: String (""), separator: String ("__")) T !Error
// Loads a single configuration file (`.json`, `.toml`, `.yaml`, `.yml`, or `.env`) into `T`.
+ fn load_file[T](path: String) T !Error
// Parses `.env` formatted text into a map of key-value strings.
+ fn parse_dotenv(text: String) Map[String] !Error
// Formats `data` as JSON with all `$tag(secret)` fields replaced by `"[REDACTED]"`.
+ fn redact_debug(data: $T, pretty: bool (false)) String
// Converts `data` into a `json.Value` with all `$tag(secret)` fields replaced by `"[REDACTED]"`.
+ fn redact_value(data: $T) Value
```

## Classes for 'main'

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
// Layered configuration builder that merges JSON, TOML, YAML, `.env`, environment variables, and explicit overrides in priority order (later sources override earlier ones).
+ class Loader {
    // Parses `.env` text and merges its entries as the next configuration layer.
    + fn add_dotenv(text: String, prefix: String (""), separator: String ("__"), source: String (".env")) Loader !Error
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
    // Reads and merges a JSON configuration file.
    + fn add_json_file(path: String, required: bool (true)) Loader !Error
    // Merges a map of string overrides (for example from CLI flags) as the next layer.
    + fn add_map(values: Map[String], separator: String (".")) Loader
    // Parses TOML text and deep-merges it as the next configuration layer.
    + fn add_toml(text: String, source: String ("toml")) Loader !Error
    // Reads and merges a TOML configuration file.
    + fn add_toml_file(path: String, required: bool (true)) Loader !Error
    // Parses YAML text and deep-merges it as the next configuration layer.
    + fn add_yaml(text: String, source: String ("yaml")) Loader !Error
    // Reads and merges a YAML configuration file.
    + fn add_yaml_file(path: String, required: bool (true)) Loader !Error
    // Decodes the merged configuration into a class or struct `T`.
    + fn load[T]() T !Error
    // Creates an empty configuration loader.
    + static fn new() Loader
    // Sets a single string override at dotted path `key` (such as `"db.port"`).
    + fn set(key: String, value: String) Loader
    // Sets a typed `json.Value` override at dotted path `key`.
    + fn set_value(key: String, value: Value) Loader
    // Returns the source label that last wrote `path`, or `null` when absent.
    + fn source_of(path: String) ?String
    // Returns the merged configuration tree as a `json.Value`.
    + fn value() Value
}
```
