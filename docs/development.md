# Development and Registry operations

## Local checks

Install Go and Git, then run `make help` for the command list. The library's
minimum Go version is declared in [go.mod](../go.mod). CI uses Go 1.26.x for
pinned-release analysis. Live validation uses public Git repositories, the
public Go proxy, and the Go checksum database.

```sh
make check       # Formatting, vet, tests, and live Registry validation.
make validate    # Validate canonical records and pinned releases.
```

See [validation expectations](../AGENTS.md#validation-expectations-by-change)
for checks by change type.

## Generation and publication

```sh
make generate
make verify
make generate-pages OUTPUT=/tmp/barn-candidate PREVIOUS=/tmp/barn-previous
make verify-pages OUTPUT=/tmp/barn-candidate SOURCE_COMMIT="$(git rev-parse HEAD)"
make check-immutable BASE=origin/main
make check-stamped
```

The Barn CLI's `--root` option takes the Barn repository root containing
`registry/`. By default, generation writes to `dist/` beneath that root.

`make generate` and `make verify` always perform a full rebuild and remain the
recovery, migration, and debugging path. CI uses `make generate-pages` in
`auto` mode. A valid ancestor `gh-pages` tree plus Registry-only source changes
selects incremental generation. Bootstrap, the legacy root format, and
non-Registry changes select a full rebuild. Malformed or divergent cached state
fails closed and requires an explicit full rebuild.

## Publication timestamps

`make stamp` assigns missing publication timestamps. Pass
`STAMP_TIMESTAMP` with an RFC3339 value for deterministic stamping. Without
an override, Barn uses the current UTC time. The initial 17 versions were
backfilled using the committer time `2026-08-07T18:24:28Z` from `96355d9`.
All subsequent generation uses the stored timestamps.

## Trusted publication setup

Barn uses a dedicated GitHub App for the trusted canonical mutation that adds
publication timestamps after a registration pull request reaches `main`.
Maintainers must complete this setup before merging an unstamped publication:

1. Create a GitHub App named `Ferret Barn Publisher` with only the repository
   permission `Contents: Read and write`.
2. Install the App only on `MontFerret/barn`.
3. Store its App ID as the organization Actions secret
   `BARN_PUBLISHER_APP_ID`, with access limited to `MontFerret/barn`.
4. Store its private key as the organization Actions secret
   `BARN_PUBLISHER_PRIVATE_KEY`, with the same repository restriction.
5. Add `Ferret Barn Publisher` to the `main` and `gh-pages` branch ruleset
   bypass lists with `Always allow`. Block contributor pushes, force pushes,
   and deletion of `gh-pages`.
6. Run the CI workflow once with `full_rebuild` enabled to bootstrap
   `gh-pages`, then configure GitHub Pages to deploy from `gh-pages` at `/`
   while retaining `registry.ferretlang.org` and HTTPS enforcement.

When migrating from the legacy root format, upgrade strict consumers to a
provenance-aware Registry client before deploying a root index with `source`.
Older artifact-v1 parsers reject that field.

The stamping workflow keeps its default `GITHUB_TOKEN` read-only. Stamping
canonical records and publishing validated Pages candidates use dedicated,
current-repository installation tokens for direct pushes. Token or ruleset
failures stop publication. Pull request CI runs without Publisher credentials.
Keep the App private key and generated installation tokens out of the repository.

Automatic stamping runs only when a push to `main` changes a canonical module
version record under `registry/modules/<owner>/<module>/versions/`. Unrelated
pushes leave failed publications pending. After correcting Publisher
configuration, dispatch the stamping workflow manually to resume publication.

`Ferret Release Bot` remains a separate release-oriented identity. Do not reuse
its App ID or private key, widen its permissions, or assign Barn publication
responsibilities to it.

Remote validation uses provider-independent Git operations. It permits only
anonymous public HTTPS repositories, disables credentials and redirects, and
reads and analyzes only exact pinned source snapshots without executing module
code.
