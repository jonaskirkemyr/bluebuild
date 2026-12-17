# bluebuild

Personal KDE Plasma desktop image, built on Fedora Kinoite via [BlueBuild](https://blue-build.org/). GitHub Actions rebuilds and publishes the image nightly from `recipes/recipe.yml`; the desktop picks up changes on its next `ujust update` + reboot.

## Relationship to nix-config

This repo is **layer 1** of a four-layer personal setup; **layer 2 is [`nix-config`](https://github.com/jonaskirkemyr/nix-config)**, a sibling repo (Home Manager user config). Full layer table and the "what lives here vs there" rule are in that repo's README — read it before deciding where a new piece of config belongs. Short version: this repo owns the OS, binaries that touch hardware, and anything Fedora packages well; `nix-config` owns dotfiles, CLI tool config, and per-user KDE settings.

**Coupling point to watch:** `files/justfiles/nix.just` hardcodes `hm_release := "release-XX.XX"`, the Home Manager branch used to bootstrap (`nix run home-manager/<branch>`) before `home-manager` exists on a fresh machine's `PATH`. This must always match the `home-manager.url` ref in `nix-config/flake.nix`. When nixpkgs/home-manager gets bumped in `nix-config`, bump this value here too, in the same change if possible — it's the one place the two repos' version strings have to agree.

`image-version: 44` in `recipes/recipe.yml` pins the Fedora major deliberately — bump it only on purpose when a new Fedora release is out, never incidentally.

## Working here

- The recipe (`recipes/recipe.yml`) is the source of truth for packages, flatpaks, and system files — nothing is installed by hand on the running machine.
- `docs/SETUP.md` and `docs/GETTING_STARTED.md` cover the user-facing workflow (bootstrapping a fresh install, updating, rolling back) — read those before re-explaining that ground in a PR or commit message.
- Dependabot (`.github/dependabot.yml`) only watches `github-actions`; it does not know about the BlueBuild recipe or Nix inputs over in `nix-config`.
