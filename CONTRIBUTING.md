# Contributing to Reshot

Thanks for helping! Reshot aims to stay **fast, simple and local-only** — please
keep that in mind when proposing features.

## Getting started

1. Install [Rust](https://rustup.rs/) (stable), Node.js 20+ and the
   [Tauri prerequisites](https://tauri.app/start/prerequisites/).
2. `npm install`
3. `npm run tauri dev`

To iterate on the overlay UI only, run `npx vite` and open it in a browser —
`src/ipc.ts` provides a fixture frame outside Tauri.

## Before opening a pull request

Run the same checks as CI:

```bash
npx tsc --noEmit
cd src-tauri
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

Then try the change in the real app (`npm run tauri dev`), ideally on more than
one monitor / scale factor if it touches capture or the overlay.

## CI

CI does not run on pull requests from forks: the repo is public and the Linux
jobs run on a self-hosted runner (label `reshot-ci`, Ubuntu 24.04 x86_64). It
runs on every push to `main`, and a maintainer can start it for a branch:

```bash
gh workflow run ci.yml --ref <branch>
```

The runner's user has no root access, so the system libraries are installed on
the server once:

```bash
apt-get install build-essential pkg-config libssl-dev libwebkit2gtk-4.1-dev \
  libayatana-appindicator3-dev librsvg2-dev patchelf libxdo-dev libxcb1-dev \
  libxrandr-dev libdbus-1-dev libpipewire-0.3-dev libwayland-dev libegl-dev \
  libgbm-dev clang xdg-utils file
```

The macOS and Windows jobs need GitHub-hosted runners. They run only while the
repository variable `HOSTED_RUNNERS` is `true`.

Releases build on self-hosted runners only: Linux on `reshot-ci`, Mac on
`reshot-mac` (Apple silicon, with Xcode) and Windows on `reshot-windows`. The
last two are not services: start them by hand before pushing a tag, and stop them
with Ctrl+C when the release is done. To try the builds without publishing
anything, run `gh workflow run release.yml --ref <branch>`.

On the Mac, run `./run.sh`. On Windows, Git's `bash` has to come before the WSL
one in `PATH`:

```powershell
$env:Path = 'C:\Program Files\Git\bin;' + $env:Path
.\run.cmd
```

## Guidelines

- Keep pull requests small and focused; one change per PR.
- Use [Conventional Commits](https://www.conventionalcommits.org/)
  (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:` …).
- Rust: no `.unwrap()`/`.expect()` outside tests, errors go through
  `src-tauri/src/error.rs`. Any `unsafe` needs a `// SAFETY:` comment.
- All Tauri calls from the frontend go through `src/ipc.ts`.
- New dependencies need a short justification in the PR description.
- Platform-specific code lives in `src-tauri/src/platform/`.

## Reporting bugs

Please use the issue templates and include your OS, version, monitor setup
(count, resolution, scaling) and steps to reproduce. A screen recording helps a
lot for overlay/flicker issues.

By contributing you agree that your contributions are licensed under the
[MIT License](LICENSE).
