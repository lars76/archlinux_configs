# archlinux_configs

Portable, framework-free configs for **zsh**, **kitty**, **vim**, **git**, and
**lazygit** — working on both Arch Linux and macOS. Install each **globally**
where the OS allows, per-user otherwise.

```sh
git clone https://github.com/lars76/archlinux_configs.git
cd archlinux_configs
```

Global = every user on the machine inherits it with no personal dotfile.
System files are read *before* the per-user ones, so a user can still override
(or opt out entirely with `unsetopt GLOBAL_RCS` in their `~/.zshenv`).

## Dependencies

All optional — detected at runtime; the config works without them.

| Tool | Enables | macOS | Arch |
| --- | --- | --- | --- |
| JetBrains Mono | kitty font | `brew install --cask font-jetbrains-mono` | `yay -S ttf-jetbrains-mono` |
| vivid | catppuccin `ls`/completion colours¹ | `brew install vivid` | `yay -S vivid` |
| zsh-autosuggestions | inline suggestions | `brew install zsh-autosuggestions` | `yay -S zsh-autosuggestions` |
| zsh-syntax-highlighting | syntax colours | `brew install zsh-syntax-highlighting` | `yay -S zsh-syntax-highlighting` |
| zsh-history-substring-search | ↑/↓ substring search | `brew install zsh-history-substring-search` | `yay -S zsh-history-substring-search` |
| atuin | `Ctrl+R` history search² (dates, dirs, exit codes) | `brew install atuin` | `yay -S atuin` |
| eza | better `ls` | `brew install eza` | `yay -S eza` |
| bat | better `cat` | `brew install bat` | `yay -S bat` |
| ripgrep | `rg`, vim `:Rg` | `brew install ripgrep` | `yay -S ripgrep` |
| fzf | fuzzy history/files | `brew install fzf` | `yay -S fzf` |
| fd | faster `find`; also the file/dir source for fzf⁵ | `brew install fd` | `yay -S fd` |
| zoxide | smart `cd` | `brew install zoxide` | `yay -S zoxide` |
| direnv | per-directory envs | `brew install direnv` | `yay -S direnv` |
| uv | Python + completions | `brew install uv` | `yay -S uv` |
| fastfetch | welcome screen | `brew install fastfetch` | `yay -S fastfetch` |
| git-delta | syntax-highlighted diffs³, shared by git and lazygit | `brew install git-delta` | `yay -S git-delta` |
| lazygit | terminal git UI⁴ | `brew install lazygit` | `yay -S lazygit` |
| basedpyright | Python type errors for Claude Code | `uv tool install basedpyright` | `uv tool install basedpyright` |

¹ Catppuccin colours need a **true-colour** terminal (kitty ✓; Terminal.app → ANSI). vim also needs `curl` + network for its first-launch plugin bootstrap.
² atuin is optional; for the matching Catppuccin theme run the one-time setup below.
³ delta follows the same rule via its default `true-color = auto`: 24-bit in kitty, 256-colour elsewhere. Without it git falls back to its own plain diff, so nothing breaks.
⁴ **0.66.0 or newer**, with delta 0.20.0 or newer, see the lazygit section.
⁵ Sets `FZF_DEFAULT_COMMAND` / `FZF_CTRL_T_COMMAND` / `FZF_ALT_C_COMMAND`, so fzf lists what `.gitignore` keeps and skips `.venv`, `node_modules` and friends (in one ML repo here: 71,262 entries down to 137). Note fd hides ignored files by default, so `fd -I` is what finds them again.

Everything at once:

```sh
# macOS
brew install vivid eza bat ripgrep fzf fd zoxide direnv uv fastfetch atuin zsh-autosuggestions zsh-syntax-highlighting zsh-history-substring-search git-delta lazygit && brew install --cask font-jetbrains-mono
# Arch
yay -S vivid eza bat ripgrep fzf fd zoxide direnv uv fastfetch atuin zsh-autosuggestions zsh-syntax-highlighting zsh-history-substring-search git-delta lazygit ttf-jetbrains-mono
```

