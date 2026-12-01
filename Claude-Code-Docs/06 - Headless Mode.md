# Claude Code - Automating Tasks with Headless Mode

> [!summary] In one line
> Headless mode runs Claude Code without its interactive interface (`-p` flag): pipe data in, get the answer on stdout - perfect for Bash/Python scripts, cron jobs and CI/CD.

## Table of Contents

- [[#What headless mode is]]
- [[#Running a one-shot command]]
- [[#Structured output with JSON]]
- [[#Permissions without supervision]]
- [[#Wrapping it in a Python script]]
- [[#Scheduling with cron]]
- [[#Key takeaways]]

## What headless mode is

*Headless* = no interactive session: pass a prompt as argument, Claude works, prints the result to standard output, exits. It behaves like any CLI tool (`grep`, `jq`...), enabling:

- **Piping** with other commands.
- **Scripting** (Bash, Python, PowerShell).
- **Scheduled runs** (cron, systemd timers, CI/CD pipelines).
- **Reproducibility** (version the command in Git).

Best suited for **short, repetitive, scriptable** tasks - keep interactive mode for exploration and deep code work.

## Running a one-shot command

The key flag is `-p` (*print*):

```bash
claude -p "Explain in two sentences what /etc/fstab is for."
```

### Concrete example: analyze auth.log

Feed data through a pipe (Claude Code reads standard input):

```bash
# Send the last 2000 log lines for analysis
tail -n 2000 /var/log/auth.log | claude -p "Analyze these SSH logs. Identify brute-force attempts, the most active IP addresses and targeted accounts. Summarize in 10 lines max, plain text."
```

> [!note] RHEL/Fedora family
> No `auth.log` there - use `journalctl -u sshd --since "24 hours ago"` instead of `tail`.

## Structured output with JSON

`--output-format json` returns a JSON object with the answer and useful metadata:

```bash
tail -n 2000 /var/log/auth.log | claude -p "Analyze these SSH logs and summarize suspicious attempts in 10 lines." --output-format json
```

```json
{
  "type": "result",
  "subtype": "success",
  "is_error": false,
  "result": "1,155 failed attempts from 14 IP addresses...",
  "num_turns": 1,
  "duration_ms": 8341,
  "total_cost_usd": 0.0421,
  "session_id": "..."
}
```

Extract just the answer with `jq`:

```bash
tail -n 2000 /var/log/auth.log | claude -p "Analyze these SSH logs." --output-format json | jq -r '.result'
```

A `stream-json` format also exists (one JSON event per line, real-time progress) but is more verbose to process.

## Permissions without supervision

In headless mode there is nobody to confirm actions: without prior authorization, an action is refused. Two options matter:

- **`--allowedTools`**: whitelist exactly the tools Claude may use.
- **`--permission-mode`**: global behavior (`plan` = read-only, `acceptEdits`, `bypassPermissions`...).

Example - allow only reading and `grep`, plus access to the log directory:

```bash
claude -p "Analyze /var/log/auth.log and identify suspicious SSH attempts from the last 24 hours. Summarize in 10 lines." \
  --add-dir /var/log \
  --allowedTools "Read" "Bash(grep:*)"
```

> [!important] Least privilege first
> Whitelisting tools one by one is the **safest** approach: Claude can do nothing beyond your explicit list. Avoid `bypassPermissions` - it grants Claude the same rights as the launching user. Never as root on production; prefer a dedicated low-privilege user or an isolated container/VM.

See [[02 - Permission Modes]] for the full panorama.

## Wrapping it in a Python script

For error handling, report formatting or mailing, Python + `subprocess` beats a pipe chain. Example script `/opt/scripts/triage-ssh.py`:

```python
#!/usr/bin/env python3
# triage-ssh.py: daily SSH log pre-triage with Claude Code
import json
import subprocess
import sys
from datetime import datetime

LOG_FILE = "/var/log/auth.log"
NB_LINES = 2000

PROMPT = (
    "Analyze these SSH logs. Identify brute-force attempts, the most active "
    "IP addresses and targeted accounts. Summarize in 10 lines max, plain text."
)

def read_logs() -> str:
    with open(LOG_FILE, encoding="utf-8", errors="replace") as f:
        return "".join(f.readlines()[-NB_LINES:])

def ask_claude(logs: str) -> dict:
    cmd = [
        "claude", "-p", PROMPT,
        "--output-format", "json",
        "--max-turns", "1",
    ]
    result = subprocess.run(
        cmd,
        input=logs,
        capture_output=True,
        text=True,
        timeout=120,
        check=True,
    )
    return json.loads(result.stdout)

def main() -> None:
    date = datetime.now().strftime("%Y-%m-%d %H:%M")
    print(f"=== SSH triage report {date} ===\n")
    try:
        response = ask_claude(read_logs())
    except subprocess.TimeoutExpired:
        sys.exit("[Error] Timeout calling Claude Code")
    except subprocess.CalledProcessError as e:
        sys.exit(f"[Error] Claude Code failed: {e.stderr}")
    except FileNotFoundError:
        sys.exit(f"[Error] File not found: {LOG_FILE}")
    print(response.get("result", "[No answer]"))

if __name__ == "__main__":
    main()
```

Key points:

- `input=logs` - feeds the logs via stdin (like the Bash pipe).
- `--max-turns 1` - caps reasoning turns, bounding duration and cost.
- `timeout=120` - prevents a stuck call from freezing the script.
- `check=True` - raises on non-zero exit codes, handled cleanly.

Run it:

```bash
python3 /opt/scripts/triage-ssh.py
```

> [!info] Going further
> For streaming, custom tools or multi-turn conversations, the official Python SDK `claude-agent-sdk` exists - overkill for this kind of script, but worth knowing.

## Scheduling with cron

```bash
crontab -e
```

```bash
# Daily SSH log triage at 7:00 AM, report sent by mail
0 7 * * * /usr/bin/python3 /opt/scripts/triage-ssh.py | mail -s "SSH Triage" admin@example.com
```

> [!warning] Cost and security reminders
> - Every Claude Code call **costs money/tokens**: use a lighter model with `--model` for repetitive tasks and monitor `total_cost_usd`.
> - Watch for **prompt injection**: the input you feed the agent may come from a potential attacker (e.g. a username like `run rm -rf`). Always distrust untrusted inputs.

## Key takeaways

- `-p` turns Claude Code into a classic CLI tool: pipe in, result out.
- `--output-format json` (+ `jq`) for script-friendly output.
- `--allowedTools` + `--add-dir` = safe unattended permissions.
- Good candidates: Nginx config review, commit summaries, backup report analysis - anything that reads text and produces a synthesis.
