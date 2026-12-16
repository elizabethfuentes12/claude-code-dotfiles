# AGENTS.md

## Project overview
A tutorial repo: `README.md` shows how to version `~/.claude` with Git and auto-sync it with a `claude()` shell
function, and `skills/drawio/` ships the `drawio` Claude Code skill (AWS architecture diagrams in draw.io), also
installable as a plugin from this repo's marketplace.
There is no application code, build or AWS deployment; the shell snippets inside the READMEs are the product.

## Layout
- `README.md`: the sync tutorial (setup, `.gitignore`, shell function, Kiro skills symlink, FAQ).
- `.gitignore`: the same allowlist the README tells readers to use, plus re-includes for this repo's own files.
- `skills/drawio/SKILL.md`: the `drawio` skill (Agent Skills layout).
- `.claude-plugin/`: `marketplace.json` and `plugin.json`, so the repo installs as a Claude Code plugin marketplace.
- `claude-code-skills/`: install README, `PLUGIN.md` (plugin install) and a pointer stub at the old skill path.
- `LICENSE` (MIT-0), `CONTRIBUTING.md`.

## Testing
No test suite. Before changing a README snippet, run it in a throwaway home so your real config is untouched:

```bash
export HOME="$(mktemp -d)" && cd "$HOME"
```

Check `.gitignore` changes with `git status --short` or `git check-ignore -v <path>` in a scratch repo.
Check plugin changes with `claude plugin validate .` from the repo root.

## Conventions
- Every command in a README stays copy-pasteable and runnable top to bottom.
- `.gitignore` is an allowlist (`*` first). A new top-level file or folder in this repo needs a `!` re-include,
  or Git ignores it.
- Keep the skill name `drawio` stable; readers invoke it as `/drawio` (or `/drawio:drawio` when installed as a plugin).
- READMEs end with the Contributing, Security and License sections, in that order.
- Do not add a `CLAUDE.md` here: readers clone this repo as `~/.claude`, where `CLAUDE.md` is their own global file.

## Security
Readers sync `~/.claude`, so never add or re-include credentials (`.credentials.json`, tokens, keys, `.env`) and never
put API keys in `settings.json` examples. No account IDs, ARNs, names, emails or internal URLs in any file.
