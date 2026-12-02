# Authoring a module's API Reference

## Generated content

Barn generates a Ferret API Reference from each release's pinned Go source
and publishes it as `api.json`. The artifact contains namespaces, functions,
fixed or variadic signatures, structured parameters, return values, visible
failures, deprecation metadata, and Go-doc prose. Go registrations determine
which functions appear. Barn skips the manifest's `exports` list.

Document constants, types, properties, methods, queryable host values, and
query dialect strings in the required module `README.md`. Barn publishes
that README separately as `docs.md` and `docs.html`.

Named registered declarations may provide structured Ferret-facing metadata
using the canonical [Ferret API Documentation v1
contract](https://github.com/MontFerret/specs/blob/v1.12.0/docs/api-documentation-v1.md).
Barn normalizes Go line and block documentation, delegates the reusable grammar
and metadata validation to `github.com/MontFerret/specs/pkg/api`, and maps a
typed documentation error back to the declaration's exact source position.
Comments on declarations that are not part of the registered Ferret API are not
parsed.

Without structured parameter docs, Barn emits name-only entries from the
analyzed Go signature. An authored parameter list replaces those entries and
must match the fixed Ferret arity. Variadic registrations may describe
multiple logical parameters. Malformed docs or an arity mismatch fail analysis
and publication preparation.

Barn takes semantic parameter and return types from the authored metadata,
using Specs' recursive `named`, `union`, and `list` model. Fixed arity and
variadic registration determine signature identity.

Generated documents continue to use the closed API Reference v1 wire contract,
`schemaVersion: 1`, and its existing schema ID. The canonical model, strict JSON
parser, and same-document validator are provided by Specs `pkg/api`.

## Supported registration forms

- an inline or statically named callback passed to `sdk.NewModule`
- a returned local module type whose `Register(module.Bootstrap) error` method
  performs registration, as used by the LLM module
- module-local helper calls across packages with statically propagated
  `Library` and `Namespace("...")` values
- `sdk.RegisterFunctions` with direct `sdk.Func` values, static composite
  slices, and static `append` composition
- `sdk.Bind` and `sdk.Bind0` through `sdk.Bind4`
- direct `Function().A0()` through `A4()` and `Var()` builder chains with
  `Add`
- named functions, function literals, or factories whose return paths resolve
  to exactly one statically identifiable function target

Configuration branches are analyzed as a union, so optional registrations and
legacy global registrations must all remain statically recognizable. Missing
or `_` Go parameter names become stable `arg1`, `arg2`, and so on. Go-doc text
is included only when a registered value resolves unambiguously to a named Go
declaration.

Dynamic function or namespace names, loop or map-built definitions,
reflection, interface-dispatched or external registration helpers,
function-builder `From` or `Remove`, ambiguous factories, and dynamically
selected module roots are unsupported. Barn fails validation and publication
preparation instead of emitting a partial artifact.

Modules that register hooks or host values but no Ferret functions still emit
a valid API Reference with an empty `namespaces` array. Those non-function
surfaces remain documented only in the required hand-written documentation.

## Analysis environment

Barn analyzes source without checking it out into a working repository and
without executing module code. It materializes the exact verified commit into
a temporary tree, rejects symlinks and other non-regular source-tree entries,
and rejects local `replace` directives that resolve outside that tree. It then
loads non-test packages rooted at the manifest source directory with Go AST
and type information.

Analysis uses the fixed `linux/amd64` platform with CGO disabled, the locally
selected Go toolchain, `GOWORK=off`, `GOENV=off`, read-only modules, build-VCS
metadata disabled, and only the public Go proxy and checksum database. VCS
dependency fallback is disabled. CI currently runs Go 1.26.x because that is
required by the published module set. The library module declares a Go 1.25
minimum. A release must type-check under that analysis environment.
