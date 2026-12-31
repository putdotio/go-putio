# Release

## Delivery Model

On pushes to `main`, [CI](../.github/workflows/ci.yml) runs both Go test jobs,
race detection and lint before Wax plans a release. Pull requests and manual
runs only verify the module.

Wax reads Conventional Commits since the last stable `v*` tag. When a release
is due, the shared publisher uses `GITHUB_TOKEN` to create the tag and an
immutable GitHub release with notes. Only publication gets `contents: write`.
CI verifies the release signature against the tested commit.

Go consumers resolve the tag directly. The [stable track](../wax.json) has no
assets, so the [owner grant](https://github.com/putdotio/.github/blob/main/release/authority.json)
uses `empty` with a blank signer. No App key or version commit is needed.

## Versioning

Conventional Commits drive automated version selection:

- `fix:` creates a patch release
- `feat:` creates a minor release
- `feat!:` or `BREAKING CHANGE:` creates a major release
- `ci:`, `docs:`, `test:`, and `chore:` do not create a release by default

Before a v2 release, update the module path and imports for
[Go major version suffixes](https://go.dev/ref/mod#major-version-suffixes).

## Recovery

If publication stops, inspect the original run, tag and release before retrying.
Retain the plan artifacts and follow the
[workflow recovery guide](https://github.com/uinaf/.github#recover-a-workflow-release).
Never move a tag or
replace a draft. For a published release, check its signature and resolve the
module from a clean consumer, replacing `vX.Y.Z` with the release tag:

```bash
gh release verify vX.Y.Z -R putdotio/go-putio
go mod download -json github.com/putdotio/go-putio@vX.Y.Z
```

## Local Checks

Before changing release wiring, validate the repo-local guardrails:

```bash
go test -v ./...
go test -race -count=1 ./...
golangci-lint run ./...
arbitre --profile correctness
```
