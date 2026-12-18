# Setup and everyday tasks

Commands, in order. For *why* the setup is split the way it is, see [GETTING_STARTED.md](GETTING_STARTED.md).

## Set up a freshly installed machine

The image ships `ujust` recipes for all of this ([`files/justfiles/nix.just`](../files/justfiles/nix.just)), so there is nothing to copy-paste from a browser.

```bash
ujust setup-home-manager                 # clones nix-config, applies shell/prompt/dotfiles
ujust set-git-identity <username>        # name, email and signing key
ujust set-default-shell                  # switches your login shell to zsh
# log out and back in
```

That's it. After logging back in you have your zsh, starship prompt, aliases, git config, kitty config and CLI tools.

Run `ujust` with no arguments to see every recipe the image provides.

### There is no `setup-nix`

Nix is part of the image, from Fedora's own `nix` and `nix-daemon` RPMs. Nothing to install, no installer to download on first boot, and `nix` is `/usr/bin/nix` so it's on `PATH` in every shell without logging out and back in. `ujust check-nix` reports whether it's healthy.

The one piece that isn't obvious: `/nix` ships *inside* the image, and the image root is read-only ([composefs](https://github.com/containers/composefs)), so the store would be unwritable as shipped. A [`nix.mount`](../files/system/usr/lib/systemd/system/nix.mount) unit bind-mounts `/var/lib/nix` over it. Two consequences worth knowing:

- **The store survives `rpm-ostree rollback`.** `/var` is outside the image. Rolling the system back doesn't roll your Nix packages back — use `home-manager generations` for that.
- **`/var/lib/nix` is where the disk space goes.** `nix store gc` if it gets large.

### About `set-git-identity`

The `nix-config` repo is public and contains nothing identifying — no name, email or signing key. Those go in an untracked `~/.config/git/identity`, which this recipe writes for you from a GitHub username: it fetches `https://github.com/<username>.gpg` (the *public* half of your uploaded keys) and pulls the fingerprint, name and email out of it. Nothing is imported into your keyring.

It only enables `commit.gpgsign` if the matching **private** key is actually present — GitHub can't hand you one of those. So on a genuinely fresh machine:

```bash
gpg --import /path/to/your-secret-key-backup.asc
ujust set-git-identity <username>         # re-run; signing now turns on
```

## Everyday tasks

| I want to... | Do this |
|---|---|
| add/remove a system package, Flatpak or font | edit [`recipes/recipe.yml`](../recipes/recipe.yml), push, then `ujust update` on the machine |
| change my `.zshrc`, aliases, prompt, git config | edit `~/nix-config/home/home.nix`, then `home-manager switch --flake ~/nix-config#$USER` |
| change the KDE panel, its widgets, the clock, wallpaper or virtual desktops | edit `~/nix-config/home/plasma.nix`, `home-manager switch`, then log out and back in |
| apply my touchpad and power-management settings to this machine | `ujust configure-plasma` — edit [`files/justfiles/plasma.just`](../files/justfiles/plasma.just) to change them. KDE keeps these per device or behind a root helper, so `nix-config` can't declare them |
| pull my config changes from another machine | `ujust update-home-manager` |
| change my git name/email/signing key | `ujust set-git-identity <username>` |
| undo a bad Home Manager change | `home-manager generations`, then run the `activate` path of an older one |
| undo a bad image update | `rpm-ostree rollback && systemctl reboot` |
| give one project its own toolchain | `ujust create-flake <language>` in the project directory — see below |
| know whether something belongs in the image or in Nix | see the table at the bottom |
| find this page again | `ujust docs`, or *System Guide* in the app menu |

## Give a project its own toolchain

One command, in the project directory. Nothing global changes.

```bash
ujust create-flake nodejs        # also: csharp, java, kotlin. No argument lists them
```

That copies a `flake.nix` and a `.envrc` into the current directory, stages both (Nix ignores untracked files in a git repo, which otherwise fails confusingly), adds `.direnv/` to `.gitignore`, and runs `direnv allow`. Press enter and you are in the shell. The first entry builds the toolchain so it takes a while; after that it is instant.

The templates are starting points — the package list is the whole point of the file:

```nix
packages = with pkgs; [ nodejs_22 pnpm ];
```

