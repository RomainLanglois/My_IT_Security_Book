# Claude Code - The compact Command and Context Compaction

> [!summary] In one line
> The context window fills up fast; compaction replaces history with a summary. Auto-compaction triggers late and blindly - running `/compact` by hand, with a directive, at a phase change keeps sessions sharp and cheap.

## Table of Contents

- [[#Why sessions saturate]]
- [[#Symptoms of a saturated session]]
- [[#How auto-compaction works]]
- [[#Using compact manually]]
- [[#compact vs clear]]
- [[#Default directives via CLAUDE.md]]
- [[#Key takeaways]]

## Why sessions saturate

An LLM has no memory: **the whole previous conversation is re-sent** on every exchange. That budget is the **context window** (hundreds of thousands of tokens - a token ≈ 3-4 characters).

In Claude Code, the window holds: your messages, model answers, system prompt, `CLAUDE.md`, tool definitions, loaded skills, and **all command outputs** the agent produced.

Heavy consumers:

- Verbose tool output / stack traces.
- Application logs fetched with `tail` or `journalctl`.
- Large JSON/YAML files read entirely.
- MCP tool definitions when several servers are connected.

> [!tip] Inspect usage
> Run `/context` occasionally: it shows the split between system prompt, skills, MCP servers, `CLAUDE.md` and the conversation.

## Symptoms of a saturated session

- Model forgets early instructions or mixes unrelated topics.
- Answers become generic, less precise.
- Costs climb (each request carries a heavier conversation).
- Responses slow down.

## How auto-compaction works

When the window nears its ceiling (indicator: `Context left until auto-compact: 23%`), Claude Code **replaces the full history with a model-generated summary** and the session continues. It preserves in principle: decisions made, files touched, errors seen, next planned step, plus the last invocation of each used skill (≈ 25 000-token budget overall).

Two limits:

1. **It triggers late** - the bigger the history, the more expensive the summarization itself. A manual `/compact` earlier on a smaller history is cheaper.
2. **You do not control what is kept** - mixed-topic sessions (debug → docs → implementation) risk having what matters diluted or dropped.

> [!note] Skills after compaction
> Old skills can be dropped during compaction. If one is essential, re-invoke it explicitly afterwards.

## Using compact manually

```
# Generic compaction
/compact

# Directed compaction - the directive weights what is retained
/compact Focus on architecture decisions and the database schema
```

**Best moment: a phase change.** Example - bug hunt finished, moving to documentation:

```
/compact Keep only the final API behavior, endpoint names, and the error cases to document. Forget the debug attempts.
```

More directive patterns:

```
/compact Conserve all decisions made on `src/auth/` and forget the rest.
/compact I must be able to resume writing the Dockerfile with no extra context.
/compact Keep the error messages encountered and the workarounds applied.
```

> [!important] What a directive does (and does not do)
> The directive only shapes **what the model remembers from the past**. It is not a roadmap for the upcoming work.

## compact vs clear

| Command | Effect | When to use |
|---------|--------|-------------|
| `/compact` | Summarizes history, keeps continuity | Same topic, but the session got too heavy |
| `/clear` | Deletes history entirely, fresh start | Total topic change, new project |

Decision rule: *do I still want Claude to remember anything from before?* Yes (even partially) → `/compact`. No → `/clear`, which costs nothing while `/compact` pays to summarize everything. `/clear` keeps the system prompt, `CLAUDE.md`, skills and configured MCP servers.

## Default directives via CLAUDE.md

A default compaction directive can live in the project's `CLAUDE.md` - Claude Code applies it to every compaction (manual without directive or automatic):

```markdown
# Compact instructions

During compaction, prioritize:
- architecture decisions validated by the user
- modified file paths and the reason for each change
- build/test commands that work
Forget:
- abandoned attempts
- verbose tool output
```

> [!warning] Keep CLAUDE.md lean
> The file is loaded into context at every session start - every line costs permanently. One concise directive beats three detailed paragraphs.

## Key takeaways

- Let auto-compaction handle short, linear sessions.
- Trigger `/compact` yourself at **phase changes** or when you want control over what is kept.
- Use `/clear` when nothing from the past matters - it is free.
- Context management is one of the most underrated skills for daily agent use; a 10-second `/compact` can extend a session's usefulness by hours.
