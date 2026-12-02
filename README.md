# Barn

Barn powers the [Ferret Registry](https://ferretlang.org/registry/), where you
can find Ferret modules, browse their versions and documentation, and publish
your own.

## Find and install modules

Use the [Ferret v2 CLI](https://github.com/MontFerret/cli/releases) to search the
Registry and inspect a module. Run `install` from the Go project that will host
Ferret.

```sh
ferret mod search archive
ferret mod info montferret/archive
ferret mod install montferret/archive
```

## Publish a module

Push a release tag to your module's public Git repository. From the module
directory, validate the release and submit it for review.

```sh
ferret mod publish --dry-run
ferret mod publish
```

The submit command opens a pull request in Barn. Once the PR passes CI and is
merged, Barn publishes the release to the Registry. See the
[publication guide](docs/publishing.md) for prerequisites, authentication, and
manual submission.

## Documentation

- [Registry artifacts and Go packages](docs/registry.md)
- [Authoring a module's API Reference](docs/api-reference.md)
- [Development and Registry operations](docs/development.md)
