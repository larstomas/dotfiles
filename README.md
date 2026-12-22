# dotfiles

My Macs, managed with [chezmoi](https://www.chezmoi.io). Rebuilt from scratch 2026-09-07:
everything in here earned its place by being used (the decision list lives in my vault,
`chezmoi-stadning/`).

## The model

- **Every Mac gets the same configuration.** Files, macOS `defaults`, scripts, 1Password-backed
  templates, Syncthing setup — no per-machine branches.
- **Only the package set differs**, by two traits set at `chezmoi init`:
  - `personal` — asked once: *private Mac, or work Mac?* Private Macs get the `personal` lists,
    work Macs the `work` lists (k8s/cloud CLIs, dev runtimes, Slack …).
  - `bigDisk` — derived: system disk ≥ 400 GB. Gates Xcode.
- **Nothing is decided by hostname.** Anything tied to one named machine (always-on power
  settings, launchd jobs, display/audio apps for a specific desk) lives in the homelab repo
  under `hosts/<name>/`, not here.
- **macOS only.** Linux support was removed in the rebuild (history is in git before it).

## Layout

| Path | What |
|---|---|
| `home/.chezmoi.toml.tmpl` | the two traits + 1Password account email (prompted once) |
| `home/.chezmoidata/packages.yaml` | what to install: `base` (all Macs), `personal`, `work`, `bigDisk` |
| `home/.chezmoidata/archived.yaml` | everything ever dropped — history only, installs nothing |
| `home/.chezmoiscripts/` | bootstrap, in order: Touch ID for sudo → Homebrew + packages → 1Password CLI → macOS defaults → Syncthing → cleanup |
| `home/private_dot_config/homelab/`, `kuma/`, `uptimerobot/`, `healthchecks/`, `syncthing/` | machine-local secrets for the homelab scripts, rendered from 1Password (Secure Notes `op://homelab/homelab-<fil>/text`; `syncthing/mattis.apikey` from the mattis Syncthing item in the `homelab` vault, field `API-key`; every op:// reference points at `homelab` so the autonomy service account can render them, 2026-10-07) — the hub REST key for `~/Sync/.local/bin/syncthing-api.sh` |
| `home/private_dot_config/{btop,htop,git}/` | plain tool configs, identical on every Mac (btop/htop rewrite their file on exit — `chezmoi re-add` after changing settings in the UI) |
| `home/private_dot_config/cspell/` | one symlink: `dict` → `~/Sync/AppSettings/cSpell/` (the four cspell word lists — personal, tech, Swedish, customer names; private and synced, not in this repo). VS Code's `cSpell.customDictionaries` points at `~/.config/cspell/dict/…` on every machine (Settings Sync carries the setting; the Linux workstation's own chezmoi repo puts real files at the same path) |
| `home/.chezmoiscripts/run_onchange_before_macos-config.zsh` | macOS defaults, plus the settings that need sudo (best-effort, guarded, re-run only when the script changes): startup chime off, application firewall on, ssh keys-only (`/etc/ssh/sshd_config.d/200-hardening.conf`, validated with `sshd -t`), legacy VNC password off. Decisions in `Valvet/03-projekt/aktiva/claude-over-macarna/{brandvagg,ssh-vnc-hardning}.md` |
| `home/.chezmoiscripts/run_onchange_after_ghostty-terminfo.sh.tmpl` | Ghostty's `xterm-ghostty` terminfo entry into `~/.terminfo` on every Mac, so ssh from Ghostty on another Mac finds its terminal (tmux over ssh) |
| `home/private_dot_ssh/config` | one line: `Include ~/Sync/.config/ssh/*` — the host inventory is private and synced, not in this repo |
| `home/private_dot_ssh/private_authorized_keys` | Tomas's public key → every Mac accepts key login (the private key lives in the 1Password ssh agent); together with the sshd hardening above, ssh is keys-only. Second line `herdr@rasmus`: the agentless key Herdr on rasmus uses for its standing connection to lillebror (private key only on rasmus; why and how in `~/Sync/.config/ssh/homelab`) |
| `home/dot_claude/`, `home/symlink_dot_agents.tmpl` | Claude Code: everything durable is a symlink into `~/Sync` (*live*, see `CONTEXT.md`): `settings.json`, `statusline-command.sh` and `hooks/tmux-window-name.sh` point at `~/Sync/.config/claude/` (since 2026-10-28; `/model` and `/config` write straight into the shared file, no `re-add`), `CLAUDE.md`, `skills` (via `~/.agents`) and the memory dirs for `~/Sync`, this repo and the homelab repo. Everything else under `~/.claude` is ignored via `.chezmoiignore` |
| `home/dot_local/bin/executable_mac-maint` | maintenance: zinit, `brew update/upgrade`, `brew upgrade --cask --greedy`, `mas upgrade` (all but Xcode), cleanup. Checks sudo before anything changes, that every cask's app survived, and restarts Tailscale if an upgrade stopped it. `--all` runs every Mac in the host list, `report`/`history` read the per-step history; `--help` has the paths |
| `tests/macos/` | Tart VM harness for a true fresh-machine test of `install.sh` (optional) |

## Fresh Mac

```sh
sh -c "$(curl -fsLS https://raw.githubusercontent.com/larstomas/dotfiles/main/install.sh)"
```

`install.sh` installs the Xcode Command Line Tools (git), a throwaway chezmoi, then runs
`chezmoi init --apply`. You will be asked for the 1Password account email and whether the Mac
is private; then sudo once (Touch ID from then on); then 1Password must be signed in with
*Settings → Developer → Integrate with 1Password CLI* for the `op://` templates. The log is
`~/.local/state/chezmoi/install-<timestamp>.log`. Sign in to the App Store first so `mas` can
install the App Store apps.

**Existing machine:** if there is already a `chezmoi.toml` from before the rebuild, its
`personal` value is kept — `promptBoolOnce` never re-asks, and `--promptBool` cannot override
a value that is already in the config (it is also keyed on the prompt text, not the variable
name). To re-answer, drop the line and re-run init:

```sh
sed -i '' '/personal/d' ~/.config/chezmoi/chezmoi.toml
chezmoi init --promptBool "Private Mac, not a work Mac=false"   # or =true
```

## Day to day

- `chezmoi status` / `chezmoi diff` / `chezmoi apply` (alias `cs` = status).
- Change what gets installed: edit `packages.yaml`, move dropped entries to `archived.yaml`,
  `chezmoi apply` (the Homebrew script re-runs when its rendered content changes).
- `mac-maint` for upgrades. Homebrew never upgrades during `chezmoi apply`.

## Secret scanning (pre-commit hook)

A `gitleaks` hook in `.githooks/pre-commit` blocks commits that introduce secrets. The hook
path is local git config and is not cloned — enable it once per machine:

```sh
git config core.hooksPath .githooks
```

## Decommissioning a Mac

Deactivate licences: Alfred, Keyboard Maestro, ScreenFlow if installed; sign out of the App
Store, iCloud, Messages, FaceTime, Music/TV, 1Password. Files worth keeping are in `~/Sync`
(Syncthing), not on the machine.
