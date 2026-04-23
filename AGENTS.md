# Repository Guidelines

## Project Structure & Module Organization

This repository is an OpenMANET firmware tree based on OpenWrt. Board profiles and build fragments live in `boards/`, with shared fragments in `boards/common*` and board-specific files such as `boards/ekh-bcm2711/target_diffconfig`. OpenWrt package definitions are in `package/`; kernel targets, device trees, and platform patches are in `target/`. OpenMANET board patch overlays live in `patches/<board>/`. Build outputs and caches are generated under `bin/`, `build_dir/`, `staging_dir/`, `tmp/`, `dl/`, `feeds/`, and `toolchain/`; avoid committing these unless a task explicitly requires it.

## Build, Test, and Development Commands

Configure a board and install feeds:

```sh
./scripts/openmanet_setup.sh -i -b ekh-bcm2711
```

Download sources before builds:

```sh
make download
```

Build firmware images, with optional verbose logs:

```sh
make -j8
make -j8 V=sc
```

Useful targeted checks while iterating:

```sh
make target/linux/prepare V=sc
make package/kernel/mac80211/compile V=sc
./scripts/diffconfig.sh
```

Images are written to `bin/targets/<platform>/<target>/`.

## Coding Style & Naming Conventions

Follow OpenWrt conventions. Use tabs in Makefiles and Kconfig-style files where the surrounding code does. Keep package names lowercase and type-prefixed, for example `kmod-r8125`. Name board fragments by purpose, such as `target_diffconfig` or `kmods_diffconfig`. Kernel patches should remain numbered, descriptive, and scoped to one subsystem or board.

## Testing Guidelines

There is no single repository-wide unit test suite. Validate with the smallest relevant OpenWrt target first, then run a full image build for each affected board. For package changes, compile the package directly. For kernel or patch changes, run `make target/linux/prepare V=sc` and verify patches apply cleanly before a full build. Include the exact board and commands tested in PR notes.

## Commit & Pull Request Guidelines

Recent history uses concise conventional prefixes, often scoped: `fix(bcm2711): ...`, `feat: ...`, `build(feed): ...`, `ci: ...`, and `chore(venice): ...`. Keep each commit focused on one board, package, feed update, or build concern. Pull requests should describe the affected hardware, summarize behavior changes, link issues when relevant, and include build or failure logs for patch rebases and kernel updates.

## Agent-Specific Instructions

Before editing, run `git status --short` and preserve unrelated local changes. Prefer `rg` for searches. When changing kernel versions, feeds, or mac80211 backports, record the validation target and avoid committing generated build directories.
