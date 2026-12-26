# workstation setup

Unified configuration for my machines: packages, dotfiles, macOS settings, runtimes — orchestrated idempotently and cross-OS.

**Public**: this repo contains no secrets (passwords/tokens injected from Dashlane at apply time). Claude config lives in a separate **private** repo (`claude-config`).

## Stack

| Layer | Tool | Role |
| ------ | ----- | ---- |
| Orchestration / bootstrap | **Ansible** | xcode, brew, mise, SSH keys, macOS defaults, dock |
| macOS packages | **Brewfile** | CLI, GUI casks, fonts, MAS |
| node/go/python/bun runtimes | **mise** | per-project versions (`.mise.toml`/`.nvmrc`) |
| rust runtime | **rustup** | per-project toolchains (`rust-toolchain.toml`) |
| Public dotfiles | **chezmoi** | `~/.zshrc`, `~/.config/*`, per-host templates |
| Claude config (private) | **manual git** | `claude-config` repo cloned to `~/.claude` |
| Secrets | **Dashlane** (`dcli`) | injected at chezmoi apply time |

## Getting started (fresh Mac)

```bash
curl -fsSL https://raw.githubusercontent.com/jrobic/workstation-setup/main/bootstrap.sh | bash
```

The script: Xcode CLT → Homebrew → ansible+git → clone this repo → `ansible-playbook`.

## Linux (dotfiles only)

Ansible does not set up Linux from this repo yet, but the dotfiles apply there: a headless machine with `zsh`, `git` and `chezmoi`, no Dashlane. `chezmoi` installs no tool and does not change the login shell.

```bash
chezmoi init jrobic/workstation-setup
chezmoi apply
```

`apply` writes four dotfiles. It overwrites without asking the ones that were there before it.

`~/.zshrc`, `~/.zshenv` and `~/.aliases` are the macOS ones without what only exists there: Homebrew and its LLVM, LM Studio, `claudex`, `claude-demo`, and the aliases for Finder, the trash, `.DS_Store`, `ipconfig` and the route to the Mac mini. `~/.zshenv` puts `~/.local/bin`, `~/.cargo/bin`, `~/.bun/bin` and the mise shims on `PATH`, for non-interactive shells too.

Expected tools, in one of those directories or installed system-wide: `oh-my-posh`, `eza`, `bat`, `fzf` (0.48 or later), `zoxide`, `direnv`, `nvim` and `mise`. A missing one leaves its alias or hook out, with no error. Ubuntu's `bat` package installs `batcat`: link it as `bat`. Some functions need `lsof` (`killport`), `wakeonlan` (`wakenas`, `wake-mini`) or `ffmpeg` (`convert-video`).

`zinit` and its plugins are downloaded by the first interactive shell, which needs the network, `git` and `curl`. Without network the shell still opens, without plugins, and the next one tries again.

The prompt theme is not copied: `~/.zshrc` reads `home/dot_config/ohmyposh/zen.toml` in the checkout, so it follows `git pull`. If the checkout moves, run `chezmoi init` (with `--source <checkout>`) and `apply` again.

`~/.gitconfig`:

- same aliases and settings as on macOS, without the Keychain helper and `diff-so-fancy`;
- `github.com` and `gist.github.com` authenticate through `gh` (run `gh auth login` once). The file already holds what `gh auth setup-git` writes, so running it leaves no diff as long as `gh` is at the same path. If `gh` was installed after the last `apply`, apply again to record its path. This does not hold when `gh` is reached through a shim script: `setup-git` then records the binary behind it, and `chezmoi` reports a diff;
- `vim`, `nvim` (diff and merge tool) and `hexdump` are named only if they are on `PATH` during `apply`.

If one of these four files was edited since the last `apply`, by hand or by an installer, `apply` asks before overwriting it. Without a terminal, `chezmoi apply --force` goes through and loses those edits.

On a machine that was already set up, run `chezmoi init` once (with `--source <checkout>` if the checkout is not `~/code/workstation-setup`): it regenerates chezmoi's config and ends the `config file template has changed` warning.

Not written: anything under `~/.config` other than `chezmoi`'s own settings. That leaves out neofetch, qmd (iCloud path) and the global mise `config.toml` (its `latest` versions would compete with the ones the machine is provisioned with). `chezmoi` does not delete copies left by an earlier `apply`.

## Common usage

```bash
just sync      # apply state (ansible + chezmoi apply)
just update    # update packages, runtimes, dotfiles, Claude config
just diff      # preview chezmoi changes
just brew      # brew bundle
```

## Structure

```
ansible/        orchestration (inventory, site.yml, roles)
brew/           Brewfile (+ per-host overlay)
home/           chezmoi source (public dotfiles) — see .chezmoiroot
docs/           runbooks (populate.md, signing.md)
bootstrap.sh    fresh machine bootstrap
Justfile        shortcuts (bootstrap/sync/update)
```

## Runbooks (`docs/`)

- [docs/populate.md](docs/populate.md) — migrate dotfiles into chezmoi progressively (nothing is deleted).
- [docs/signing.md](docs/signing.md) — per-machine GPG signing keys + GitHub/GitLab upload.

## Prerequisites (first machine)

- **Dashlane** account + `dcli` (Dashlane CLI, installed via the `dashlane/tap` Homebrew tap).
- Workstation secrets in Dashlane use the **`ws_`** prefix (e.g. `ws_gitlab-pat`).
- **GitLab PAT** in Dashlane under the name `ws_gitlab-pat` (scopes `api` + `write_repository`).
- GitHub auth is via OAuth device flow (`gh auth login`), no PAT needed.

## Secret scanning

This repo is public, so secrets are kept out by three layers:

- **Pre-commit** — `lefthook` runs `gitleaks` on staged changes (blocks the commit).
- **CI** — a GitHub Action scans every push/PR server-side (can't be skipped with `--no-verify`).
- **On demand** — `just scan` audits git history + working tree.

## Hosts

| Host | Status |
| ---- | ------ |
| `mbp` (MacBook Pro) | active |
| `mini` (Mac mini) | planned |
| `pc-rtx` (Linux, RTX 5090) | **stub** (future) |
| `nas-vm` (dev VM) | **stub** (future) |

## Docs

Design and decisions: Obsidian vault → **Workstation** domain (`Workstation — Architecture repos`, `Migration Nix — Cible & Plan`).
