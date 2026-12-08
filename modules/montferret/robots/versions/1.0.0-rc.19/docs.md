# web::robots Module

`github.com/MontFerret/contrib/modules/web/robots` registers robots.txt parsing and policy helpers under the `web::robots` namespace for Ferret hosts.

The module exposes these functions:

- `web::robots::parse`
- `web::robots::allows`
- `web::robots::match`
- `web::robots::sitemaps`

## Install

```sh
go get github.com/MontFerret/contrib/modules/web/robots
```

## Register The Module

```go
package main

import (
	"github.com/MontFerret/ferret/v2"

	robotsmodule "github.com/MontFerret/contrib/modules/web/robots"
)

func main() {
	robotsMod, err := robotsmodule.New()
	if err != nil {
		panic(err)
	}

	engine, err := ferret.New(
		ferret.WithModules(robotsMod),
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
| `web::robots::parse` | `web::robots::parse(text)` | `Object` | Parses raw robots.txt text into a plain Ferret object. |
| `web::robots::allows` | `web::robots::allows(robots, path, userAgent?)` | `Boolean` | Returns whether the path is allowed for the effective user-agent group. |
| `web::robots::match` | `web::robots::match(robots, path, userAgent?)` | `Object` | Returns rule-match details for debugging and inspection. |
| `web::robots::sitemaps` | `web::robots::sitemaps(robots)` | `String[]` | Returns top-level sitemap declarations from the robots document. |

## Return Shapes

`web::robots::parse` returns an object in this shape:

```json
{
  "groups": [
    {
      "userAgents": ["*"],
      "allow": ["/public"],
      "disallow": ["/admin"],
      "crawlDelay": 5
    }
  ],
  "sitemaps": [
    "https://example.com/sitemap.xml"
  ],
  "host": null
}
```

`web::robots::match` returns an object in this shape:

```json
{
  "allowed": true,
  "directive": "allow",
  "pattern": "/products/",
  "userAgent": "FerretBot"
}
```

`userAgent` reports the normalized debug token used for evaluation. Exact matches, no-match default allows, and implicit `/robots.txt` allows return the normalized requested token. When evaluation falls back to wildcard groups, it is returned as `"*"`. The field does not preserve the original `User-agent:` casing from the robots file. When access is allowed by default with no matching rule, `directive` and `pattern` are returned as `null`.

## Examples

### Parse A robots.txt Document

```fql
let robots = web::robots::parse($text)
return robots.sitemaps
```

### Check Path Access

```fql
let robots = web::robots::parse($text)
return web::robots::allows(robots, "/admin/users", "FerretBot")
```

### Inspect The Matching Rule

```fql
let robots = web::robots::parse($text)
return web::robots::match(robots, "/catalog/item/1", "FerretBot")
```

### Return Declared Sitemap URLs

```fql
let robots = web::robots::parse($text)
for sitemap in web::robots::sitemaps(robots)
  return sitemap
```

## Behavior Notes

- User-agent matching is case-insensitive and exact against the supplied crawler product token.
- If no exact user-agent group matches, `*` groups are used when present.
- Matching supports `*` wildcards and trailing `$` end anchors.
- The most specific rule wins; when equal `Allow` and `Disallow` rules both match, `Allow` wins.
- If no rule matches, the path is allowed.
- `/robots.txt` is always allowed.
- `PARSE` preserves group order and per-directive rule order.
- `host` is exposed for transparency only and does not affect matching.