## zsh — `zshrc`

Single-file interactive config: OS detection, a fast prompt with an
outcome/duration/CPU footer, tuned history + completion caching, and integrations
(fzf, zoxide, direnv, uv, …) that activate **only if the tool is installed**.

| Target | Command |
| --- | --- |
| **Arch — global** (recommended) | `sudo cp zshrc /etc/zsh/zshrc && rm -f ~/.zshrc` |
| **macOS — global** (see caveat) | `sudo cp zshrc /etc/zshrc && rm -f ~/.zshrc` |
| **Per-user** (any OS, or override) | `cp zshrc ~/.zshrc` |

- **Secrets and machine-specific settings** go in `~/.zshrc.local` — sourced
  automatically, per user, never committed (e.g. `export HF_TOKEN=…`, extra
  `PATH`, `umask`).
- **macOS caveat:** a *major* macOS upgrade rewrites `/etc/zshrc`, wiping the
  global copy. Fine if you rarely upgrade; otherwise prefer the per-user install.
- **Colour scheme:** Catppuccin Mocha — syntax highlighting, autosuggestions, the
  completion menu, and (with `vivid`) file colours, matching kitty + vim. Applied
  only on true-colour terminals; others fall back to plain ANSI.
- **`bat` (aliased to `cat`) is themed separately** via `BAT_THEME`, set
  unconditionally rather than inside that true-colour guard. bat ships the
  Catppuccin themes itself and picks 24-bit or 256-colour based on the terminal,
  so guarding it would leave non-true-colour terminals on bat's default Monokai,
  which is the clash the setting exists to remove. Same reasoning as delta's
  default `true-color = auto`.
- **Fuzzy find:** if `fzf` is installed, **`Ctrl+F`** picks a file into the
  command line and **`Alt+C`** jumps to a directory; with `fd` installed both
  list what `.gitignore` keeps, instead of every build artefact. `Ctrl+F` rather
  than fzf's usual `Ctrl+T` because kitty binds that to `new_tab`; `Ctrl+F` is
  free, and matches "find" in a browser. fzf is initialised **before** atuin so
  atuin keeps `Ctrl+R`.
- **History search:** if `atuin` is installed, **`Ctrl+R`** opens a SQLite-backed
  search UI showing each command's time, directory and exit code; it also feeds the
  inline autosuggestion. A single `↑` stays on the built-in prefix search, since
  the last command is usually the one you want; pressing `↑` **twice in a row**
  opens the same atuin UI, seeded with whatever you had typed before the first
  press. Guarded — no atuin, no change. One-time setup for the matching theme:
  ```sh
  mkdir -p ~/.config/atuin/themes && curl -fsSL https://raw.githubusercontent.com/catppuccin/atuin/main/themes/mocha/catppuccin-mocha-mauve.toml -o ~/.config/atuin/themes/catppuccin-mocha-mauve.toml && { grep -qxF '[theme]' ~/.config/atuin/config.toml 2>/dev/null || printf '\n[theme]\nname = "catppuccin-mocha-mauve"\n' >> ~/.config/atuin/config.toml; } && atuin import auto
  ```
- **Tools it detects and lights up** are listed under [Dependencies](#dependencies).

### Shared Homebrew on a multi-admin Mac

Homebrew officially supports only **single-user** installs. If two admin accounts
share one `/opt/homebrew`, the common (unofficial) workaround is to make the
prefix group-writable and have every user create files group-writable:

- Put `umask 002` in **each** account's `~/.zshrc.local` (new files become
  group-writable; this config sources that file automatically).
- One-time, fix the existing files:
  ```sh
  sudo chgrp -R admin /opt/homebrew
  sudo chmod -R g+rwX /opt/homebrew
  sudo find /opt/homebrew -type d -exec chmod g+s {} +   # new files inherit the group
  ```

Caveats: this is unsupported (a `brew` update or `brew doctor` may re-flag
permissions), and `admin` covers every admin user — a dedicated `brew` group is
tighter. The fully supported alternative is a **separate per-user Homebrew** per
account.

