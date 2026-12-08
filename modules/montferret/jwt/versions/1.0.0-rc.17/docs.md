# security::jwt Module

`github.com/MontFerret/contrib/modules/security/jwt` registers JWT signing,
verification, inspection, and key helpers under the `security::jwt` namespace.

The module exposes these functions:

- `security::jwt::inspect`
- `security::jwt::verify`
- `security::jwt::sign`
- `security::jwt::hmac_key`
- `security::jwt::public_key`
- `security::jwt::private_key`

## Install

```sh
go get github.com/MontFerret/contrib/modules/security/jwt
```

## Register The Module

```go
package main

import (
    "github.com/MontFerret/ferret/v2"

    jwtmodule "github.com/MontFerret/contrib/modules/security/jwt"
)

func main() {
    engine, err := ferret.New(
        ferret.WithModules(jwtmodule.New()),
    )
    if err != nil {
        panic(err)
    }

    _ = engine
}
```

`jwtmodule.WithMaxTokenSize` changes the maximum accepted compact JWT size
from its 64 KiB default.

## HMAC Example

```fql
let key = security::jwt::hmac_key(@secret)
let token = security::jwt::sign({ sub: "user-123" }, key, {
    algorithm: "HS256",
    expires_in: 3600,
    issued_at: true
})

return security::jwt::verify(token, key, {
    algorithms: ["HS256"],
    required: ["sub"]
})
```

`inspect(token)` decodes a token without establishing trust. Use
`verify(token, key, options)` when claims must be authenticated. HMAC secrets
and PEM-encoded RSA, ECDSA, or Ed25519 keys are converted into opaque key
handles before signing or verification.
