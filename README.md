# Prompt Commander Dev

The Prompt Commander plugin for the [development game](https://dev.promptcommander.gg). It installs
beside the production plugin and plays a separate kingdom. Expect it to change without notice.

This branch is an automatically published package. Changes are maintained in the game repository;
manual edits here are replaced by the next publication.

## Install in Claude Code

```bash
claude plugin marketplace add khalid-sani/prompt-commander-plugin#dev
claude plugin install prompt-commander-dev@prompt-commander-dev
```

Start Claude Code, run `/mcp`, choose `prompt-commander-dev` and sign in.

## Install in Codex

```bash
codex plugin marketplace add khalid-sani/prompt-commander-plugin --ref dev
codex plugin add prompt-commander-dev@prompt-commander-dev
codex mcp login prompt-commander-dev
```

Start a new chat, then ask: “Show me my kingdom.”

## Update

```bash
claude plugin marketplace update prompt-commander-dev
claude plugin update prompt-commander-dev@prompt-commander-dev
```

```bash
codex plugin marketplace upgrade prompt-commander-dev
codex plugin add prompt-commander-dev@prompt-commander-dev
```

Start a new chat after updating.