## kitty — `kitty.conf`

| Target | Command |
| --- | --- |
| **Global** (Linux & macOS) | `sudo mkdir -p /etc/xdg/kitty && sudo cp kitty.conf /etc/xdg/kitty/kitty.conf` |
| **Per-user** | `mkdir -p ~/.config/kitty && cp kitty.conf ~/.config/kitty/kitty.conf` |

Requires the **JetBrains Mono** font.

## git — `gitconfig`

Diff styling, display defaults and one speed setting. Global on both OSes:
`/etc/gitconfig` is git's system config, read before every per-user file.

| Target | Command |
| --- | --- |
| **Global** (Linux & macOS) | `sudo cp gitconfig /etc/gitconfig` |
| **Per-user** (any OS, or override) | `cp gitconfig ~/.config/git/config` |

Homebrew git reads `/opt/homebrew/etc/gitconfig` instead of `/etc/gitconfig`.
Point it at the global file once with
`git config -f /opt/homebrew/etc/gitconfig include.path /etc/gitconfig`.

- **Identity is deliberately absent.** git reads `/etc/gitconfig`, then
  `~/.config/git/config`, then `~/.gitconfig`, then the repo's `.git/config`,
  each overriding the last. Only styling is global, so `user.name` and
  `user.email` stay per-user or per-repo and **multiple identities keep
  working**. To automate the split, `includeIf "hasconfig:remote.*.url:…"`
  (git 2.36+) selects an identity file by remote URL, which suits repos that
  are not grouped into per-client directories. It does not apply before a
  remote exists, so a fresh `git init` still uses the default identity.
