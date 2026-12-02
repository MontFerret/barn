# Registry artifacts and Go packages

Barn generates the public static Registry from reviewed registration records.
Start at the [root index](https://registry.ferretlang.org/index.json) and follow
its links to categories, modules, versions, and their content. Consumers can
work entirely from the published distribution.

## Layout

```text
registry/
  modules/
    <owner>/
      <module>/
        manifest.json
        versions/
          v<semver>.json
  plugins/
gh-pages branch root
  .nojekyll
  CNAME
  index.json
  categories.json
  categories/
    <category>.json
  modules/
    index.json
    <owner>/
      <module>/
        index.json
        versions/
          <version>/
            api.json
            index.json
            docs.html
            docs.md
  plugins/
    index.json
```

`registry/modules/` contains the reviewed module records.
`registry/plugins/` is reserved for future plugin registrations. Barn writes
local builds to the disposable `dist/` directory. GitHub Pages serves the
public hierarchy from the root of the CI-owned `gh-pages` branch.

## Indexes and categories

The root index records `source.commit`, the exact `main` revision used to
generate the public tree. Incremental publication uses this provenance to
reuse unchanged release directories byte for byte and rebuild the affected
releases and shared indexes.

`categories.json` is the lightweight category discovery index. It lists
each category's stable ID, generated display name, module count, and link to
the corresponding `categories/<category>.json` document. Each category
document lists its modules using the same `id`, `latest`, and `href` fields
as `modules/index.json`. Follow the `href` for the full module record.

A module's categories come from the `ferret.yaml` of its highest stable
release, or its newest prerelease if it has no stable release. Categories are
explicit, flat metadata. A module can appear in several category indexes.

## Module identity and release metadata

The canonical identity is the lowercase `<owner>/<module>` coordinate.
Registry manifests contain only that identity and an anonymous HTTPS Git
source. Barn rejects mixed-case identity values and directory segments before
Git inspection or distribution generation. Generated module IDs use the
exact `<owner>/<module>` value. Runtime namespaces are independent and
case-sensitive.

Each version record names a Git tag and pins the exact commit to which the tag
must resolve. Package descriptive metadata comes from `ferret.yaml` at the
pinned commit and optional monorepo source path. The installable package path
comes from the adjacent `go.mod` module directive. Barn parses and validates
that directive against the published version.

After an unstamped version record reaches `main`, Barn assigns `publishedAt`
once and commits it back to the canonical record. The value is a whole-second
UTC RFC3339 timestamp and is immutable after assignment. Generated module
documents copy that stored value into each version summary.

For each version, Barn publishes the exact pinned module README bytes as
`docs.md` and a sanitized HTML fragment with stable heading anchors as
`docs.html`. It resolves relative links against the manifest's documentation
URL without fetching it. The generated `api.json` comes from the pinned Go
registrations. [API Reference authoring](api-reference.md)

Barn uses the Registry v1, Module Manifest v1, and generated artifact v1
contracts from [Ferret Specs](https://github.com/MontFerret/specs).

## Public Go API

Barn exposes two reusable packages for CLIs and other Go tooling:

- [`pkg/registry`](../pkg/registry) follows artifact links from the root index.
  It handles HTTP transport, same-origin navigation, and cross-document
  consistency. Specs provides artifact parsing and same-document validation.
  Version records expose `Version.Package.Path` and absolute content artifact
  URLs. Each version summary includes the stored `PublishedAt` time.
- [`pkg/publish`](../pkg/publish) validates a tagged release and returns the Barn
  records needed for a pull request. The caller submits the records.

`registry.NewClient()` uses the production Registry. Use `WithBaseURL` and
`WithHTTPClient` to supply a different endpoint or HTTP client.

```go
client, err := registry.NewClient()
if err != nil {
	return err
}

modules, err := client.Search(ctx, registry.SearchOptions{
	Query: "archive",
})
if err != nil {
	return err
}
```

Search queries are case-insensitive substring matches against canonical module
IDs and descriptions. When `Category` is set, text matching is limited to the
modules in that category.

To prepare records, pass the local module directory and an already-pushed tag.

```go
result, err := publish.Prepare(ctx, publish.Request{
	Directory: ".",
	Tag:       "v1.2.3",
})
if err != nil {
	return err
}

// result.Files contains deterministic Barn-relative source records. The
// caller decides how to place them in a branch and submit a pull request.
```

`publish.Prepare` loads `ferret.yaml`, consults the static registry to
distinguish a new module from a new version, resolves the tag through anonymous
HTTPS Git, validates the pinned manifest and documentation using the same Git
inspection and API-analysis path as Barn CI, and returns structured records
without modifying either repository. Source-analysis failures are exposed as
the public `publish.StageAPI` preparation stage.
