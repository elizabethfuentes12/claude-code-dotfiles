# How Do I Install the drawio Skill as a Claude Code Plugin?

This repo is also a [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces). Installing the `drawio` plugin gives you the [`drawio` skill](../skills/drawio/SKILL.md) without cloning or copying anything, and `claude plugin update` keeps it current.

## Install

Run in your shell:

```bash
claude plugin marketplace add elizabethfuentes12/claude-code-dotfiles
claude plugin install drawio@claude-code-dotfiles
```

Or inside a Claude Code session:

```text
/plugin marketplace add elizabethfuentes12/claude-code-dotfiles
/plugin install drawio@claude-code-dotfiles
```

Start a new session after installing.

## How do I call it?

Claude Code namespaces plugin skills with the plugin name, so the plugin version is `/drawio:drawio`. Claude also loads it on its own when you ask for an AWS architecture diagram.

The copy install in [How to Install a Skill](./README.md#how-to-install-a-skill) keeps the short `/drawio` name. Use one install method, not both, or you get the skill twice.

## Update or remove

```bash
claude plugin update drawio@claude-code-dotfiles
claude plugin uninstall drawio@claude-code-dotfiles
claude plugin marketplace remove claude-code-dotfiles
```

## How do I test changes to the plugin?

From the root of your clone:

```bash
claude plugin validate .
```

The marketplace file is [`.claude-plugin/marketplace.json`](../.claude-plugin/marketplace.json) and the plugin manifest is [`.claude-plugin/plugin.json`](../.claude-plugin/plugin.json). The plugin root is the repo root, so Claude Code loads the skill from `skills/drawio/SKILL.md`.

---

## Contributing

Contributions are welcome! See [CONTRIBUTING](../CONTRIBUTING.md) for more information.

---

## Security

If you discover a potential security issue in this project, notify AWS/Amazon Security via the [vulnerability reporting page](http://aws.amazon.com/security/vulnerability-reporting/). Please do **not** create a public GitHub issue.

---

## License

This library is licensed under the MIT-0 License. See the [LICENSE](../LICENSE) file for details.
