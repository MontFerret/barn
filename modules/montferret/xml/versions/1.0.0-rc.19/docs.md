# XML Module

`github.com/MontFerret/contrib/modules/xml` registers XML helpers under the `xml` namespace for Ferret hosts.

The module exposes these functions:

- `xml::root`
- `xml::text`
- `xml::attr`
- `xml::children`
- `xml::decode`
- `xml::decode_stream`
- `xml::encode`

## Install

```sh
go get github.com/MontFerret/contrib/modules/xml
```

## Register The Module

```go
package main

import (
	"github.com/MontFerret/ferret/v2"

	xmlmodule "github.com/MontFerret/contrib/modules/xml"
)

func main() {
	xmlMod, err := xmlmodule.New()
	if err != nil {
		panic(err)
	}

	engine, err := ferret.New(
		ferret.WithModules(xmlMod),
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
| `xml::root` | `xml::root(value)` | `Object \| None` | Returns the root element for a document, the element itself, or `None` for text nodes. |
| `xml::text` | `xml::text(value)` | `String` | Concatenates descendant text in document order. |
| `xml::attr` | `xml::attr(value, name)` | `String \| None` | Returns an attribute value from a document root or element. |
| `xml::children` | `xml::children(value)` | `Array` | Returns element children, delegates through document roots, or `[]` for text nodes. |
| `xml::decode` | `xml::decode(data)` | `Object` | Decodes XML text into a normalized document object. |
| `xml::decode_stream` | `xml::decode_stream(data)` | `Iterator<Object>` | Streams normalized XML events. |
| `xml::encode` | `xml::encode(value)` | `String` | Encodes a normalized document or element object into XML text. |

## Decoded Shapes

Decoded documents use a stable, normalized object model:

```json
{
  "type": "document",
  "root": {
    "type": "element",
    "name": "book",
    "attrs": { "id": "123" },
    "children": [
      { "type": "text", "value": "hello" }
    ]
  }
}
```

`xml::decode_stream` yields event objects in this shape:

```json
{ "type": "startElement", "name": "book", "attrs": { "id": "123" } }
{ "type": "text", "value": "hello" }
{ "type": "endElement", "name": "book" }
```

## Examples

### Decode A Document

```fql
return xml::decode("<book id=\"123\"><title>Hello</title></book>")
```

### Stream XML Events

```fql
for event in xml::decode_stream("<book><title>Hello</title></book>")
return event
```

### Access The Root Element

```fql
let doc = xml::decode("<book id=\"123\"><title>Hello</title></book>")
return xml::root(doc)
```

### Read Descendant Text

```fql
let doc = xml::decode("<book><title>Hello</title><subtitle>World</subtitle></book>")
return xml::text(doc)
```

### Read Attributes And Children

```fql
let doc = xml::decode("<book id=\"123\"><title>Hello</title></book>")
let root = xml::root(doc)

return {
  id: xml::attr(root, "id"),
  children: xml::children(root)
}
```

### Encode A Normalized Element

```fql
return xml::encode({
  type: "element",
  name: "book",
  attrs: { id: "123" },
  children: [
    { type: "text", value: "Hello" }
  ]
})
```

## Behavior Notes

- `xml::root`, `xml::text`, `xml::attr`, and `xml::children` operate on normalized XML document, element, and text nodes.
- `xml::root(document)` returns the document root, `xml::root(element)` returns the element, and `xml::root(text)` returns `None`.
- `xml::text` concatenates nested text nodes in document order and returns an empty string when no descendant text exists.
- `xml::attr` returns `None` for missing attributes and for text nodes.
- `xml::children(text)` returns a fresh empty array.
- `xml::decode` and `xml::decode_stream` accept both string and binary XML input.
- Qualified names such as `ns:book` and `xmlns:ns` are preserved exactly.
- CDATA is normalized into `text` nodes or events.
- Comments, directives, and processing instructions are skipped in v1.
- Text inside elements is preserved exactly, including whitespace-only text nodes.
- Whitespace-only text outside the single root element is ignored.
- `xml::encode` sorts attribute names for deterministic output because Ferret objects are unordered.
