# Publish a module

Use the [Ferret v2 CLI](https://github.com/MontFerret/cli/releases) to submit
a tagged release to the [Ferret Registry](https://ferretlang.org/registry/).

## Prepare the release

Your module's public repository must support anonymous HTTPS Git access. In the
module root, commit the following files before tagging:

- `ferret.yaml` with the lowercase `<owner>/<module>` name and exact release
  version.
- `go.mod` with a module path compatible with the release version.
- `README.md` with the release documentation Barn will publish for that version.

For a monorepo module, keep these files together in its declared source
directory. Barn also checks that the module type-checks under its analysis
environment and uses [supported Ferret registration patterns](api-reference.md).

Tag the commit and push the tag. A standalone module defaults to `v<version>`.
A monorepo module defaults to `<source-path>/v<version>`, for example
`modules/http/v1.2.3`.

```sh
git tag v1.2.3
git push origin v1.2.3
```

## Validate and submit

Run these commands from the module directory. The dry run checks the release
and prepares the records. The submit command creates or reuses your personal
Barn fork, commits the records there, and opens a pull request against Barn.

```sh
ferret mod publish --dry-run
ferret mod publish
```

Use `--dir modules/http` to point at a module directory from elsewhere in the
repository. For a custom tag, pass the same `--tag` value to both commands.

For submission, the CLI looks for `GH_TOKEN`, then `GITHUB_TOKEN`, then the
credential from `gh auth token --hostname github.com`. The credential needs
access to write to your fork and open a PR against Barn. Dry runs and
`ferret mod publish --print` read public sources and can run without a GitHub
credential.

Retrying an identical active submission returns the existing PR. An already
published release is a successful no-op. Published records and divergent
publication branches are protected from overwrite.

## Submit records manually

For recovery or external automation, run the following command from the
module directory to get the Barn-relative paths and records as JSON:

```sh
ferret mod publish --print
```

Apply just those records on a branch in a Barn fork and open a PR. A new module
adds its manifest and its first version record. Later releases add one new
version record. For example, a first release adds:

```text
registry/modules/acme/http/
  manifest.json
  versions/
    v1.2.3.json
```

The version record pins the full lowercase commit hash the tag resolves to. To
check that hash in a local clone of the module repository, run
`git rev-parse 'v1.2.3^{commit}'`. Use the records as generated and leave
`publishedAt` for Barn to assign. Keep existing records and generated
artifacts out of the submission. The `registry/plugins/` directory is reserved.

Run `make check` in the Barn checkout to validate the branch before submitting.

## After submission

CI validates the PR against the public tagged source, checks the pinned
commit, and generates candidate documentation and Registry artifacts. Those
candidate artifacts are discarded. After merge, Barn stamps the canonical
version record with its publication time, publishes the version's artifacts,
and updates the indexes. Barn keeps the release's stored publication time
and reuses its version artifacts during incremental publication. [Registry artifacts](registry.md)
