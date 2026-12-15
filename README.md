# How to Sync Claude Code Settings Across Multiple Machines

![Claude Code](https://img.shields.io/badge/Claude_Code-5C4EE5?logo=anthropic&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-zsh%20%7C%20bash-89E051?logo=gnubash&logoColor=white)
![Git](https://img.shields.io/badge/Sync-Git-F05032?logo=git&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)

**Claude Code dotfiles** let you version-control your `~/.claude` directory — including `CLAUDE.md`, custom slash commands, settings, hooks, and agents — so your AI coding environment stays in sync across every machine you use. No extra tools required: just Git and a shell function.

> This approach works with any terminal-based AI coding assistant that stores config in a dotfiles directory. The examples below focus on [Claude Code](https://code.claude.com/docs/en/overview), Anthropic's CLI for software engineering.

---

## What Is Inside This Repo

| File / Folder | Purpose |
|---------------|---------|
| [claude-code-skills/](./claude-code-skills/) | Reusable Claude Code skills for AWS — architecture diagrams in draw.io, and more |
| `CLAUDE.md` | Global instructions, preferences, and context that Claude reads at session start |
| `settings.json` | Model selection, permissions, and environment config |
| `commands/` | Custom slash commands (`.md` files) available in every session |
| `skills/` | Agent Skills (`skills/<name>/SKILL.md`), shared with Kiro |
| `hooks/` | Shell hooks that run before or after Claude tool calls |
| `agents/` | Custom sub-agents with specialized behaviors |
| `rules/` | Reusable rule sets for specific workflows |

---

## Why Sync Claude Code Config With Git

If you use Claude Code as your AI coding assistant, you likely have:

- A carefully crafted `CLAUDE.md` with instructions, preferences, and context
- Custom slash commands in `commands/` you built over time
- A `settings.json` tuned to your workflow
- Hooks, agents, or rules that shape how Claude behaves

**All of that lives in `~/.claude` and stays on one machine.** Switch to your work laptop and you start from zero. Get a new computer and you lose everything.

This dotfiles repo fixes that: treat `~/.claude` as a Git repository, push it to GitHub, and add a shell wrapper that pulls on open and pushes on close — automatically.

---

## What Files Are Excluded From Sync

The `.gitignore` is an allowlist: it ignores everything, then re-includes `CLAUDE.md`, `settings.json`, `commands/`, `skills/`, `hooks/`, `agents/` and `rules/`. Anything else stays on the machine, including:

| Excluded | Reason |
|----------|--------|
| `.credentials.json` | Claude Code login token (Linux and Windows). **Never version it** |
| `settings.local.json`, `todos/`, `statsig/` | Local state |
| `cache/`, `backups/`, `file-history/` | Local ephemeral data, not portable |
| `history.jsonl` | Conversation history — private and machine-specific |
| `projects/`, `shell-snapshots/`, `paste-cache/` | Machine-specific runtime data |
| `plugins/`, `plans/`, `session-env/` | Local runtime state |
| `*.key`, `*.pem`, `*.token`, `.env` | Blocked even inside an allowed folder |

---

## Prerequisites

- [Claude Code](https://code.claude.com/docs/en/setup) installed: `curl -fsSL https://claude.ai/install.sh | bash` (or `npm install -g @anthropic-ai/claude-code@latest`)
- [Git](https://git-scm.com/) installed
- [GitHub CLI](https://cli.github.com/) (`gh`) — optional but recommended
- A GitHub account

---

## How to Set Up Claude Code Dotfiles (First Machine)

Do this once, on your primary machine.

### Step 1 — Create the GitHub repo

```bash
# Option A: using GitHub CLI
gh repo create claude-code-dotfiles --private

# Option B: go to github.com/new and create a private repo manually
```

> **Keep it private.** The shell function below commits and pushes `settings.json` every time you exit Claude, without asking. Only make the repo public if you review every commit and keep secrets out of `CLAUDE.md` and `settings.json`.

### Step 2 — Initialize Git in `~/.claude`

```bash
cd ~/.claude
git init -b main
git remote add origin git@github.com:YOUR-USERNAME/claude-code-dotfiles.git
```

### Step 3 — Create the `.gitignore`

This is the most important step. The file ignores everything (`*`), then re-includes only the files you choose. Folders need two lines: `!commands/` lets Git enter the folder and `!commands/**` includes the files inside it.

```bash
cat > ~/.claude/.gitignore << 'EOF'
# Allowlist: ignore everything, then re-include only what you want to sync
*

!.gitignore
!CLAUDE.md
!settings.json
!commands/
!commands/**
!skills/
!skills/**
!hooks/
!hooks/**
!agents/
!agents/**
!rules/
!rules/**

# Never version secrets, even inside an allowed folder
.credentials.json
credentials.json
.api_key
auth.json
*.key
*.pem
*.token
.env*
id_rsa*
*secret*
secrets/
node_modules/
.DS_Store
*.log
EOF
```

`*secret*` also ignores folders such as `skills/secrets-manager/`. To sync one, add `!skills/secrets-manager/` and `!skills/secrets-manager/**` at the end of the file.

### Step 4 — First commit and push

```bash
git add -A
git status --short   # check that only your config files are listed
git commit -m "Initial Claude Code config"
git push -u origin main
```

Your config is now on GitHub.

---

## How to Clone Claude Code Config on a New Machine

Do this on every other computer where you want your config.

### Step 1 — Back up any existing config

```bash
mv ~/.claude ~/.claude.bak
```

### Step 2 — Clone the repo as `~/.claude`

```bash
git clone git@github.com:YOUR-USERNAME/claude-code-dotfiles.git ~/.claude
```

Your `CLAUDE.md`, commands, and settings are now in place instantly.

### Step 3 — Add the auto-sync shell function

Open `~/.zshrc` (or `~/.bashrc`) and add:

```bash
# Auto-sync Claude Code config across machines
claude() {
  echo "Syncing Claude config..."
  git -C ~/.claude add -A
  git -C ~/.claude diff --cached --quiet || git -C ~/.claude commit --quiet -m "chore: local edits $(date '+%Y-%m-%d %H:%M')"
  if ! git -C ~/.claude pull --rebase --quiet origin main; then
    git -C ~/.claude rebase --abort 2>/dev/null
    echo "Sync failed: fix ~/.claude by hand. This session's changes stay local and aren't synced yet."
    command claude "$@"
    return
  fi

  command claude "$@"
  local rc=$?

  echo "Saving config changes..."
  git -C ~/.claude add -A
  if ! git -C ~/.claude diff --cached --quiet; then
    git -C ~/.claude diff --cached --stat
    git -C ~/.claude commit --quiet -m "chore: sync config $(date '+%Y-%m-%d %H:%M')"
    git -C ~/.claude push origin HEAD:main --quiet && echo "Config updated on GitHub"
  else
    echo "No changes"
  fi
  return $rc
}
```

Reload your shell:

```bash
source ~/.zshrc
```

### How the auto-sync works

Every time you run `claude`:

1. It **pulls** the latest config from GitHub before the session starts (it first commits any local edits, then rebases them on top). If the pull fails, for example because two machines changed the same line, it aborts the rebase, opens Claude Code anyway, and skips the commit and push so conflict markers never reach GitHub
2. Opens Claude Code normally
3. When you exit, it stages what the `.gitignore` allowlist permits, prints the changed files, then **commits and pushes** them
4. It returns Claude's exit code, so scripts that call `claude` still see failures

> **Never put API keys or tokens in `settings.json`.** Its `env` block is pushed with everything else. Export secrets in your shell profile instead, or use the `apiKeyHelper` setting to fetch them at runtime.

---

## How to Customize Your Claude Code Config

### CLAUDE.md — Global instructions for every session

This is the most powerful file. Claude reads it at the start of every session. Use it to define:

- Your preferred coding style and conventions
- How you want Claude to communicate (tone, verbosity)
- Rules that apply to every project
- Patterns and preferences you never want to repeat

Example:

```markdown
## Code Style
- Always use snake_case for Python variables
- Prefer explicit over implicit
- Never add comments unless the logic is non-obvious

## Communication
- Be concise. No preamble.
- No emojis unless I ask.
- When in doubt, ask before making irreversible changes.
```

> **Security reminder**: If your repo is public, `CLAUDE.md` is public too. Never put account IDs, API keys, internal URLs, or personal information in it.

### Custom slash commands

Place `.md` files in `~/.claude/commands/`. Each file becomes a `/command-name` you can invoke during any Claude session.

Example — `commands/summarize-pr.md`:

```markdown
You are a senior engineer reviewing a pull request.
Summarize the changes in 3 bullet points, focusing on what changed and why.
Then give one concern and one thing done well.
```

Now `/summarize-pr` is available in every session, on every machine.

---

## Optional — Share Skills With Kiro

> This section is optional and only applies if you use [Kiro](https://kiro.dev), AWS's AI IDE and CLI for macOS, Windows and Linux.

Claude Code and [Kiro](https://kiro.dev/docs/skills/) both read Agent Skills: a folder with a `SKILL.md` file whose `name` matches the folder. Claude Code loads them from `~/.claude/skills/<name>/`, and Kiro loads global skills from `~/.kiro/skills/<name>/`. Link each skill folder once and both tools use the same files:

```bash
mkdir -p ~/.kiro/skills
for skill in ~/.claude/skills/*/; do
  [ -d "$skill" ] || continue
  name=$(basename "$skill")
  [ -e ~/.kiro/skills/"$name" ] || ln -s "${skill%/}" ~/.kiro/skills/"$name"
done
```

The loop only creates links. It never overwrites or deletes anything already in `~/.kiro`. Run it again after you add a new skill. If Kiro doesn't pick up a linked skill, or you're on Windows without symlink support, copy the folder instead: `cp -R ~/.claude/skills/<name> ~/.kiro/skills/`.

To share a slash command from `commands/`, turn it into a skill: move `commands/summarize-pr.md` to `skills/summarize-pr/SKILL.md` and add `name: summarize-pr` and a `description` in YAML frontmatter. Both tools then offer it as `/summarize-pr`.

> **Used the old `sync-to-kiro.sh` script from this README?** It deleted every file in `~/.kiro/steering/` without a matching Claude command, including steering files you wrote yourself. Delete the `bash ~/.claude/hooks/sync-to-kiro.sh` line from your old `claude()` function, then remove the script from the repo so it stops syncing to your other machines:
>
> ```bash
> git -C ~/.claude rm hooks/sync-to-kiro.sh
> git -C ~/.claude commit -m "remove sync-to-kiro.sh"
> git -C ~/.claude push origin HEAD:main
> ```

---

## Troubleshooting

**`git push` fails with "non-fast-forward"**

Another machine pushed changes first. Pull and rebase (`--autostash` keeps uncommitted edits):

```bash
git -C ~/.claude pull --rebase --autostash origin main
git -C ~/.claude push origin HEAD:main
```

**Claude doesn't pick up `CLAUDE.md` changes**

Claude reads `CLAUDE.md` at session start. Exit and reopen Claude for changes to take effect.

**I accidentally committed a secret**

Remove it immediately:

```bash
git -C ~/.claude rm --cached path/to/secret
git -C ~/.claude commit -m "remove secret"
git -C ~/.claude push origin HEAD:main
```

Then rotate the secret — pushing to GitHub exposes it even after deletion unless you rewrite history.

**Upgrading from the old `.gitignore`?**

A new `.gitignore` doesn't untrack files Git already tracks. Check for secrets and machine-local files the old blocklist let through:

```bash
git -C ~/.claude ls-files | grep -iE 'credential|\.env|settings\.local|todos/|statsig/'
```

Remove each match with the `git rm --cached` steps above, and rotate any credential you find.

---

## Security Best Practices

- Use an explicit allowlist in `.gitignore` (starts with `*`) rather than a blocklist
- Never put credentials, API keys, or account IDs in `CLAUDE.md` or `settings.json` (including its `env` block)
- Keep the repo private unless you review every commit
- Keep cloud credentials in their respective CLI config files (`~/.aws/credentials`, etc.), not here
- Use SSH (`git@github.com:...`) instead of HTTPS for the remote

---

## Frequently Asked Questions

### Does this work on Linux and macOS?

Yes. The shell function works on any system with `bash` or `zsh`. Kiro runs on macOS, Windows and Linux.

### Can I use this with a private GitHub repo?

Yes, and it's the default in this guide (`gh repo create ... --private`). Everything works the same.

### What happens if two machines push at the same time?

The second push fails with a non-fast-forward error. The next `claude` run rebases before the session starts, so that push goes through. If both machines changed the same lines, the rebase can't finish: the function aborts it, prints "Sync failed", and keeps that session's changes local without pushing them. Run `git -C ~/.claude pull --rebase --autostash origin main`, fix the conflicting files, `git -C ~/.claude rebase --continue`, then push.

### Is it safe to make the repo public?

Only if you review every commit. The shell function pushes `settings.json` and your commands on every exit, so a token pasted into either one becomes public. The allowlist `.gitignore` keeps everything else, including `.credentials.json`, out of Git.

### Can I sync Claude Code config without GitHub?

Yes. You can use any Git remote: GitLab, Bitbucket, or a self-hosted server. Replace the `git@github.com:...` URL with your remote.

### How do I add a new file to the sync?

Add it to the allowlist in `.gitignore` with a `!` prefix. For a folder, add two lines: `!folder/` and `!folder/**`. The shell function stages whatever the allowlist permits.

---

## Contributing

Contributions are welcome! See [CONTRIBUTING](CONTRIBUTING.md) for more information.

---

## Security

If you discover a potential security issue in this project, notify AWS/Amazon Security via the [vulnerability reporting page](http://aws.amazon.com/security/vulnerability-reporting/). Please do **not** create a public GitHub issue.

---

## License

This library is licensed under the MIT-0 License. See the [LICENSE](LICENSE) file for details.
