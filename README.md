# dev-machine-setup

Personal Linux development machine setup.

The setup script has two profiles: **desktop** (the default) covers a
graphical machine including Kitty, fonts, and the coc-based Vim IDE setup.
**remote** (`--remote`) covers headless boxes such as servers and cloud
workspaces; see [Remote boxes](#remote-boxes).

This repo manages:

- Vim
- Zsh
- minimal Bash compatibility
- Kitty
- Git defaults
- EditorConfig, ESLint, and TypeScript home defaults
- shared coding-agent rules for Claude Code, Codex, and Gemini
- a `sync-agent-config` command for updating shared instructions and skills
  and distributing private context to selected machines over SSH
- a `bootstrap-worktree` script that makes a freshly created git worktree
  runnable, by copying the gitignored files the app needs from the main clone
  and installing the pinned tools and dependencies (deployed by the desktop
  profile; on remote boxes call it by its path in this repo)
- project-copyable templates
- the Literation Mono Nerd Font used for terminal/editor icons
- a Bash setup script for symlinking configs and bootstrapping user-space tools

The setup targets Arch-derived systems, including Manjaro, and Ubuntu.

## Safety Model

This repo is intended to be public-safe.

Tracked files must not contain real names, email addresses, tokens, or private
machine-specific values. Private overrides live in local files such as:

- `~/.zshrc.local`
- `~/.zshenv.local`
- `~/.bashrc.local`
- `~/.gitconfig.local`
- `~/.config/kitty/local.conf`
- `~/.vim/local.vim`

The setup script can create `~/.gitconfig.local` interactively. It can also
update `~/.npmrc` after asking first, because npm does not provide the same
clean include mechanism as Git.

## Requirements

Install system packages manually before running setup. The script prints the
current package list for the detected distro and profile and stops if
required tools are missing.

For the desktop profile, Arch / Manjaro:

```bash
sudo pacman -S --needed git bash vim zsh kitty ripgrep fzf bat lsd zoxide btop fontconfig openssh procps-ng curl ca-certificates zsh-autosuggestions nvm github-cli
```

Ubuntu:

```bash
sudo apt update
sudo apt install git bash vim zsh kitty ripgrep fzf bat lsd zoxide btop fontconfig openssh-client procps curl ca-certificates zsh-autosuggestions gh
```

Install `nvm` separately on Ubuntu before rerunning setup. On some Ubuntu
releases, the `bat` package exposes `batcat`; the shell config handles either
command.

Both profiles check for optional sync tools. For agent sync install
`openssh rsync jq` on Arch or `openssh-client rsync jq` on Ubuntu.
The receiver must already be reachable over SSH. A missing jq or malformed
Claude settings file reports a conflict and skips retention updates while
instruction and skill updates continue.

The remote profile requires only `git bash vim zsh curl ca-certificates`.
`ripgrep fzf bat lsd zoxide btop gh` are optional there. Setup runs without them,
and the shell config wires up the ones it uses when they are present. On remote
boxes `gh` may also come from mise; see [GitHub authentication](#github-authentication).

## Setup

```bash
git clone <repo-url> dev-machine-setup
cd dev-machine-setup
./scripts/setup            # desktop machine
./scripts/setup --remote   # headless box
```

The desktop setup:

1. checks required tools
2. initializes all plugin submodules
3. installs the Nerd Font into `~/.local/share/fonts/dev-machine-setup`
4. refreshes the font cache
5. symlinks managed configs
6. prompts for Git identity in `~/.gitconfig.local`
7. optionally prompts for npm author defaults in `~/.npmrc`
8. installs the latest Node via `nvm install node`
9. installs global npm packages
10. changes the default shell to Zsh

The script is intended to be rerunnable. Existing config files are not
overwritten silently: interactive runs ask before backing up and replacing a
file, and declining keeps the file and continues; non-interactive runs skip
it with a warning. Skipped files are reported at the end.

## GitHub authentication

The Git config authenticates GitHub over HTTPS (`github.com` and
`gist.github.com`) with the token from the GitHub CLI, so no SSH key or
personal access token is needed for HTTPS remotes. Log in once per machine:

```bash
gh auth login --hostname github.com --git-protocol https
```

Setup warns at the end when `gh` is not logged in. On boxes provisioned
without a login, exporting `GH_TOKEN` works too.

The credential helper replaces any other helper for these hosts. It runs
`/usr/bin/gh` (the Ubuntu and Arch/Manjaro packages) or, failing that, the mise
shim, but never `gh` from `PATH`: `PATH` can start with `./node_modules/.bin`,
and a repo must not be able to receive the token. Without either, Git falls
back to `GIT_ASKPASS` or a prompt. For a `gh` elsewhere, override the helper in
`~/.gitconfig.local`, starting with an empty `helper =` line. SSH remotes are
unaffected and keep using SSH keys.

## Remote boxes

`./scripts/setup --remote` deploys the Zsh, Git, EditorConfig, Vim, and
agent-rules configs, and skips everything tied to a graphical machine or to
this repo's Node tooling: Kitty, the Nerd Font, the home ESLint/TypeScript
defaults, the ox LSP wrappers, npm author defaults, and the Node/nvm step.
Node on a remote box is the box's own concern (version manager, system
package, or nothing).

Vim plugin submodules are initialized without `coc.nvim` and without the
`opt/` plugins, so Vim runs as a plain native-package setup. The coc mappings
load only when the coc.nvim checkout is present, so the same vimrc serves
both profiles.

The remote profile does not touch `~/.bashrc`, because remote boxes usually
provision it themselves (PATH entries, tool activation, tokens). Instead of
`chsh`, which prompts for a password and does not survive boxes rebuilt from
an image, it appends a guarded block to the login profile that hands
interactive logins over to zsh. Non-interactive SSH commands keep running
under the login shell.

zsh-autosuggestions is available as a repo submodule
(`config/zsh/plugins/zsh-autosuggestions`), so it needs no system package;
the Zsh config prefers a system installation when one exists.

Non-interactive remote runs are prompt-free and rerunnable: existing files
the repo does not manage are skipped with a warning and reported at the end.
Interactive runs prompt for the Git identity and before replacing an
existing file, which is the way to review and adopt skipped files.
Machine-specific initialization (for example activating a tool manager)
belongs in `~/.zshrc.local` or `~/.zshenv.local`.

## Layout

```text
assets/
  fonts/
config/
  agents/
  bash/
  editorconfig/
  eslint/
  git/
  kitty/
  typescript/
  vim/
  zsh/
scripts/
templates/
```

Deployable configs live under `config/`. Project-copyable defaults live under
`templates/`.

## Templates

Copy files from `templates/` into projects when useful:

- `templates/editorconfig/.editorconfig`
- `templates/eslint/eslint.config.mts`
- `templates/prettier/.prettierrc.json`
- `templates/typescript/tsconfig.json`
- `templates/vitest/vitest.config.ts`

The EditorConfig, ESLint, and TypeScript defaults are also deployed to `$HOME`.
Prettier and Vitest are templates only.

## Agent instructions and skills

Run `scripts/setup-agents` to refresh links without running full setup.
Both setup profiles run it automatically.

| Scope | Instructions | Skills |
| --- | --- | --- |
| Public, shared through Git | `config/agents/AGENTS.md` | `config/agents/skills/<name>/SKILL.md` |
| Private to a group of hosts | `~/.config/agent-config/AGENTS.md` | `~/.config/agent-config/skills/<name>/SKILL.md` |

Codex, Claude Code and Antigravity read links at `~/.codex/AGENTS.md`,
`~/.claude/CLAUDE.md` and `~/.gemini/AGENTS.md`. Without extra instructions
the links go straight to the shared file. With a nonempty context file, setup
combines shared then context instructions in
`~/.local/state/sync-agent-config/AGENTS.md`. Edit the sources and rerun
setup after either changes. The combined file is read-only. If an editor
changed it, setup reports a conflict and leaves the edits in place. Copy the
wanted changes into the appropriate source, move the edited file aside and
rerun setup. Project guidance stays in the project.

Setup links each skill under `~/.agents/skills/` and `~/.claude/skills/`.
Keep names unique across scopes. Additional Claude rules under
`~/.config/agent-config/rules/` appear at `~/.claude/rules/context/`.
Keep host-specific additions in unmanaged entries in the native directories.

To migrate, copy the rules and skill folders you want to share with your group
into the private context on its sending machine. Review existing copies first.
Setup backs up identical skill copies (including legacy Codex copies) and the
known original PR skill in `~/.local/state/sync-agent-config/backups/`.
It reports different copies and unrelated links for manual resolution. Check
for duplicate rules before retiring old copies. The `maintain-agent-config`
skill explains where to put new guidance.

### Synchronize a group of machines

Each machine needs its own checkout of this repository. Run
`scripts/setup-agents` on the sending laptop to install
`~/.local/bin/sync-agent-config`. Both ends use standard Linux tools including
Bash, Git, coreutils, diffutils, findutils and flock (util-linux). Install
OpenSSH and rsync for transfers and jq for Claude settings. SSH connections
and Git authentication must work without prompting.

On the sender, place one SSH alias per line in `~/.config/agent-config/hosts`.
Blank lines and `#` comments are fine. List only machines allowed to receive
this context. Each laptop has its own private list. With no hosts the command
only updates the local installation.

Use one sender per receiver. On the first private sync, the receiver records
the laptop's random `sender-id` in `~/.local/state/sync-agent-config/received-from`.
Other laptops can still use `--shared-only`. When replacing a laptop, restore
its original `~/.local/state/sync-agent-config/sender-id` together with the
private sources. This check prevents accidental overwrites. SSH controls
access. Keep non-interactive login shells silent so rsync can work.

```bash
sync-agent-config --status         # read-only preview, also -n or --dry-run
sync-agent-config                  # local checkout plus all listed hosts
sync-agent-config host1 host2      # override the list for this run
sync-agent-config --shared-only    # skip private transfers and retention
```

The command updates a clean default branch by fast-forward only. It follows
changes to initialized submodules, leaving desktop-only plugins uninitialized
on remote machines. When the update changes the sync code, the sender
restarts once with the new version before distributing private files.

It discovers
the remote checkout from installed Git or instruction links, then tries
`~/Code/dev-machine-setup`, `~/dev-machine-setup` and the Coder dotfiles path.
A dirty, divergent or non-default checkout keeps its current revision. Private
sync can still proceed. Hosts run in parallel. Conflicts and unavailable hosts
produce a nonzero exit so you can retry after resolving them. Preview compares
the current files and Git revisions without fetching or installing anything.
Link checks and counts use the sources already on each machine, so newly
transferred skills appear in those counts on the next run.

The only private sources are `AGENTS.md`, `rules/` and `skills/` under
`~/.config/agent-config/` plus a positive `cleanupPeriodDays` from Claude's
settings. Other settings, the hosts list, `.git`, Vim swap files
(`*.swp`, `*.swo`) and `*~` backups stay local. Keep regular
files in the context. Symlinks within those sources stop the transfer.
A missing source leaves that category alone. An empty directory removes
previously synchronized files in that category. To clear context instructions
on receivers, sync an empty `AGENTS.md`. This restores the direct shared link.

Rsync stages incoming files outside the live configuration. The receiver
compares each file against the SHA-256 checksum and permissions recorded
on its last successful sync under `~/.local/state/sync-agent-config/checksums/`. It adopts identical
copies and never deletes untracked files. Changes and deletions made on a
receiver cause a conflict if an update would overwrite them. A conflict
detected during preflight skips the entire affected skill. Other skills and
individual rules can still update. File replacements are atomic individually,
so retry after an interruption to finish an incomplete transfer. Compare the
copies, incorporate wanted changes on the sender and make the receiver match
either the last synced version or the new source before retrying. Back up
private sources separately. Synchronization is one-way.

### Upgrading older checkouts

For a clone still on `master` tracking the old default, first verify the
current branch and inspect local edits. Rename that local branch once, then
update the tracking information.

```bash
git fetch origin main
git branch -m master main
git branch --set-upstream-to=origin/main main
git remote set-head origin main
```

After updating the checkout to the version containing the new command, run
`scripts/setup-agents`. It removes the old `push-claude-config` link only
if it belongs to this checkout. Unlike the old command, sync never mirrors
the native Claude directories.

Run `tests/setup-agents` and `tests/sync-agent-config` from the repository
root. Both use temporary homes. The sync test uses local Git repositories
and rsync with a simulated SSH connection.

## Vim

The Vim setup uses native Vim packages and git submodules. It does not use a
separate plugin manager.

Managed Vim files live under:

```text
config/vim/.vimrc
config/vim/.vim/
```

Plugins live under:

```text
config/vim/.vim/pack/plugins/start
config/vim/.vim/pack/plugins/opt
```

Initialize plugins:

```bash
git submodule update --init --recursive
```

Optional plugins:

- `copilot.vim`
- `vim-latex`

`copilot.vim` is loaded explicitly from Vim with:

```vim
:CopilotEnable
```

After first load on a machine, run:

```vim
:Copilot setup
```

`vim-latex` loads automatically for LaTeX files.

Local Vim overrides belong in:

```text
~/.vim/local.vim
```

## Updating Vim Plugins

Example for a `start/` plugin:

```bash
cd config/vim/.vim/pack/plugins/start/<plugin-name>
git fetch origin
git checkout <tag-or-commit>
cd /path/to/dev-machine-setup
git add config/vim/.vim/pack/plugins/start/<plugin-name>
git commit -m "Update <plugin-name>"
```

Example for an `opt/` plugin:

```bash
cd config/vim/.vim/pack/plugins/opt/<plugin-name>
git fetch origin
git checkout <tag-or-commit>
cd /path/to/dev-machine-setup
git add config/vim/.vim/pack/plugins/opt/<plugin-name>
git commit -m "Update <plugin-name>"
```

If `.gitmodules` changed, stage it too:

```bash
git add .gitmodules
```

The parent repo commit stores the submodule pointer.
