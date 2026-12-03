# .github

Shared GitHub Actions for gjuoun's repos.

## `npm-release.yml`

One release pipeline for every `@gjuoun` package: manual dispatch → gates → publish
contract → semver bump on main → `npm publish --provenance` → tag → GitHub release that
lists the PRs merged since the previous tag.

A caller owns the dispatch UI; this file owns the logic.

```yaml
name: release

on:
  workflow_dispatch:
    inputs:
      bump:
        description: "Version bump (semver level)"
        type: choice
        options: [patch, minor, major]
        default: patch

permissions:
  contents: write
  id-token: write

jobs:
  release:
    uses: gjuoun/.github/.github/workflows/npm-release.yml@main
    with:
      bump: ${{ inputs.bump }}
```

### Inputs

| Input | Default | What it does |
|---|---|---|
| `bump` | required | `patch` / `minor` / `major` / `prerelease` |
| `preid` | `beta` | prerelease tag id, only with `bump=prerelease` |
| `allow-prerelease` | `false` | refuses `bump=prerelease` unless true |
| `package-dir` | `.` | directory holding the `package.json` that ships |
| `bun-version` | `latest` | |
| `node-version` | `24` | |
| `gates-command` | `bun run check` | run before anything ships; empty string skips |
| `build-command` | `bun run build` | produces the published artifact |
| `dry-run` | `false` | gates, contract and version computation only; publishes nothing |

### Secrets

`NPM_TOKEN` is optional. With OIDC trusted publishing wired on npmjs.com for the package,
no token is needed at all; passing one is the fallback for a package that has not been
switched over yet.

### Publish contract

Before bumping, the pipeline checks the package at `package-dir`: `name`, `version`,
`license`, `files`, `exports`, `publishConfig.access: public`, and that `private` is not
set. A package that cannot actually be published fails here instead of at `npm publish`.

### Dry run

`dry-run: true` runs gates, the contract check, the PR collection and the version
computation, then stops before touching git or npm. Use it to prove a caller works.