`node` is 22 inside the directory and gone outside it. A sibling project pinning `nodejs_24` gets 24. Same for `jdk21`, `python312`, `dotnet-sdk_10` and the rest — search names at [search.nixos.org/packages](https://search.nixos.org/packages). `nix flake update` in the project moves the pinned versions forward when you want them moved.

**The templates live in the `nix-config` repo**, not in this one, in [`templates/`](https://github.com/jonaskirkemyr/nix-config/tree/main/templates). A template is something you tweak the week after writing it, and a change here costs a CI build, an `ujust update` and a reboot, while a change there costs a `git pull`. The recipe is a thin wrapper around `nix flake init -t ~/nix-config#<language>`, which is a plain Nix feature and works on any machine — the recipe exists so the thing is discoverable in `ujust` and so the staging, `.gitignore` and `direnv allow` steps aren't yours to remember.

`direnv` and `nix-direnv` (which caches the shells and keeps a gcroot, so `nix store gc` doesn't undo the first build) come from your Home Manager config, so all of this works with no extra setup.

### Extras: containers

Optional add-ons go on the end of the same command, or onto a project that already has a flake:

```bash
ujust create-flake java containers           # new project, with the extra
ujust add-flake-extra containers             # existing project
ujust add-flake-extra                        # no argument lists them
```

| Extra | Adds |
|---|---|
| `containers` | `hadolint`, `dive`, `lazydocker`, a `compose.yaml` stub, and a shell-entry warning if the container socket is missing |

An extra never overwrites a file that is already there, so re-running is safe. The definitions live in `nix-config` (`extras/`), for the same reason the templates do.

### Docker and compose

`docker` and `docker compose` work, but the engine is the rootless Podman that Fedora Atomic ships — there is no Docker daemon. This part is in the image, not in a flake, because it needs things a dev shell cannot create: a systemd user socket (`podman.socket`), setuid `newuidmap`, and a sysctl.

- `podman-docker` makes `docker` an alias for `podman`; `docker-compose` is the real compose v2 binary.
- `DOCKER_HOST` points at `$XDG_RUNTIME_DIR/podman/podman.sock` ([`60-docker-host.conf`](../files/system/usr/lib/environment.d/60-docker-host.conf)), so compose, Testcontainers and IDE plugins use Podman's API unchanged. It is set for graphical sessions; a plain tty login needs `export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/podman/podman.sock`.
- Ports from 80 up bind without root ([`99-unprivileged-ports.conf`](../files/system/usr/lib/sysctl.d/99-unprivileged-ports.conf)).
- Bind mounts need `:Z` because of SELinux: `./data:/data:Z`.
- Testcontainers may also want `TESTCONTAINERS_RYUK_DISABLED=true`.

**VS Code:** launch it as `code .` from a terminal that's already inside the directory, so it inherits the dev shell. If you launch it from the KDE menu instead, install the [direnv extension](https://marketplace.visualstudio.com/items?itemName=mkhl.direnv) so it picks the environment up itself.

## Where does a given thing go?

| Thing | Goes in | Why |
|---|---|---|
| login shell binary (`zsh`) | `recipe.yml` (`dnf`) | `/etc/passwd` needs a system path, and Home Manager's zsh module installs no package |
| Nix itself, and the nix daemon | `recipe.yml` (`dnf`) | layer 2 can't bootstrap itself; and a shared store needs a system mount unit and system build users, which are not things a user config can create |
| `.zshrc`, aliases, prompt, git config, `kitty.conf` | `nix-config` (Home Manager) | changes often; no rebuild, no reboot |
| GUI apps that need GL or host toolchains (`kitty`, `code`) | `recipe.yml` (`dnf`) | must see the real drivers and the Nix store; a Flatpak sandbox can't |
| the browser (Edge) | `recipe.yml` (`dnf`) | the RPM is Microsoft's own build and trusts the system CA store; the Flatpak is neither |
| the default browser | `files/system/etc/xdg/kde-mimeapps.list` | a system-wide default; picking another in System Settings still wins for that user |
| other GUI apps (Firefox, Bitwarden) | `recipe.yml` (`default-flatpaks`) | updates independently of the image, doesn't bloat it |
| IntelliJ | `nix-config` (`home.packages`) | it has to see nix dev shells, direnv and their JDKs, which a Flatpak sandbox can't. It's the one GUI app that comes from Nix |
| Claude Code (`claude`) | `nix-config` (`home.packages`) | a CLI tool |
| your Claude rules and skills (commits, PRs, issues, testing) | `nix-config` (`home/claude/`) | user-level and the same in every repo; Home Manager links them into `~/.claude/` |
| a browser extension that must be on every install (Bitwarden, for passkeys) | `files/system/etc/opt/edge/policies/managed/` in this repo | Edge reads force-install policies from there; the extension can't be removed from the browser |
| CLI tools | `nix-config` (`home.packages`) | unless it needs a system path or GL, then `recipe.yml` |
| fonts | `recipe.yml` (`fonts`) | fontconfig should serve them to Flatpaks too |
| KDE panel layout, widgets (plasmoids), themes, shortcuts | `nix-config` (Home Manager + [plasma-manager](https://github.com/nix-community/plasma-manager)) | it's all `~/.config/plasma*` — per-user and changes often, so no rebuild and no reboot |
| a KDE widget or theme that must exist for *all* users, or on the SDDM login screen | `recipe.yml` (`dnf`) | plasma-manager is per-user and explicitly won't touch the login screen (that needs root) |
| Node 18 here, Node 24 there | `flake.nix` + `.envrc` in the project | the image has no per-directory concept; the recipe is global, always |
| the starting point for one of those `flake.nix` files | `nix-config` (`templates/`) | `ujust create-flake` is a wrapper around `nix flake init -t`; the templates change often, and a change in the image costs a build and a reboot |
| container engine, `docker`/`docker compose` commands | `recipe.yml` (`dnf`, `systemd`) | needs a systemd socket, setuid helpers and a sysctl. A flake only adds client tools (`extras/containers` in `nix-config`) |
| a systemd unit or `/etc` file | `files/system/` in this repo | |
| a CA certificate to trust | `files/system/usr/share/pki/ca-trust-source/anchors/` in this repo | [`ca-trust.sh`](../files/scripts/ca-trust.sh) rebuilds the bundle at build time. Firefox and Java keep their own stores and ignore it |
| a kernel tunable (`sysctl`), e.g. the inotify limits | `files/system/usr/lib/sysctl.d/` in this repo | per-machine, needs root, and `/usr/lib` leaves `/etc/sysctl.d` free as your local override |
| system locale, keyboard layout, timezone | `recipe.yml` (`script` → [`system-defaults.sh`](../files/scripts/system-defaults.sh)) | otherwise `systemd-firstboot` asks for all three on the first boot of every fresh install |
| your actual data, backed up | Pika Backup (in the image; the setup is per user, in its GUI) | nothing else here backs up `/home`. See [below](#back-up-home) |

## When something goes wrong

| Symptom | Fix |
|---|---|
| `home-manager switch` aborts: "would be clobbered" | it's refusing to overwrite an existing file — re-run with `-b bak` (the `ujust` recipe already does) |
| anything Nix-related | `ujust check-nix` first — it names which of the four parts (binary, store mount, daemon, home-manager) is missing |
| `ujust setup-nix`: unknown recipe | it's gone; Nix is built into the image. See ["There is no `setup-nix`"](#there-is-no-setup-nix) |
| `nix: command not found` | your image predates Nix being built in: `ujust update && systemctl reboot`. Unlike the old installer-based setup, logging out and back in is *not* part of the fix — `nix` is `/usr/bin/nix` |
| nix fails to build or install anything, "read-only file system" | the store mount didn't come up, so `/nix` is still the read-only copy from the image. `systemctl status nix-store-dir.service nix.mount` — the first creates `/var/lib/nix`, the second binds it onto `/nix` |
| `nix-daemon` won't start, or "cannot connect to socket" | `systemctl is-active nix-daemon.service` — `inactive` means a `Condition` skipped it (usually the store mount, per the row above), `failed` means it tried and couldn't. `journalctl -b -u nix-daemon.service` says which. Note there is deliberately no `nix-daemon.socket`: with socket activation systemd creates the socket as `init_t`, which the policy won't let it do in a `default_t` directory ("Failed to create listening socket: Permission denied"). The daemon creates its own |
| `warning: 'nix' is not owned by nixbld` / permission errors in the store | `ls -land /nix/store` should be `1775 0 <nixbld gid>`. It's created by [`nix-store.conf`](../files/system/usr/lib/tmpfiles.d/nix-store.conf); `sudo systemd-tmpfiles --create --prefix=/nix` re-applies it |
| SELinux denials mentioning the store | store paths should be `default_t`, the same as on an ordinary Fedora install. Check with `ls -Zd /nix/store`; the equivalency that makes that work is set up by [`nix-store.sh`](../files/scripts/nix-store.sh) and lives in `/etc/selinux/targeted/contexts/files/file_contexts.subs` |
| the KDE panel, widgets or wallpaper from `nix-config` never appear, but the terminal/locale keys did | plasma-manager applies those with `qdbus`, which Fedora only ships as `qdbus-qt6`, so the login scripts die with "command not found" — silently, and they retry forever. [`qdbus-compat.sh`](../files/scripts/qdbus-compat.sh) links it. If `command -v qdbus` is empty, your image predates that: `ujust update && systemctl reboot`. To see it for yourself, run `~/.local/share/plasma-manager/run_all.sh` by hand |
| "Inotify Watch Capacity Low" notification | see [below](#when-inotify-runs-out-of-watches) |
| `ujust create-flake`: "`~/nix-config` not found" | the templates live in that repo: `ujust setup-home-manager` first |
| a template you just edited in `~/nix-config` isn't what `create-flake` writes | Nix only sees *committed* files in a git checkout, so commit it (or `git add` it) and re-run |
| a project's dev shell doesn't activate on `cd` | `direnv allow` in the directory, and check `.envrc` exists. `direnv status` says which RC file it found and whether it's allowed |
| `/var` is filling up | that's the Nix store at `/var/lib/nix`. Home Manager collects it weekly (`systemctl --user list-timers nix-gc.timer`); `nix store gc` does it now |
| edits to `~/.zshrc` keep vanishing | expected — Home Manager owns that file now. Edit `home/home.nix` and switch |
| new shell has no prompt/aliases | your login shell is still bash: `ujust set-default-shell` |
| git says "please tell me who you are" | `~/.config/git/identity` is missing: `ujust set-git-identity <username>` |
| `git commit` fails: "secret key not available" | the signing key in your identity file isn't in this keyring — `gpg --import` your backup, then re-run `set-git-identity` |
| Flatpaks missing after a fresh install | `default-flatpaks` installs on first boot, not at build time; give it a few minutes |
| first boot still asks for language/keyboard/timezone | the image is older than [`system-defaults.sh`](../files/scripts/system-defaults.sh), or one of `/etc/locale.conf`, `/etc/vconsole.conf`, `/etc/localtime` is missing — `systemd-firstboot` prompts for exactly the ones that aren't already set |
| want a different locale/layout/timezone on new installs | edit the three variables at the top of [`system-defaults.sh`](../files/scripts/system-defaults.sh) and push. On a machine that's already installed, use System Settings or `localectl`/`timedatectl` — `/etc` is a 3-way merge, so your local value wins over the image's |
| image update didn't take | `rpm-ostree status` — an update is *staged*, it applies on reboot |
| a rolled-back image still has broken tools | the Nix store lives outside the image, so `rpm-ostree rollback` doesn't touch it; use `home-manager generations` |

## Back up /home

Nothing in the image, Home Manager or a project flake is backed up, and doesn't need to be: all three can be rebuilt from git. What can't is `/home`. **Pika Backup** is installed for that: open it from the app menu, create a backup, and turn on *Schedule*. It uses [Borg](https://www.borgbackup.org/), so backups are deduplicated, compressed and encrypted, and after the first one each run only sends what changed.

Where to back up to:

- **a NAS, over SSH**: the best option. Choose *Remote Location* and enter `ssh://user@nas/./backups/<hostname>`. The NAS needs SSH and the `borg` binary (many can run it, some only through a community package; check yours before buying for this). Set up an SSH key first (`ssh-copy-id user@nas`), so scheduled runs don't ask for a password.
- **a NAS share mounted over SMB/NFS**: works if the NAS can't run `borg`. Slower, and a dropped mount fails the run.
- **a USB disk**: fine in the meantime. The backup runs when the disk is plugged in.

Keep the encryption password in Bitwarden: without it the backup can't be read, and the only other copy is in this machine's keyring, which is exactly what you lose when you need the backup. Now and then, restore a single file (*Archives → Browse*) to check the backup is actually usable.

## When inotify runs out of watches

KDE's `kde-inotify-survey` watches the watchers and notifies you as either limit nears exhaustion: *"Inotify Watch Capacity Low"*, or *"Inotify Instance Capacity Low"* for the other one. Both limits are **per user, across every process**, which is why one greedy program starves the rest of the desktop — a file manager stops noticing new files, a language server stops reloading, `home-manager switch` looks fine and the editor doesn't.

What they are set to:

```bash
sysctl fs.inotify.max_user_watches fs.inotify.max_user_instances
```

The image raises those in [`90-inotify.conf`](../files/system/usr/lib/sysctl.d/90-inotify.conf) (524288 watches, 1024 instances). Without it you get the kernel defaults: 128 instances, and a watch limit derived from RAM — 1% of memory at ~1 KB per watch, clamped to `[8192, 1048576]` — so it is not a number to assume, only to read. The notification's own "increase the limit" button writes `/proc/sys` directly, so that lasts until the next reboot; the drop-in is the same fix, declared.

Raising the ceiling is the second thing to do, though. First find out who is holding 100k watches, because it is usually one process and usually a mistake:

```bash
for fd in /proc/[0-9]*/fdinfo/*; do
    c=$(grep -c '^inotify ' "$fd" 2>/dev/null) || continue
    [ "$c" -gt 0 ] && echo "$c $(cat /proc/"$(echo "$fd" | cut -d/ -f3)"/comm 2>/dev/null)"
done | awk '{a[$2]+=$1} END {for (k in a) printf "%8d  %s\n", a[k], k}' | sort -rn | head
```

The usual suspects, in order: `code` recursively watching a `node_modules` or a `.direnv` tree (exclude them in `files.watcherExclude`), `baloo_file` indexing all of `$HOME` (`balooctl6 suspend`, or turn off indexing in System Settings), and anything syncing a large directory.
