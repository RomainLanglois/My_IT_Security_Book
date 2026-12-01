# Claude Code - Understanding Permission Modes

> [!summary] In one line
> Permission modes are the dial between total control (confirm everything) and full autonomy (confirm nothing); five modes exist and each fits a different risk level.

## Table of Contents

- [[#How the authorization logic works]]
- [[#The classifier]]
- [[#The five permission modes]]
- [[#Switching modes in practice]]
- [[#Setting a default mode in settings.json]]
- [[#Key takeaways]]

## How the authorization logic works

An agent can read, edit, delete files, run shell commands, push code... Giving an LLM carte blanche is risky (mistakes, misinterpretation, **prompt injection** via file contents). Validating every single action is exhausting. Permission modes arbitrate between the two.

For each attempted tool use, Claude Code checks in order:

1. **Deny rule** matches? → blocked.
2. **Allow rule** matches? → allowed, no prompt.
3. Otherwise → the **active permission mode** decides (ask / allow / secondary check).

Fine-grained allow/deny rules live in `settings.json`; modes only define the **default behavior**.

## The classifier

The `plan` and `auto` modes rely on a **classifier**: a smaller, faster second model that reviews each proposed action in the background.

- Reasonable action (read a file, run a test, create a folder) → runs without prompting you.
- Suspicious action (`rm -rf`, protected paths, bypass attempt) → control is handed back to you.

> [!warning] It is a safety net, not a guarantee
> The classifier is a model and can be wrong. Autonomous modes remain discouraged on sensitive data or machines where an error is hard to recover from.

## The five permission modes

| Mode | What runs without confirmation | Best for | Risk |
|------|-------------------------------|----------|------|
| `default` (**Manual**) | Reads only. Every edit/command/MCP call triggers a prompt | Sensitive code, production, unknown projects | Pop-up fatigue → mechanical approval |
| `acceptEdits` | File edits + common filesystem commands (`mkdir`, `touch`, `mv`, `cp`); reads free. Other shell commands / network / MCP still prompt | Guided editing sessions | A wrong edit changes the file - use Git and commit often |
| `plan` | Reads only; proposes a detailed action plan you approve before anything runs | Big refactors, migrations, multi-module features before acting | None (read-only) |
| `auto` | Most actions, each screened by the classifier; risky ones prompt you | Daily development once you master the tool; non-production environments | Classifier is not perfect - mitigate with Git + explicit allow/deny rules |
| `bypassPermissions` | Everything, no control at all | Disposable Docker containers, dedicated VMs, CI | Any destructive action your user can do; **never** on production or your main machine |

Notes:

- `auto` is the default since version 2.1.283 (Pro/Max/Team).
- `bypassPermissions` is **not** in the Shift+Tab cycle; it must be requested explicitly and is **forbidden as root**:

```
# claude --dangerously-skip-permissions
--dangerously-skip-permissions cannot be used with root/sudo privileges for security reasons
```

## Switching modes in practice

### Spot the active mode

The status bar under the prompt always shows the active mode (icon + color per mode).

### Cycle modes during a session

**`Shift+Tab`** cycles:

```
auto → default → acceptEdits → plan → auto ...
```

### Start in a specific mode

```bash
# Analyze an unknown codebase safely
claude --permission-mode plan

# Sensitive work - validate everything
claude --permission-mode default

# Autonomous-but-supervised daily mode
claude --permission-mode auto
```

### Non-interactive runs (CI, containers)

```bash
# One-shot in an isolated container, no prompt possible
claude -p "Run the test suite" --dangerously-skip-permissions
```

## Setting a default mode in settings.json

Key: `permissions.defaultMode`. Three locations, by priority:

| File | Scope |
|------|-------|
| `.claude/settings.json` (in the project) | All sessions opened in that project |
| `~/.claude/settings.json` (user) | All your sessions on the machine |
| Managed settings | Whole organization (deployed by admin) |

Example - force manual mode at user level:

```json
// ~/.claude/settings.json
{
  "permissions": {
    "defaultMode": "default"
  }
}
```

Accepted values: `default`, `acceptEdits`, `plan`, `auto`, `bypassPermissions`.

> [!important] Project-level restriction
> `auto` and `bypassPermissions` are **rejected** in a project `.claude/settings.json`, so a shared repository cannot impose a permissive mode on the whole team. Put them in your user file or managed settings instead.
>
> In a team, it is often better to leave `default` and let each member set their own cursor.

## Key takeaways

- Pick the mode from **environment criticality** × **trust in the agent for the task at hand** - both change during a session, so switch with `Shift+Tab` rather than locking one mode all day.
- Strict modes for sensitive/unknown work; `auto` for daily comfort; `bypassPermissions` only in disposable isolated environments.
- Combine modes with Git commits and explicit allow/deny rules for real safety.
