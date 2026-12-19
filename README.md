# renovate-config

A shared [Renovate](https://docs.renovatebot.com/) preset for my repositories. It runs once a week, waits five days before it proposes a new release, and groups related updates so each review covers one coherent change.

## Install the preset

Add `.github/renovate.json` to the repository:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>niklas-heer/renovate-config"]
}
```

Renovate reads the preset from this repository's `default.json`. Repositories do not copy the rules. Changes here apply to every repository that extends the preset.

## Usage example

Settings in the repository's own `renovate.json` override the preset. This repository keeps the preset but runs on Saturday and leaves the `examples/` directory alone:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>niklas-heer/renovate-config"],
  "schedule": ["before 6am on Saturday"],
  "ignorePaths": ["examples/**"]
}
```

## What the preset does

- **Ecosystems:** Cargo, Go modules, npm and Bun, GitHub Actions, Nix, mise, and the other managers in `config:recommended`.
- **Schedule:** Renovate opens pull requests before 6am (Europe/Berlin) on Sunday.
- **Cooldown:** A new release waits 5 days before Renovate proposes it. Security fixes skip the cooldown.
- **Limits:** At most 3 open pull requests at a time and 2 new pull requests per hour.
- **Paired pins:** The Rust toolchain in `rust-toolchain.toml` and in `mise.toml` update in one `rust-toolchain` group. The Dagger engine in `dagger.json` and the Dagger CLI in `mise.toml` update in one `dagger` group.
- **Dagger engine:** A custom regex manager reads `engineVersion` from `dagger.json`. It keeps the `v` prefix, for example `v0.21.9`.
- **Grouped minor and patch updates:** Each ecosystem gets one `non-major` group for patch updates. Minor updates join that group only after the package reaches 1.0.0. A 0.x minor update gets its own pull request, because it can break the API.
- **Major updates:** Major updates get their own pull requests and the `breaking` label.
- **Labels:** Every pull request gets `maintenance` and `dependencies`. Security fixes also get `security`.
- **Automerge:** Off. A person reviews and merges each pull request.

## Run Renovate

Choose one of two ways to run it.

- **Mend Renovate GitHub App:** Install the [Renovate GitHub App](https://github.com/apps/renovate) on the repository. It runs on Mend's infrastructure and uses the schedule in the preset.
- **Self-hosted workflow:** Run [`renovatebot/github-action`](https://github.com/renovatebot/github-action) from a scheduled GitHub Actions workflow. The workflow needs a token that can read the repository and open pull requests.

Create the `maintenance` and `dependencies` labels in the repository, or Renovate creates them when it first needs them.

## Check the preset

The **Validate** workflow runs Renovate's validator on every push and pull request. Run the same check locally:

```sh
npx --yes --package renovate@45.43.9 -- renovate-config-validator --strict --no-global default.json
```

The command fails on unknown or misspelled options. `--no-global` checks the file as repository configuration, which is how Renovate reads a preset.

## License

[MIT](LICENSE)
