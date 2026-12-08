# YAML Module

`github.com/MontFerret/contrib/modules/yaml` registers YAML helpers under the `yaml` namespace for Ferret hosts.

The module exposes these functions:

- `yaml::decode`
- `yaml::decode_all`
- `yaml::encode`

## Install

```sh
go get github.com/MontFerret/contrib/modules/yaml
```

## Register The Module

```go
package main

import (
	"github.com/MontFerret/ferret/v2"

	yamlmodule "github.com/MontFerret/contrib/modules/yaml"
)

func main() {
	yamlMod, err := yamlmodule.New()
	if err != nil {
		panic(err)
	}

	engine, err := ferret.New(
		ferret.WithModules(yamlMod),
	)
	if err != nil {
		panic(err)
	}

	_ = engine
}
```

## Function Reference

| Function | Signature | Returns | Notes |
| --- | --- | --- | --- |
| `yaml::decode` | `yaml::decode(data)` | `Any` | Decodes exactly one YAML document. Rejects streams with multiple documents. |
| `yaml::decode_all` | `yaml::decode_all(data)` | `Any[]` | Decodes all YAML documents from a YAML stream in order. |
| `yaml::encode` | `yaml::encode(value)` | `String` | Encodes a supported Ferret runtime value into YAML text. |

## Type Mapping

Decoded YAML values map to Ferret runtime values as follows:

| YAML | Ferret |
| --- | --- |
| mapping | `Object` |
| sequence | `Array` |
| string | `String` |
| integer | `Int` |
| float | `Float` |
| boolean | `Boolean` |
| null | `None` |

## Examples

### Decode A Single Document

```fql
return yaml::decode("
name: Alice
age: 30
active: true
")
```

### Decode A Multi-Document Stream

```fql
return yaml::decode_all("
---
name: Alice
---
- 1
- 2
")
```

### Encode A Value

```fql
return yaml::encode({
  name: "Alice",
  age: 30,
  tags: ["yaml", "ferret"]
})
```

## Behavior Notes

- `yaml::decode` and `yaml::decode_all` accept both string and binary YAML input.
- Empty input is rejected by both decode functions.
- `yaml::decode` rejects YAML streams that contain more than one document.
- Anchors, aliases, and merge keys are accepted only when they resolve to ordinary data values.
- `yaml::encode` supports only plain data values; unsupported runtime types such as binary, datetime, and iterator-like values return an error.
- Output formatting is implementation-defined in v1.
