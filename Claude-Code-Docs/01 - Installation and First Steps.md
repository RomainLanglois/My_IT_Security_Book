# Installation and First Steps with Claude Code

> [!summary] In one line
> Claude Code is Anthropic's official local client that lets Claude read/write files and run commands on your system, via a desktop app or a CLI.

## Table of Contents

- [[#What is Claude Code]]
- [[#Prerequisites]]
- [[#Installation]]
- [[#First launch (CLI)]]
- [[#Three practical use cases]]
- [[#Updating Claude Code]]
- [[#Choosing a model]]
- [[#Permissions overview]]
- [[#Key takeaways]]

## What is Claude Code

Claude Code gives local access to the Claude models. It comes in several forms built on the same engine:

- **Desktop app** (Windows, macOS, Linux beta) - graphical interface with an *Accueil* (Home) and a *Code* tab.
- **CLI** - terminal usage on Linux, macOS and Windows; designed for automation, scripting and CI/CD.
- **IDE extensions** - VS Code and JetBrains.
- **Web version** - `claude.ai/code`, runs in the cloud.

> [!note] Claude vs Claude Code
> **Claude** = the LLM family (models hosted by Anthropic). **Claude Code** = the local tool connecting your prompts and your system to that remote model. Internet access is still required.

The main difference from a web chat: Claude Code creates files itself, runs them, reads real output, fixes errors and iterates without copy-paste.

## Prerequisites

- **Paid plan**: Claude Pro, Max, Team, Enterprise, or an Anthropic Console account (API billed per use). The free claude.ai plan does **not** include Claude Code.
- **Supported OS**: macOS 13+, Windows 10 1809+ / Server 2019+, Ubuntu 20.04+, Debian 10+, Alpine 3.19+.
- **Hardware**: 4 GB RAM, x64 or ARM64 (compute happens on Anthropic's side).
- **Internet connection** required.

## Installation

### Windows - Desktop app

1. Download `Claude Setup.exe` from [claude.ai/code](https://claude.ai/code).
2. Install (2-3 min), launch, authenticate with your Anthropic account.
3. If SmartScreen warns: *More info* → *Run anyway*.
4. Git is required; a pop-up guides its install on first interaction.

### Windows - CLI (PowerShell)

```powershell
irm https://claude.ai/install.ps1 | iex
# or
winget install Anthropic.ClaudeCode
```

### Linux - CLI

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

If the binary is not found, add it to your `PATH`:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

## First launch (CLI)

```bash
claude
```

Onboarding steps:

1. Choose a theme.
2. Authenticate (option **1** for a Claude Pro account) - opens a browser, ends with `Logged in as <mail>`.
3. Validate the **working directory**: this is the project folder Claude Code may read, edit and run files in. Choose a dedicated project directory - do not launch it from anywhere on the system.

> [!tip] Recommended workflow
> Create a project folder and start Claude Code from there:
> ```bash
> cd ~/projets/claude-code-app-1
> claude
> ```

## Three practical use cases

1. **Create a tool from scratch** - Claude writes the script, executes it, reads the real output and fixes errors by itself:
   > *"Create a Python script that scans the current directory and lists files over 100 MB, sorted by size. Test it and show the result."*

2. **Fix an existing file** - ask for a review without modification first:
   > *"Review my config.yaml and report any syntax or value inconsistency, without modifying anything until I validate."*

3. **Automate a recurring task** - Claude can also configure the scheduler (cron, Task Scheduler):
   > *"Write a script that checks npm dependencies for known vulnerabilities every morning and logs the result. Then propose a cron setup."*

## Updating Claude Code

```bash
# Force an update (native installer auto-updates in background)
claude update

# Check installed version, install method and update status
claude doctor
```

- Desktop app: updates ship with the app itself.
- Installed via npm? If auto-updates fail (permission issue), run `claude install` to switch to the native installer (installs in your home directory, no `sudo`).

## Choosing a model

In a session:

```
/model
```

- `Enter`: set as default for future sessions - `s`: current session only.
- Left/right arrows: adjust the **effort** (reasoning level, affects token usage).

At launch:

```bash
claude --model opus
```

Aliases: `opus` (complex tasks), `sonnet` (daily work), `haiku` (simple tasks), `fable` (long/hard tasks).

## Permissions overview

Because Claude Code edits files and runs commands, it ships with **permission modes**. `Shift+Tab` cycles through them in the CLI; the active mode is shown in the status bar.

| Mode | Runs without confirmation | Recommended for |
|------|---------------------------|-----------------|
| Manual (`default`) | Reads only | Sensitive work, unknown code |
| `acceptEdits` | Reads, file edits, common commands (`mkdir`, `mv`, `cp`) in the working dir | Iterating on code you review afterwards |
| `plan` | Reads only, until you approve a plan | Exploring a project before changing it |
| `auto` | Everything, with background safety checks | Long tasks, fewer confirmations |
| `dontAsk` | Reads + explicitly pre-authorized tools; rest is denied | Locked-down scripts and CI |
| `bypassPermissions` | Everything, no checks | Isolated containers/VMs only |

Since version 2.1.283, interactive sessions start in `auto` by default. To keep manual control:

```bash
claude --permission-mode manual
```

> [!info] Details
> See note [[02 - Permission Modes]].

## Key takeaways

- Claude Code = local Claude client (desktop app + CLI) that acts on your files and system.
- Needs a paid plan, a modest machine, and internet.
- The write → test → fix loop happens locally without copy-paste.
- Keep the permission mode aligned with how much you trust the current task.
