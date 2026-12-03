# Contributing

Issues and pull requests are welcome at https://github.com/heidrickla/ha-github-finds. Describe what you saw and what you expected; for discovery, include the run's line from the add-on's log.

## Layout

| Path | What |
|---|---|
| `github_finds/` | The add-on: config, Dockerfile (builds the binary), AppArmor profile, docs. |
| `github_finds/finds/src/lib.rs` | The link model, the rules an entry must pass, and the server's routes. |
| `github_finds/finds/src/discover.rs` | Daily discovery: the search, candidate filter, the stars or model verdict, selection and merge. |
| `github_finds/finds/src/main.rs` | `serve` with the daily discovery thread; `discover` for one run now; `add`, `list`, `remove` over SSH. |
| `github_finds/finds/src/web/` | The page, embedded in the binary, with the shared airgap theme vendored in `airgap-theme/`. |
| `tools/deploy.sh` | Copies the add-on to a host's `/local_apps` as a local add-on (`HA_SSH=user@host`). |

`add`, `list` and `remove` take the SSH host from `--host` or `GITHUB_FINDS_HOST`, with `--key`, `--ssh-port` and `--dir` or their variables; root on the host needs no sudo. The flags and variables are in the table under [Adding finds from a workstation](../github_finds/DOCS.md#adding-finds-from-a-workstation).

## Running the page locally

From `github_finds/finds`, with a `links.json` of your own:

```
cargo run -- serve --links ./links.json --port 8091 --state ./discover.json --trusted 127.0.0.1
```

Open `http://127.0.0.1:8091/`. Without `--options` discovery is off; `--trusted 127.0.0.1` shows the trashcan as the sidebar does.

## Theme

The page uses the shared airgap theme, vendored with `theme-sync copy github_finds/finds/src/web/airgap-theme`; `theme-sync check github_finds/finds/src/web/airgap-theme` confirms the copy matches the theme's current release.

## Gates

Run these from `github_finds/finds` before a pull request:

```
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo nextest run --locked
cargo deny check
node --test src/web/app.test.js
theme-sync check src/web/airgap-theme
```

CI runs the Rust gates, frenck's app linter, yamllint, hadolint and an image build for amd64 and aarch64 that starts the image and waits for its health check.

## Commits

Commit messages follow Conventional Commits: `type(scope): description`, for example `fix(discover): skip forks`.
