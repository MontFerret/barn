# db::postgres Module

`github.com/MontFerret/contrib/modules/db/postgres` registers Postgres lifecycle helpers under the `db::postgres` namespace for Ferret hosts.

The namespace exposes only lifecycle functions:

- `db::postgres::open`
- `db::postgres::close`
- `db::postgres::begin`
- `db::postgres::commit`
- `db::postgres::rollback`

Database and transaction handles are opaque host values that support:

- `Queryable`
- runtime cleanup through `Close`

## Install

```sh
go get github.com/MontFerret/contrib/modules/db/postgres
```

## Register The Module

```go
package main

import (
	"github.com/MontFerret/ferret/v2"

	postgresmodule "github.com/MontFerret/contrib/modules/db/postgres"
)

func main() {
	engine, err := ferret.New(
		ferret.WithModules(postgresmodule.New()),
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
| `db::postgres::open` | `open(options)` | Postgres DB handle | Opens a database from a connection URI or structured connection fields. |
| `db::postgres::close` | `close(db)` | `Boolean` | Closes a DB handle. Repeated close is idempotent. |
| `db::postgres::begin` | `begin(db)` | Postgres transaction handle | Starts an explicit transaction. |
| `db::postgres::commit` | `commit(tx)` | `Boolean` | Commits a transaction and finishes the handle. |
| `db::postgres::rollback` | `rollback(tx)` | `Boolean` | Rolls back a transaction and finishes the handle. |

## Opening Databases

Exactly one connection source must be provided.

Use `uri` for a Postgres URL or pgx-compatible connection string:

```fql
let db = db::postgres::open({
  uri: "postgres://ferret:secret@localhost:5432/ferret?sslmode=disable"
})
```

Or use structured fields:

```fql
let db = db::postgres::open({
  host: "localhost",
  port: 5432,
  database: "ferret",
  user: "ferret",
  password: "secret",
  sslMode: "disable"
})
```

For structured options, `host`, `database`, and `user` are required. `port` defaults to `5432`. `password` and `sslMode` are optional.

## Querying

Use `QUERY` when SQL returns rows.

```fql
let rows = query `
  SELECT id, name
  FROM users
` in db using sql
```

Parameterized queries use Postgres `$1`, `$2`, and later placeholders:

```fql
let rows = query `
  SELECT id, name
  FROM users
  WHERE id = $1
` in db using sql with {
  params: [1]
}
```

`QUERY ONE`, `QUERY EXISTS`, and `QUERY COUNT` are supported. `QUERY COUNT` counts rows produced by the caller's SQL; it does not rewrite the query.

## Executing Commands

Use `QUERY ONE ... USING sql_exec` when SQL should execute as a command and return execution metadata. The `sql_exec` dialect always uses Postgres' exec path and does not scan rows, even if the SQL includes `RETURNING`.

```fql
let result = query one `
  UPDATE users
  SET name = $1
  WHERE id = $2
` in db using sql_exec with {
  params: ["Ada", 1]
}

return result
```

Result shape:

```json
{
  "rowsAffected": 1,
  "lastInsertId": null
}
```

Postgres does not expose a portable `LastInsertId` through `database/sql`, so `lastInsertId` is always `NONE`. Use `RETURNING` with `USING sql` when generated values are needed:

```fql
let rows = query `
  INSERT INTO users(name)
  VALUES ($1)
  RETURNING id
` in db using sql with {
  params: ["Ada"]
}
```

The base `QUERY` form returns the same metadata object in a single-item array. `QUERY COUNT ... USING sql_exec` returns `1` after a successful execution, and `QUERY EXISTS ... USING sql_exec` returns `true`.

## Example

```fql
use db::postgres as postgres

let db = postgres::open({
  uri: "postgres://ferret:secret@localhost:5432/ferret?sslmode=disable"
})

let create = query one `
  CREATE TABLE IF NOT EXISTS users (
    id BIGSERIAL PRIMARY KEY,
    name TEXT NOT NULL
  )
` in db using sql_exec

let inserted = query one `
  INSERT INTO users(name)
  VALUES ($1)
  RETURNING id, name
` in db using sql with {
  params: ["Ada"]
}

return inserted
```

## Transactions

```fql
let db = db::postgres::open({ uri: "postgres://ferret:secret@localhost:5432/ferret?sslmode=disable" })
let tx = db::postgres::begin(db)

let insert = query one `
  INSERT INTO users(name)
  VALUES ($1)
` in tx using sql_exec with {
  params: ["Ada"]
}

db::postgres::commit(tx)
```

Active transactions roll back during cleanup if they are not committed or rolled back explicitly. Using a finished transaction returns a runtime error.

## Integration Testing

Module unit tests do not require a running Postgres server. Live integration tests run only when `POSTGRES_DSN` is set:

```sh
POSTGRES_DSN='postgres://ferret:secret@localhost:5432/ferret?sslmode=disable' \
  go test ./...
```

GitHub Actions runs the same live test path with a Postgres service container in `.github/workflows/integration.yml`.

## Behavior Notes

- SQL is never rewritten and `LIMIT` is never appended automatically.
- SQL `NULL` maps to Ferret `NONE`.
- Postgres integer, float, string, boolean, binary, and timestamp driver values map to Ferret `Int`, `Float`, `String`, `Boolean`, `Binary`, and `DateTime`.
- Ferret `DateTime` values can be used as query parameters.
- Handles are opaque host resources and serialize as debug strings such as `<db.postgres.connection>`.
- Errors include `db::postgres`, the operation, and the underlying Postgres or validation cause.
