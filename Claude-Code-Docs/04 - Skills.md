# Claude Code - What is a Skill and How to Create One

> [!summary] In one line
> A skill is a folder containing a `SKILL.md` that records a reusable instruction once and for all - write the procedure once, then invoke it with `/<name>` or let Claude trigger it automatically.

## Table of Contents

- [[#What a skill is]]
- [[#The three scopes]]
- [[#Two invocation modes]]
- [[#Creating the tech-doc skill]]
- [[#Using the skill daily]]
- [[#Troubleshooting]]
- [[#Key takeaways]]

## What a skill is

A **skill** = a folder with a `SKILL.md` file (plus optional reference files). The `SKILL.md` has a YAML frontmatter (name, description, options) followed by a markdown body describing, in natural language, **what Claude must do when the skill activates**.

Analogy: an internal procedure written once and applied every time the case arises. Benefits: **time saved** (no re-explaining) and **consistent output** across conversations.

The `description` field is the key: it is the "signpost" Claude uses to decide whether the skill fits the current request.

## The three scopes

| Scope | Location | Availability |
|-------|----------|--------------|
| **User** | Linux/macOS: `~/.claude/skills/` - Windows: `%USERPROFILE%\.claude\skills\` | All your conversations, any working directory |
| **Project** | `.claude/skills/` at a Git repo root | Versioned with the code, shared with the whole team |
| **Plugin / marketplace** | Packaged in a Claude Code plugin | Distribution beyond your team (heaviest to produce) |

## Two invocation modes

1. **Explicit**: type `/<skill-name>` (e.g. `/tech-doc`).
2. **Auto-trigger**: Claude scans available skills and invokes one itself if the request matches its `description` - e.g. *"document the procedure we just walked through"* can fire `tech-doc` without typing anything.

Auto-triggering is what turns skills into reflexes of the assistant - but it depends entirely on a well-written description.

## Creating the tech-doc skill

Target tree (user scope):

```
tech-doc/
├── SKILL.md
└── templates/
    └── runbook.md
```

### Create the folders

```bash
# Linux / macOS
mkdir -p ~/.claude/skills/tech-doc/
mkdir ~/.claude/skills/tech-doc/templates
```

```powershell
# Windows PowerShell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\skills\tech-doc"
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\skills\tech-doc\templates"
```

### Write SKILL.md

```markdown
---
name: tech-doc
description: Generates a technical documentation in runbook format from the current conversation topic. Invoke when the user asks to "document", "produce a runbook", "formalize a procedure", "write up the steps" or any equivalent phrasing aiming to turn a technical exchange into reusable documentation.
---

# Skill: tech-doc

## Goal
Produce a **short runbook** summarizing the technical procedure discussed in the current conversation.

## Procedure
1. Read the reference template in `templates/runbook.md` (path relative to this Skill) and strictly follow its structure.
2. Take factual elements from the conversation (commands run, files modified, decisions made) without inventing anything. Mention problems encountered and their solutions.
3. Add nothing that was not discussed: if a template section cannot be documented from the conversation, write explicitly `To be completed` instead of generic filler.
4. Write the result to `runbook-<slug>.md` at the root of the current working directory, where `<slug>` is a short readable id of the topic.
5. At the end, confirm the created file location to the user.

## Formatting rules
* Commands in fenced code blocks with the language specified (`bash`, `powershell`, etc.).
* No promotional content, no emoji.
* Target length: 1-2 pages maximum.
```

- `name`: must be unique on the machine; it becomes the `/tech-doc` command.
- `description`: written in the **third person, descriptively** - as if describing the tool to a colleague who must decide when to use it. This is the auto-trigger lever.

### Write the template (templates/runbook.md)

Optional but recommended - it freezes the output structure and shows how to pass extra data to a skill:

```markdown
# Runbook: <Procedure title>

## Purpose
<One or two sentences - what is the operational goal?>

## Prerequisites
* <Access, rights, tool version, etc.>

## Procedure
1. <Step 1 - with the exact command if relevant>
2. <Step 2>
3. <Step 3>

## Validation
* <How to verify success (command, log, functional test)>

## Rollback
* <How to return to the previous state if something goes wrong>

## References
* <Links to official docs, tickets, related articles>
```

> [!tip] Version your skills
> Keep `~/.claude/skills/` in a personal Git repository (`git init` + push) so your skills follow you across machines.

## Using the skill daily

**Explicit invocation** - after a few technical exchanges in any session:

```
/tech-doc
```

Claude reads the SKILL.md, follows the instructions (reads the template, extracts facts, generates the runbook) and creates the file.

**Natural-language auto-trigger**:

> *"For the record, document the procedure we just went through as a runbook."*

Claude announces it invokes `tech-doc` and produces the runbook on its own, thanks to the description matching "document" and "procedure".

## Troubleshooting

If a skill does not fire or Claude says it does not know it, run:

```
/skills
```

Common causes of a "mute" skill:

- Malformed SKILL.md frontmatter (opening/closing `---` forgotten).
- File placed in the wrong location.
- File encoding is not UTF-8.

When several skills overlap, Claude picks the one whose `description` fits best - keep descriptions **specific** and avoid overly broad wording.

## Key takeaways

- Skill = folder + `SKILL.md`; the description drives automatic invocation.
- User scope for personal reflexes, project scope for team conventions.
- Pair the SKILL.md with template files to freeze the output structure.
- The same `/tech-doc` works identically in any future conversation - define once, reuse forever.
