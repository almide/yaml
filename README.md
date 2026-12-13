# almide/yaml

YAML parser and serializer for [Almide](https://github.com/almide/almide). Pure Almide implementation with Codec integration.

## Install

```bash
almide add almide/yaml
```

## Usage

```almide
import yaml

// Parse YAML text
let config = yaml.parse("""
  server:
    host: localhost
    port: 8080
  debug: true
  """)!

// Stringify Value to YAML
let text = yaml.stringify(config)
```

### With Codec

```almide
import yaml

type ServerConfig: Codec = { host: String, port: Int, debug: Bool }

// Encode a typed record to YAML string
let text = yaml.encode(ServerConfig { host: "0.0.0.0", port: 3000, debug: true })

// Decode YAML string to a typed record
let config = ServerConfig.decode(yaml.parse(text)!)!
```

## API

| Function | Signature | Description |
|---|---|---|
| `yaml.parse` | `(String) -> Result[Value, String]` | Parse YAML text into a Value |
| `yaml.stringify` | `(Value) -> String` | Serialize a Value to YAML text |
| `yaml.encode` | `(T: Codec) -> String` | Encode a Codec type to YAML |
| `yaml.decode[T]` | `(String) -> Result[T, String]` | Decode YAML to a Codec type |

## What it reads

- Mappings and lists by indentation, to any depth up to 512 columns
- Plain, `'single'` and `"double"` quoted values, with the YAML escapes
- Blocks: `|` and `>`, with `+`, `-` and a stated indentation
- `[a, b]` and `{x: 1}` on one line, nested
- Numbers, `true` / `false` (also `yes` / `no` / `on` / `off`), `null` and `~`
- Comments, and one `---` at the start

Dates are read as text. A number with a leading zero that is not octal (`0282574`) is read as text.

## What it refuses

Everything else is an error that names the line. Nothing is guessed:

- anchors and aliases (`&x`, `*x`), tags (`!Ref`), merge keys (`<<`), complex keys (`?`), `%` directives
- a second document in the same text
- a plain or quoted value, `[` or `{` that goes on to the next line
- a key written twice, a tab as indentation, an unclosed quote or bracket

## License

MIT
