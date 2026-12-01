# Claude Code Documentation - Index

> [!tip] Reading order
> The notes are numbered to follow the original publication order. Start with **01** if you are new to Claude Code.

## Notes

| # | Note | Topic |
|---|------|-------|
| 1 | [[01 - Installation and First Steps]] | What Claude Code is, prerequisites, install (Windows/Linux), first use cases, updates, model selection |
| 2 | [[02 - Permission Modes]] | The 5 permission modes, the classifier, how to switch modes, settings.json configuration |
| 3 | [[03 - Context Compaction and the compact Command]] | Context window saturation, auto-compaction, manual `/compact` with directives, `/compact` vs `/clear` |
| 4 | [[04 - Skills]] | Skill anatomy (SKILL.md), scopes, user/project locations, explicit and automatic invocation |
| 5 | [[05 - Checkpoints and Rewind]] | Automatic checkpoints, `/rewind` menu and its 5 actions, limits (Bash, subagents), Git relationship |
| 6 | [[06 - Headless Mode]] | Non-interactive usage with `-p`, JSON output, permissions without supervision, Python scripting, cron scheduling |

## Quick command reference

```bash
# Install (Linux/macOS)
curl -fsSL https://claude.ai/install.sh | bash

# Start an interactive session
claude

# Update / health check
claude update
claude doctor

# Choose a model
claude --model opus

# Start in a specific permission mode
claude --permission-mode plan

# Headless (non-interactive) run
claude -p "Your prompt" --output-format json
```

## In-session slash commands

| Command | Purpose |
|---------|---------|
| `/model` | Open the model selector |
| `/context` | Visualize context window usage |
| `/compact [directive]` | Summarize the conversation to free context |
| `/clear` | Wipe the conversation and start fresh |
| `/rewind` | Open the checkpoint restore menu |
| `/skills` | List skills loaded in the session |
| `/<skill-name>` | Invoke a skill explicitly |