- **[delta](https://github.com/dandavison/delta) is the pager**, with the
  Catppuccin Mocha palette vendored inline as a `[delta "catppuccin-mocha"]`
  feature rather than pulled from an include, so the file stays self-contained.
  The syntax theme ships inside delta 0.19+; no separate `bat` theme is needed.
  lazygit reuses the same binary and the same colours.
- **`[safe] directory = /opt/homebrew` is carried over**, not added here.
  Homebrew writes it for the shared multi-admin setup below, and a global
  install overwrites the file, so it is kept in-tree to survive the copy.
  Harmless (and meaningless) on Arch.
- **`core.untrackedCache`** lets `git status` skip directories whose contents
  have not changed since the last scan. fsmonitor stays at git's default, off,
  so no file-watching daemon runs per repo.
- **No background jobs.** `fetch.writeCommitGraph` refreshes the commit-graph
  during fetches you already asked for. Prefer it to `git maintenance start`,
  which schedules hourly network prefetches and daily repacks through launchd
  or cron: unwanted on a laptop. To build the graph once by hand, run
  `git commit-graph write --reachable` (on a 157k-commit repo: 1.6s to write,
  `git log --graph` then drops from 0.735s to 0.043s).

## lazygit — `lazygit.yml`

Catppuccin theme matching kitty, and delta wired in as the diff renderer.

| Target | Command |
| --- | --- |
| **Global** (Linux & macOS) | `sudo mkdir -p /etc/xdg/lazygit && sudo cp lazygit.yml /etc/xdg/lazygit/config.yml` |
| **Per-user** (macOS) | `mkdir -p ~/Library/Application\ Support/lazygit && cp lazygit.yml ~/Library/Application\ Support/lazygit/config.yml` |
| **Per-user** (Linux) | `mkdir -p ~/.config/lazygit && cp lazygit.yml ~/.config/lazygit/config.yml` |

- **lazygit has no system-wide config path**, so the global install is not
  native: `zshrc` exports `LG_CONFIG_FILE=/etc/xdg/lazygit/config.yml` and
  appends the per-user file when one exists (comma-separated paths are merged
  in order, later files winning). The export is conditional because a listed
  path that does **not** exist makes lazygit exit rather than skip it.
- **Requires lazygit 0.66.0 or newer.** 0.66.0 moved `authorColors` under
  `gui.theme`. 0.64.0 renamed the custom pager
  config (`git.pagers` became `git.diffRenderers`, `pager` became `command`, an
  empty entry became `type: rawGit`). Older versions do not understand the new
  keys, and lazygit ignores unknown keys **silently**, so an old binary shows a
  themed but delta-less UI instead of an error. Staging single lines inside
  the delta view needs delta 0.20.0 or newer.
- **A future schema change will stop lazygit from starting** until you re-run
  the install. lazygit migrates an outdated config in place, and `/etc` is
  root-owned, so the write-back fails and it aborts with a permission error.
  Re-copying the updated file from this repo is the fix. Keeping the config in
  `/etc` is the deliberate trade: migrations become an explicit repo update
  instead of a silent rewrite that drifts from version control.
- **`|` cycles the diff renderers:** delta, delta side-by-side, `--color-words`,
  then raw git. Line numbers are clickable and open your editor at that line.
  delta's `--navigate` does not work inside lazygit.
- **No update check.** `update.method: never`, since brew or yay updates it.
- **Icons stay off.** `nerdFontsVersion` is empty because the kitty config ships
  plain JetBrains Mono, not the Nerd Font build; enabling them renders tofu.

## vim — `vimrc`

| Target | Command |
| --- | --- |
| **Linux — global** | `sudo cp vimrc /etc/vimrc` (confirm the path with `vim --version \| grep vimrc`) |
| **Per-user** (required on macOS) | `cp vimrc ~/.vimrc` |

macOS can't do global vim: Apple's `vim` reads a SIP-protected, read-only system
`vimrc` and ignores `/etc/vimrc`, so use the per-user install there.

Plugins auto-install on first launch via
[vim-plug](https://github.com/junegunn/vim-plug) into `~/.vim` (per user; needs
`curl` + network). Fuzzy-find (`<leader>ff` / `fb` / `fg`) needs `fzf` +
`ripgrep`.

## SSH — `ssh_config`

Per-user only — appends `Host` aliases (`ssh laptop`, `ssh mac`, `ssh phone`)
instead of memorizing IPs, which drift on most routers.

| Target | Command |
| --- | --- |
| **Per-user** | `cat ssh_config >> ~/.ssh/config` |

- Addressed by **hostname**, not IP — most routers auto-register each
  device's DHCP hostname in local DNS, so `YOUR-DEVICE.lan` stays valid even
  as the IP changes. Confirm with `ping YOUR-DEVICE.lan` first.
- Requires key-based auth already set up: create a key with
  `ssh-keygen -t ed25519` and copy each device's public key into the other's
  `~/.ssh/authorized_keys` beforehand.
- The `Host *` block loads a key into ssh-agent on first use and, on macOS,
  keeps its passphrase in the keychain. `IgnoreUnknown` keeps Linux ssh from
  rejecting the Apple-only `UseKeychain`.
- **macOS:** sshd is installed but off by default — turn it on with
  `sudo systemsetup -setremotelogin on`, or System Settings → General →
  Sharing → Remote Login.
- **Android:** install Termux from
  [GitHub](https://github.com/termux/termux-app/releases/latest) or F-Droid
  (same signing key either way — needed if you ever add official plugins
  like Termux:Boot). Then:
  ```sh
  pkg install openssh termux-services
  passwd            # sets a login password, needed once to copy in a key
  sv-enable sshd    # runit brings sshd up, port 8022
  ```
  `sv-enable` means `sshd` restarts automatically every time Termux is
  opened — the runit supervisor starts every enabled service on session
  start, so there's no `sshd` command to remember. It won't survive Android
  never opening the app at all; that needs the separate Termux:Boot plugin,
  not covered here.

## Claude Code — `claude/`

Per-user only; everything lives under `~/.claude`, identically on Arch and macOS.
Run this once per account:

```sh
mkdir -p ~/.claude/themes
cp claude/statusline.sh ~/.claude/
chmod +x ~/.claude/statusline.sh
cp claude/themes/catppuccin-mocha.json ~/.claude/themes/
cp claude/CLAUDE.md ~/.claude/CLAUDE.md
sed "s|__HOME__|$HOME|g" claude/settings.json > ~/.claude/settings.json
```

There is a machine-wide managed path (`/etc/claude-code/` on Linux,
`/Library/Application Support/ClaudeCode/` on macOS) that would cover every
account from one root-owned copy. It is not used here: every other file above is
per-account anyway, so a second account already runs this block and `CLAUDE.md` is
one more line in it. Managed policy would buy nothing and cost `sudo`, an OS
branch, and Claude no longer being able to edit its own instructions.

`settings.json` carries preferences only: fallback models, thinking, permission
mode, the theme, the renderer, the editor mode, auto memory off, the two LSP
plugins, git attribution and the status line. Model and effort level are left at
Claude Code's defaults, which on this plan is Opus 5.5 at medium effort. Its
allow list is one entry, `WebFetch`. The `__HOME__` placeholder is the one path
that has to be rewritten at install time, hence the `sed`.

`autoMemoryEnabled: false` turns off the notes Claude writes itself under
`~/.claude/projects/<repo>/memory/`. Off because those notes are specific factual
claims about code that age badly and get trusted anyway; the durable preferences
worth keeping live in `CLAUDE.md` instead, where they are version-controlled.
Measured cost of the memory preamble on 2.1.220 is 684 tokens, not the 11 to 16k
an open bug report claims, so this is a decision about stale facts rather than
about tokens.

- **`CLAUDE.md`** is sixteen lines of standing instructions, loaded at the start
  of every session in every repository. It says not to silence linters with
  suppression directives, not to add a private one-line helper that could be
  inlined, to target Python 3.13 or newer unless a project's `requires-python`
  says otherwise, to avoid em-dashes and emoji, and to ask before creating a
  branch. It also says to answer a question without editing, to keep cleanups to
  removals, to test a claim before making it, and to write short plain prose.
  For work it says to take a task's obvious next steps without asking, to
  propose new files or options first, to run the real program before saying
  done, to run long jobs in the background, and to edit code through Edit and
  Write so the type checker sees it.
  Keep it short: the file is loaded in full on every request, and a long one gets
  ignored in the middle.

- **`statusline.sh`** prints the status line Claude Code shows under the prompt:
  working directory, context usage with the active model, and the 5-hour,
  weekly and per-model weekly limits. Each limit row has a bar, its reset time,
  and `ends`: the percentage the pace so far lands on at reset. After ten minutes
  of history the 5-hour row adds `recent`, the same projection from the last 30
  minutes only. Two rows appear only when they matter. `Extra` shows paid extra
  usage once it starts or once a limit reaches 100%. `Cache` shows that the prompt
  cache is cold and how many tokens the next message will re-cache. Bar width
  follows `$COLUMNS`, up to 40 cells, and keeps the four-column margin Claude
  Code needs to avoid cutting the line.

  Colour marks two facts that are allowed to disagree. The percentage carries
  headroom: plain under 80%, peach under 95%, red above. `ends` and `recent`
  carry pace: plain under 80%, peach to 120%, red beyond. Nothing is coloured for
  being healthy, and the bar is never coloured. Palette is Catppuccin Mocha under
  truecolor, falling back to the ANSI 16 elsewhere.

  Written in zsh. `jq` is required (`yay -S jq` / `brew install jq`) and `curl`
  optional. Times come from zsh's own `strftime` builtin, so the same file runs
  on Arch and macOS. It forks `jq` once per refresh, about 11 ms in total.

  Three sources report the same account-wide limits, and the largest fresh
  reading of a live window wins, since usage only rises inside a window. Stdin
  carries the 5-hour and weekly windows from the first API response of a session
  on. `https://api.anthropic.com/api/oauth/usage` is polled into
  `~/.cache/claude-statusline/` and is the only source for the per-model caps and
  extra usage. Its `*_precise` fields are used, because the integer fields beside
  them are rounded up. Claude Code's own copy of that response in `~/.claude.json`
  is the fallback. A reading is dropped when its window has reset or when it is
  over an hour old.

  The poll is detached, so the line never waits on the network. It runs at most
  every five minutes, one at a time, and every thirty seconds while the network
  is down. After a refusal it waits for the server's `Retry-After`, five minutes
  without one and at most an hour, so it cannot get the shared token rate
  limited. The macOS keychain read gives up after 60 seconds.

  Three files are written. `stdin.json` beside the cache holds the last stdin
  reading, shared by the machine's sessions. `history5` holds the current 5-hour
  window for `recent`. Two JSON-lines logs in `~/.local/share/claude-statusline/`
  keep data for fitting a usage forecast later, one file per host and month.
  `polls-*.jsonl` gets every endpoint poll: the exact limits, the Fable share of
  the weekly limit and the credits used. `turns-*.jsonl` gets one line per
  request of each session: cost so far, token counts, model and the limits
  Claude Code was told. Neither holds prompt text.
- **`themes/catppuccin-mocha.json`** recolours Claude Code's own interface to
  match kitty and vim. A custom theme is a `base` preset plus a map of token
  overrides; unknown tokens and bad colour values are ignored, so a typo cannot
  break rendering. Claude Code watches `~/.claude/themes/` and reloads on change,
  though it needs one restart if the directory did not exist at startup. Two
  tokens matter beyond consistency: `warning` moves off the stock luminous
  yellow onto Catppuccin Peach, and `rate_limit_fill` / `rate_limit_empty` make
  the `/usage` meter agree with the status line, which draws the same data.

  The theme does **not** reach `statusline.sh` — Claude Code passes that script's
  ANSI through untouched — so the two files carry the same palette separately.
  Selecting a theme in `/theme` or `/config` writes to `~/.claude/settings.json`,
  which will then diverge from the committed copy until you re-install.
- **Plugins** (`basedpyright`, `clangd-lsp`) install themselves on first run,
  nothing to copy. `clangd-lsp` comes from Anthropic's built-in marketplace.
  `basedpyright` comes from the community `Piebald-AI/claude-code-lsps`
  marketplace, which `extraKnownMarketplaces` registers. basedpyright replaces
  Anthropic's `pyright-lsp` because it finds a project's `.venv` itself and reads
  `[tool.basedpyright]`, so Claude sees the same errors as a basedpyright CI
  check. Both need their server on the system: `uv tool install basedpyright`
  and `clangd`.
- **Not committed, deliberately:** `~/.claude/.credentials.json` (OAuth tokens)
  and `~/.claude.json` (machine state, MCP auth). Everything else under
  `~/.claude` — session transcripts, caches, plugin payloads, per-project
  memory — is machine-local and regenerable, as is
  `~/.cache/claude-statusline/`, which each machine refills on its own.
- **Machine-specific permission grants** accumulate in
  `~/.claude/settings.local.json`, which stays local, same idea as
  `~/.zshrc.local`. Promote a rule to the committed `settings.json` only when
  it is genuinely reusable across machines.

## Updating

A global copy is a snapshot, not a live link — after pulling, re-copy whatever
you installed globally (use the same paths you chose above):

```sh
git pull
sudo cp zshrc /etc/zshrc                       # macOS  (Arch: /etc/zsh/zshrc)
sudo cp kitty.conf /etc/xdg/kitty/kitty.conf   # if installed globally
sudo cp gitconfig /etc/gitconfig               # if installed globally
sudo cp lazygit.yml /etc/xdg/lazygit/config.yml   # required after a lazygit upgrade
cp claude/statusline.sh ~/.claude/                       # per-user, same snapshot rule
cp claude/themes/catppuccin-mocha.json ~/.claude/themes/
cp claude/CLAUDE.md ~/.claude/CLAUDE.md
sed "s|__HOME__|$HOME|g" claude/settings.json > ~/.claude/settings.json
```

When the vimrc changes its plugin list, run `vim +PlugClean! +PlugInstall +qa`
once per user to drop the old plugins and fetch the new ones.
