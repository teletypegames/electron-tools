# electron-tools

Templates for desktop apps built with [Electron](https://www.electronjs.org) on the
WarpEngine `electron` platform (WarpEngine 4.3+): a store client, a launcher, a tool, or an
HTML game that wants a window of its own.

- `.woodpecker.yaml` (written by New Game, not kept here) — the one-line marker
  (`platform: electron`): the full pipeline
  (version → linux → windows → upload → publish) is served by the update server's Woodpecker
  configuration extension; preview it with
  `curl "https://teletypegames.org/build/config?platform=electron"`.
- `example-makefile.make` — the `Makefile` of a new project from the template: the
  shared targets (`build`, `run`, `check`, `clean`, `mac-release`, see below) plus
  `install` and `package` (the Linux AppImage).
- `example-tasks.json` — VS Code `.vscode/tasks.json`: `build` (the default
  build task) and `package (Linux)` as `warpengine` tasks on the `Makefile`,
  and `run (Electron)` (`npm start` on this computer).
- `hello/` — a minimal Hello World app: `package.json` with `electron` and `electron-builder`
  pinned, its `package-lock.json` (the pipeline runs `npm ci`), `main.js`, `index.html`.
- `example-claude.md` → `CLAUDE.md` and `example-assets-readme.md` → `assets_src/README.md`: a new game's graphics are `.aseprite` sources in `assets_src/` that WarpEngine Paint exports (`warpengine-paint`, the ttg plugin's `we-game-graphics` skill); never hand-written graphics data
- `warp-template.json` — what the WarpEngine Toolbox's *New Game* copies from this repo
  ("Start from the template only"), with the app's name, title, author and description
  filled in. The toolbox writes `.woodpecker.yaml`, `we.metadata.json` and `README.md` itself.
  The Hello World files are `templateOnly`: starting from the demo leaves them out.

*Start from the demo* gives the [WarpEngine Desktop](https://git.teletypegames.org/stores/we-desktop)
instead: a store client of your own, pointed at the catalog the toolbox is connected to.

## What the pipeline expects

- `electron-builder` in `devDependencies`, and a `package-lock.json`;
- the version in `package.json` (the toolbox's *Release* bumps it there);
- a TypeScript app sets `entry: tsc` in the marker: the pipeline compiles it with
  `tsc -p tsconfig.build.json` and bundles `src/preload/preload.ts` and `src/renderer/main.ts`
  with esbuild; `typecheck: tsc` and `lint: eslint` turn the checks on. The app's npm
  scripts and electron-builder hooks do not run in the CI.

The pipeline builds a Linux AppImage (`<name>-<version>-linux-x64.zip`, always) and a
Windows NSIS installer (`<name>-<version>-win-x64.zip`, through Wine on an x86_64 CI agent).
macOS packages need a Mac: `make mac-release` there (below).

The builder image is `git.teletypegames.org/build/electron-builder`:
`electronuserland/builder:22-wine`, mirrored unchanged.

## Makefile contract

The Makefile has the targets every WarpEngine template shares: `build`, `run`, `check` (local checks; the CI runs only the checks the marker turns on),
`clean` and `mac-release` (the macOS zips, built and released on a Mac). `warp-engine check makefile` of the
[WarpEngine CLI](https://wiki.teletypegames.org/godoc/warp-engine-cli/latest/cmd/warp-engine/)
checks a project against it. `check` runs the `check` script of
`package.json` when there is one, locally; the CI runs none of the app's scripts (see the
marker options below).

## macOS packages

`mac-release` builds a zip per architecture (`mac-x64`, `mac-arm64`) with
`electron-builder --mac zip` on the Mac and releases them with the
[WarpEngine CLI](https://wiki.teletypegames.org/godoc/warp-engine-cli/latest/cmd/warp-engine/):
`warp-engine release upload` sends the zips into the release's folder and
`warp-engine release publish --platform electron` publishes the release again, which keeps
the CI's files and adds these. Install the CLI once on the Mac (into `~/.local/bin`):

```sh
curl -fsSL https://git.teletypegames.org/engines/warp-engine-cli/raw/branch/master/install.sh | sh
```

or, with Go, `go install git.teletypegames.org/engines/warp-engine-cli/cmd/warp-engine@latest`.
The token is an application token with the `update` + `upload` scopes; the server is
`WARP_SERVER` (default `https://teletypegames.org`):

```sh
WARP_TOKEN=... make mac-release VERSION=x.y.z
```

Run it after the CI pipeline has created the release.

## Locally

```sh
npm install
npm start          # run it
npm run dist       # package for this machine
```

## Dev container

`warp-template.json` has a `devcontainer` key that the WarpEngine Toolbox reads
(an older toolbox ignores it): a new project gets `.devcontainer/` from
`example-devcontainer.json` and `example-devcontainer.Dockerfile` — the CI
builder image the host names (`{builderImage}`) plus git and a `dev` user —
so a computer with only Docker builds with the same toolchain as the pipeline.
The tasks of `example-devcontainer-tasks.json` are merged into
`.vscode/tasks.json`: `dev image` builds the container image, `play` builds the
game and plays it in the host's web runtime. A new project from the template (not from the demo, which has its own) also gets `example-makefile.make` as its `Makefile`, the pipeline's npm steps as targets (`build`: `npm ci`, `check`, `build`; `package`: the Linux AppImage). In the container `node_modules` is a volume of its own, apart from the one of this computer, so the Linux packages there never mix with yours. The app window does not open in the container: `run (Electron)` builds there and runs `npm start` here, with a local Node; `play` shows `index.html` in the Play panel.
The container editor gets its extensions from `example-devcontainer.json`: the WarpEngine Toolbox, Makefile Tools (its configure prompts off; the Toolbox tasks build) and ESLint and Prettier. It also mounts the computer's Docker socket, with the Docker CLI in the image and `dev` in the socket's group, so the Toolbox lists, starts and restarts the local engine's containers from inside the container.
For an existing game repo, *WarpEngine: Add Dev Container* adds it and merges
the tasks, keeping yours.
