# web::article Module

`github.com/MontFerret/contrib/modules/web/article` registers article extraction helpers under the `web::article` namespace for Ferret hosts.

The module exposes these functions:

- `web::article::extract`
- `web::article::text`
- `web::article::markdown`

## Install

```sh
go get github.com/MontFerret/contrib/modules/web/article
```

## Register The Module

```go
package main

import (
	"github.com/MontFerret/ferret/v2"

	articlemodule "github.com/MontFerret/contrib/modules/web/article"
)

func main() {
	articleMod, err := articlemodule.New()
	if err != nil {
		panic(err)
	}

	engine, err := ferret.New(
		ferret.WithModules(articleMod),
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
| `web::article::extract` | `web::article::extract(input)` | `Object` | Extracts a normalized article object from raw HTML, `HTMLPage`, `HTMLDocument`, or `HTMLElement`. |
| `web::article::text` | `web::article::text(input)` | `String \| None` | Returns the cleaned main article text when meaningful content is found. |
| `web::article::markdown` | `web::article::markdown(input)` | `String \| None` | Returns the cleaned article body rendered as Markdown when available. |

## Return Shape

`web::article::extract` always returns an object with these fields:

```json
{
  "title": "Example title",
  "byline": "Jane Doe",
  "excerpt": "Short description or summary",
  "siteName": "Example Site",
  "publishedAt": "2026-03-30T10:00:00Z",
  "updatedAt": "2026-03-30T12:00:00Z",
  "lang": "en",
  "dir": "ltr",
  "canonicalUrl": "https://example.com/post",
  "leadImage": "https://example.com/image.jpg",
  "text": "Clean main article text",
  "html": "<p>Sanitized article body</p>",
  "markdown": "Body rendered as Markdown",
  "wordCount": 1234,
  "readingTimeMinutes": 7,
  "tags": ["ai", "news"],
  "categories": ["Technology"]
}
```

Missing values are returned as `null`.

## Examples

### Extract A Normalized Article

```fql
let response = http::get($url)
return web::article::extract(response.body)
```

### Extract From A JS-Rendered Page

```fql
let page = html::document($url, true)
return web::article::extract(page)
```

### Get Clean Article Text

```fql
return web::article::text($html)
```

### Render Markdown For Indexing Or Export

```fql
return {
  url: $url,
  markdown: web::article::markdown(http::get($url).body)
}
```

## Behavior Notes

- Extraction is heuristic and best-effort; malformed HTML is parsed when practical.
- `input` may be raw HTML, `HTMLPage`, `HTMLDocument`, or `HTMLElement`.
- `EXTRACT` may still return metadata when no meaningful article body is found.
- `TEXT` and `MARKDOWN` return `null` when the page is parseable but not article-like enough.
- For `HTMLPage` and `HTMLDocument` inputs, the page URL is used as the fallback base URL when the DOM does not contain `<base href>`.
- URL metadata is resolved to absolute URLs whenever a base URL is available (from `<base href>` or the page URL for `HTMLPage`/`HTMLDocument`); for raw HTML or `HTMLElement` inputs without a base URL, relative URL values are preserved.
- Timestamps are normalized to RFC3339 UTC when parseable; otherwise the original trimmed value is preserved.
- `html` is sanitized with an allowlist policy before it is returned, so dangerous attributes and URL schemes are stripped from the article body fragment.
- `markdown` is rendered from that sanitized body HTML.
- `text`, `html`, and `markdown` contain the cleaned body only and do not prepend the title.
