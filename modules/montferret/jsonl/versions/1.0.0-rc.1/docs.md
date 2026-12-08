# JSON Lines

`montferret/jsonl` adds `jsonl::decode(input, options?)` and
`jsonl::encode(records, options?)`. Both are eager, bounded operations with
cancellation support. There is no implicit file access, streaming API, or compression.

## Register in Go

```go
import (
    "github.com/MontFerret/contrib/modules/jsonl"
    "github.com/MontFerret/ferret/v2"
)

engine, err := ferret.New(ferret.WithModules(jsonl.New()))
// Check err; close engine when finished.
```

## Transform records in FQL

```fql
let rows = jsonl::decode(@data)
let active = (for row in rows filter row.active return row)
return jsonl::encode(active)
```

For `@data` containing:

```jsonl
{"name":"Alice","active":true}
{"name":"Bob","active":false}
{"name":"雪","active":true}
```

The result contains Alice and 雪 as two compact JSON records, each followed by
LF. Object property order follows Core JSON and should not be relied on.

## Decode

Accepts a String or Binary containing UTF-8 JSON Lines and returns an Array.
Each physical line must contain exactly one JSON value: objects, arrays,
strings, numbers, booleans, and `null` are all supported. LF and CRLF are accepted,
as is a last record without a newline. Empty input returns `[]`.

Blank lines (empty or containing only JSON whitespace: space, tab, CR) are errors
by default. Set `{skipEmpty: true}` to skip them. A single final line ending
terminates the preceding record; an additional line ending is a blank line.
Skipped lines still count toward error line numbers and the input byte limit.
Invalid UTF-8 and a UTF-8 BOM are rejected. Bare CR does not separate records.

Malformed records fail the entire operation with a 1-based physical line number;
bad records are never silently dropped. No partial result is returned.

Core JSON owns value conversion. JSON `null` becomes Ferret `none`. Integers
within Core's integer range stay integers; larger numbers follow Core's floating
point fallback, including its precision limits. Unrepresentable numbers fail.
This module does not introduce a second number or object mapping.

## Encode

Accepts an Array or Ferret List (including a `for` expression result) of values
and returns a String. Each value is encoded by
Core JSON and compacted to one line. Newlines inside strings are escaped.
`none` is encoded as `null`. Empty input returns `""`.

Records use LF separators. By default, nonempty output ends in LF; set
`{finalNewline: false}` to omit only the last LF. Core-specific values retain
Core's encoding conventions (for example, Binary becomes a base64 JSON string).
Output that is not valid UTF-8 JSON is rejected, including non-finite numbers.

## Options and limits

Unknown option fields and invalid option types are rejected.

| Option | Decode | Encode | Default / maximum |
| --- | --- | --- | --- |
| `maxBytes` | Total input bytes, including line endings | Total output bytes, including line endings | 16,777,216 (16 MiB) |
| `maxLineBytes` | Bytes before LF, excluding the CR of CRLF | Core JSON bytes per record, before compaction | 1,048,576 (1 MiB) |
| `maxRecords` | Number of retained records | Number of list elements | 100,000 |
| `skipEmpty` | Skip blank lines when true | Not accepted | false |
| `finalNewline` | Not accepted | Add LF after last record | true |

Limits must be positive integers no greater than the defaults. Callers may lower
them, but cannot disable or raise the hard ceilings. They bound serialized data
and record count, not the exact memory footprint of runtime objects. Decode is
eager and Core's object representation can use more memory than the input.
For custom marshalers, the remaining output budget is also enforced before
compaction; whitespace-heavy custom output can therefore hit a limit even when
its compact representation would fit.

Cancellation is checked between records and passed into Core JSON for work
within records. UTF-8 checks and compaction operate on bounded records. Host
provided custom values retain Core's behavior: a custom marshaler can allocate
or block internally before returning, which this module cannot preempt.

Go callers can inspect `core.Error` for the operation and line (zero means an
operation-wide error), and use `errors.Is` for `core.ErrLimit`,
`context.Canceled`, or `context.DeadlineExceeded` through wrapping.

## Development

From the repository root, with the tools from [the development guide](../../docs/development.md):

```sh
make test-unit jsonl
make fmt jsonl
make lint jsonl
make build jsonl
make test-integration jsonl
make validate-manifests
go test ./modules/jsonl/core -run '^$' -bench . -benchmem
```

The Lab suite includes decoding, encoding, errors, and a filter/encode workflow.
It requires a running suite launched by `make test-integration`; a skipped suite
is not validation.
