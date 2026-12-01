# Claude Code - Going Back with Checkpoints and Rewind

> [!summary] In one line
> Claude Code snapshots your files automatically before each turn; the `/rewind` menu restores code, conversation, or both - but it does not track Bash commands and does not replace Git.

## Table of Contents

- [[#How checkpoints work]]
- [[#What is tracked - and what is not]]
- [[#Using the rewind menu]]
- [[#The five actions]]
- [[#Recovering after a clear]]
- [[#Limits of checkpoints]]
- [[#Key takeaways]]

## How checkpoints work

- A checkpoint is created **automatically** every time you send a message and Claude starts working - no action required. It saves the state of your files **before** modification.
- Claude Code keeps the **last 100 checkpoints** per session (oldest are dropped).
- Snapshots survive session resumes: `/rewind` works after `claude --continue`.
- File snapshots are purged during automatic cleanup of `~/.claude/`, about **30 days** after the session's last activity. Adjustable via the `cleanupPeriodDays` setting.

## What is tracked - and what is not

> [!important] The critical limitation
> Only edits made through Claude Code's **built-in file tools** (`Edit`, `Write`, `MultiEdit`, ...) are captured. **Changes made through Bash commands (`rm`, `mv`, `cp`...) are NOT tracked** - they fall outside the checkpointing perimeter.

```bash
# Effects of these commands are NOT captured by checkpoints
rm -rf folder/
mv /home/user/folder1/file.html /home/user/folder2/file.html
cp config.example config
```

After a `/rewind`, files deleted or moved through Bash are **not** restored - Git history (or the trash) is the only safety net then.

## Using the rewind menu

Two ways to open it:

```
# From the prompt
/rewind
```

Or press **Esc twice** with an empty input field (if the field has text, a first double-Esc clears it - the text stays in history, recall it with the up arrow).

The menu lists **the prompts you sent during the session**, newest first - each entry is a restore point. Navigate with **up/down arrows**, pick a point, choose an action.

## The five actions

| Action | Files | Conversation | Typical use |
|--------|-------|--------------|-------------|
| **Restore code and conversation** | restored | restored (original prompt put back in the input) | Result is wrong, start over with a different approach |
| **Restore conversation** | untouched | rewound to the point | Code is fine but the discussion drifted |
| **Restore code** | restored to checkpoint | untouched | A regression was introduced but the thread is still useful for debugging |
| **Summarize from here** | untouched | everything **after** the point is compressed into a summary | Long debug session done - free context, keep the initial instructions |
| **Summarize up to here** | untouched | everything **up to** the point is compressed | Recent exchanges matter, early history is dead weight |

The two summarize options accept guidance in the `add context (optional)` field, e.g. *"Summarize with emphasis on the architecture decisions made."* Original messages remain in the transcript file.

## Recovering after a clear

After a `/clear`, the `/rewind` menu shows an extra entry at the top: **`/resume <session-id> (previous session)`** - selecting it resumes the conversation active before the clear. This entry disappears once you quit Claude Code or resume another session.

## Limits of checkpoints

- **Bash effects escape the radar** (see above): deletions and bulk renames often go through Bash.
- **Subagents**: edits by subagents are generally not captured in the main session checkpoints. Only skills configured with `context: fork` running in the foreground are included. For parallel/background agents, use Git to undo.
- **Your own external edits** (outside Claude Code) are not captured either, unless they touch files already modified by the session.
- **No long-term history**: checkpoints vanish after ~30 days, offer no branching or collaboration.

> [!tip] Good habit
> Create a Git commit **before delegating an important task** to Claude Code - you get a safe return point independent from the session checkpoints.

## Key takeaways

- Checkpoints = fast, in-session recovery; **Git = real version history**. Complementary, not competing.
- `/rewind` or double-`Esc` opens the restore menu with five granular actions.
- Remember the blind spots: Bash commands, subagents, external edits.
- The summarize actions double as a context-management tool (see [[03 - Context Compaction and the compact Command]]).
