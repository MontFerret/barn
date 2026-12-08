# document::xlsx Module

`github.com/MontFerret/contrib/modules/document/xlsx` registers Microsoft Excel-compatible `.xlsx` workbook helpers under the `document::xlsx` namespace.

The module focuses on workbook lifecycle, worksheets, scalar cell values, rectangular ranges, row appends, persistence, and worksheet querying. It does not expose the underlying Go Excel library through Ferret.

Out of scope for the initial version: `.xls`, macros or macro execution, formula evaluation, charts, pivot tables, images, conditional formatting, comprehensive styling, password-protected workbooks, CSV, and a generic spreadsheet abstraction.

## Install

```sh
go get github.com/MontFerret/contrib/modules/document/xlsx
```

## Register The Module

```go
package main

import (
	"github.com/MontFerret/ferret/v2"

	xlsxmodule "github.com/MontFerret/contrib/modules/document/xlsx"
)

func main() {
	engine, err := ferret.New(
		ferret.WithFSRoot("./workbooks"),
		ferret.WithModules(xlsxmodule.New()),
	)
	if err != nil {
		panic(err)
	}

	_ = engine
}
```

The module is importable by embedded applications and by external Ferret plugin packaging. This repository does not add it to a default CLI binary or define a plugin manifest.

`open`, `save`, and `save_as` use Ferret's filesystem from the execution context. Configure `ferret.WithFSRoot` in the host application to allow disk access, and use workbook paths relative to that root. `ferret.WithFSReadOnly` blocks writes through this module.

## Function Reference

| Function | Signature | Returns | Notes |
| --- | --- | --- | --- |
| `document::xlsx::create` | `create()` | Workbook handle | Creates an in-memory workbook. |
| `document::xlsx::open` | `open(path)` | Workbook handle | Opens an existing `.xlsx` through Ferret's filesystem; never creates on failure. |
| `document::xlsx::sheets` | `sheets(workbook)` | `Array<String>` | Worksheet names in workbook order. |
| `document::xlsx::sheet` | `sheet(workbook, name)` | Worksheet handle | Fails when the sheet does not exist. |
| `document::xlsx::add_sheet` | `add_sheet(workbook, name)` | Worksheet handle | Creates a worksheet. |
| `document::xlsx::delete_sheet` | `delete_sheet(workbook, name)` | `Boolean` | Deletes a worksheet and invalidates existing handles to it. |
| `document::xlsx::get` | `get(sheet, cell)` | Scalar or `none` | Reads one A1 cell. |
| `document::xlsx::set` | `set(sheet, cell, value)` | `Boolean` | Writes one scalar value. |
| `document::xlsx::range` | `range(sheet, range)` | Row arrays | Reads a rectangular A1 range. |
| `document::xlsx::write_range` | `write_range(sheet, rangeOrCell, rows)` | `Boolean` | Writes a rectangular array of row arrays. |
| `document::xlsx::append` | `append(sheet, rows)` | `Boolean` | Appends after the last populated row. |
| `document::xlsx::save` | `save(workbook)` | `Boolean` | Saves to the current path. Created workbooks need `save_as` first. |
| `document::xlsx::save_as` | `save_as(workbook, path)` | `Boolean` | Saves through Ferret's filesystem and makes `path` the current path. Parent directories must already exist. |
| `document::xlsx::close` | `close(workbook)` | `Boolean` | Releases resources. Repeated close is idempotent. |

## Reading And Writing

```fql
let workbook = document::xlsx::create()
let sheet = document::xlsx::sheet(workbook, "Sheet1")

document::xlsx::set(sheet, "A1", "Name")
document::xlsx::set(sheet, "B1", "Score")
document::xlsx::write_range(sheet, "A2", [
  ["Alice", 92],
  ["Bob", 81]
])

return document::xlsx::range(sheet, "A1:B3")
```

`write_range` accepts either a start cell (`"A1"`) or a full range (`"A1:B3"`). A full range must match the supplied matrix dimensions. Rows must be rectangular; errors include the invalid one-based row index.

`append` finds the last row with at least one non-empty value according to the workbook's current worksheet values. It ignores intentionally empty trailing rows and style-only rows.

## Querying Worksheets

Worksheet handles are queryable. The query payload is a string A1 range:

```fql
let rows = query "A1:D20" in sheet
let sameRows = sheet[~ "A1:D20"]
```

Without `with.headers`, queries return row arrays. With `headers: true`, the first row becomes object keys and is not returned as data:

```fql
return query "A1:D100" in sheet with {
  headers: true,
  trimEmptyRows: true
}
```

Header conversion is deterministic:

- header values are converted with their Ferret string representation;
- empty header cells become `column_1`, `column_2`, and so on by position;
- duplicate names are disambiguated as `name_2`, `name_3`, and so on.

`trimEmptyRows: true` removes only fully empty rows at the end of the selected range. It does not remove empty rows in the middle.

## Complete Example

```fql
let workbook = document::xlsx::open("./sales.xlsx")
let source = document::xlsx::sheet(workbook, "Sales")
let output = document::xlsx::add_sheet(workbook, "Active Sales")

let activeRows = (
  for row in (
    query "A1:D100" in source with {
      headers: true,
      trimEmptyRows: true
    }
  )
    filter row.Active == true
    return [
      row.Name,
      row.Department,
      row.Score
    ]
)

document::xlsx::write_range(output, "A1", union(
  [["Name", "Department", "Score"]],
  activeRows
))
document::xlsx::save_as(workbook, "./output/active-sales.xlsx")
document::xlsx::close(workbook)
```

## Type Conversion

Reads return deterministic scalar Ferret values:

- empty cell -> `none`;
- string -> `String`;
- boolean -> `Boolean`;
- integer-like number within range -> `Int`;
- other number -> `Float`;
- explicit Excel date cells or cells with built-in date/time styles -> `DateTime` when the serial value can be decoded.

Writes accept `none`, strings, booleans, integers, floats, and `DateTime`. Arrays, objects, binary values, functions, and host values are rejected rather than serialized implicitly.

Formula cells return the cached/displayed value available in the file. The module does not implement an Excel calculation engine, so formulas created or changed by other tools may need to be recalculated by Excel-compatible software before cached values are current.

## Lifecycle And Concurrency

Workbooks own their worksheet values. Closing a workbook invalidates all worksheets derived from it. Deleting a worksheet invalidates existing handles for that worksheet, and re-creating a worksheet with the same name does not revive old handles.

Workbook operations are guarded by an internal mutex. Calls through a single workbook handle are serialized because the underlying workbook object is mutable.
