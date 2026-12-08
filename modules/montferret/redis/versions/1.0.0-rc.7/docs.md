# db::redis

The Redis module provides reusable Redis connection handles under `db::redis`. Redis commands use Ferret's generic `QUERY` syntax: the query string contains the complete Redis command template and `WITH` supplies named values.

Templates compile directly into ordered arguments for go-redis. Bound values are never interpolated into one string and split again, so a value such as `"Tim Voronov"` remains one Redis argument.

## Opening and Closing Connections

Open a connection with a standard `redis://` or TLS-enabled `rediss://` URL:

```fql
let redis = db::redis::open({
    url: "redis://localhost:6379/0"
})

return db::redis::close(redis)
```

URLs can include username/password authentication, a database number, and go-redis query options. RESP3 is the default; use `?protocol=2` or `?protocol=3` to select a protocol explicitly.

`unix://` is intentionally unsupported because user-controlled filesystem paths must go through Ferret's filesystem policy. Connections are opaque resources: explicit `CLOSE` is idempotent, and Ferret closes live resources when execution ownership ends.

## Query Templates and Bindings

Use `$name` for a case-sensitive named binding:

```fql
let profile = query one "HGETALL user:$id"
    in redis
    using redis
    with {
        id: 42
    }
```

A standalone placeholder preserves its Ferret scalar as a structured Redis argument. Embedded placeholders compose one argument:

```fql
let value = query one "GET tenant:$tenant:user:$id"
    in redis
    using redis
    with {
        tenant: "acme",
        id: 42
    }
```

This sends `GET` and `tenant:acme:user:42` as two arguments. String, Int, Float, Boolean, and Binary bindings are supported. `NONE`, objects, and arrays without spread syntax are rejected.

`WITH` may be omitted when the template has no placeholders:

```fql
let pong = query one "PING" in redis using redis_exec
```

Missing bindings fail before Redis execution. Extra bindings are allowed and ignored.

## Spreading Arrays

Use `$name...` when an array or other Ferret list should become multiple Redis arguments:

```fql
let users = query "MGET $keys..."
    in redis
    using redis
    with {
        keys: ["user:1", "user:2", "user:3"]
    }
```

An empty list contributes zero arguments. Multiple spread placeholders are expanded in their original positions. Spread syntax must occupy a complete argument; forms such as `prefix:$keys...` and `$keys...:suffix` are rejected.

Set members use the same expansion:

```fql
let added = query one "SADD roles:$id $roles..."
    in redis
    using redis_exec
    with {
        id: 42,
        roles: ["admin", "editor"]
    }
```

## Reads and Mutations

Use `redis` only for commands the connected server marks as read-only:

```fql
let leaders = query "ZRANGE scores $start $stop WITHSCORES"
    in redis
    using redis
    with {
        start: 0,
        stop: 9
    }
```

The first `redis` query lazily loads and caches the server's `COMMAND` metadata. Unknown commands, metadata failures, and commands without the read-only flag are rejected before execution. The account therefore needs permission to execute `COMMAND` for this dialect.

Use `redis_exec` for mutations or when a compatible server denies command metadata access:

```fql
let result = query one "SET session:$id $value EX $ttl NX"
    in redis
    using redis_exec
    with {
        id: sessionId,
        value: token,
        ttl: 300
    }
```

Redis modifiers and subcommands remain literal parts of the query template. There are no command-specific wrappers or option objects.

Hash writes remain generic:

```fql
let added = query one "HSET user:$id name $name active $active"
    in redis
    using redis_exec
    with {
        id: 42,
        name: "Tim",
        active: true
    }
```

Finite Stream commands also work through the same request/response path:

```fql
let eventID = query one "XADD events:$tenant * type $type payload $payload"
    in redis
    using redis_exec
    with {
        tenant: "acme",
        type: "created",
        payload: data
    }
```

## Literal Quoting and Dollar Signs

Unquoted ASCII whitespace separates Redis arguments. Single- or double-quoted Redis literals preserve whitespace and may be empty. Because the Ferret query expression is itself a string, use an outer single-quoted FQL string when the Redis template needs double quotes:

```fql
let result = query one 'SET greeting "hello world"'
    in redis
    using redis_exec
```

Double-quoted Redis literals support `\"`, `\\`, `\$`, `\n`, `\r`, `\t`, `\b`, `\a`, and `\xHH`. Single-quoted Redis literals support `\'`, `\\`, and `\$`. Quotes must wrap the complete Redis argument; malformed quotes and escapes fail before execution.

Placeholders remain active inside quoted literals. Quoting controls argument boundaries but does not turn a standalone typed binding into a string or disable a complete spread placeholder.

Only `$` followed by an ASCII identifier starts a binding. Bare `$`, `$.path`, and `$[0]` remain literal, which keeps RedisJSON paths natural:

```fql
let document = query one "JSON.GET document:$id $.profile"
    in redis
    using redis
    with {
        id: 42
    }
```

Use `\$name` in the Redis template when an identifier-shaped dollar token must remain literal.

## Execution Options

Generic execution controls stay in Ferret's `OPTIONS` clause:

```fql
let value = query one "GET user:$id"
    in redis
    using redis
    with {
        id: 42
    }
    options {
        timeout: "2s"
    }
```

`OPTIONS.timeout` accepts a Ferret duration, a duration string, or numeric milliseconds. Zero adds no query deadline; negative durations and unknown option fields are rejected. The timeout applies to command metadata lookup and Redis execution.

## Result Values

Redis nil becomes `NONE`. Strings, integers, doubles, and Booleans become matching Ferret scalars; RESP arrays and sets become Arrays; RESP3 maps with string keys become Objects. Nested aggregates are converted recursively, while Redis errors—including nested errors—surface as Ferret errors.

A top-level Redis array is the `QUERY` result list. Scalar, Object, and `NONE` responses become a one-item result list, so use `QUERY ONE` for scalar or object responses such as GET, SET, HGETALL under RESP3, INCR, and DEL.

## Stateful Redis Features

The v1 module sends one command at a time through a pooled go-redis client. It does not define pipeline, transaction, Pub/Sub, or long-lived Stream-consumer abstractions, and connection-scoped command sequences have no same-connection guarantee.

Ordinary finite request/response commands remain generic pass-through. Give blocking commands an explicit timeout; Pub/Sub and blocking event-consumer integration remain future work.

## Testing

Unit tests do not require Redis. Live integration tests run when `REDIS_URL` is set:

```sh
REDIS_URL='redis://localhost:6379/0?protocol=3' \
GOWORK=off go test ./...
```

GitHub Actions runs the same live suite against Redis 8.8.
