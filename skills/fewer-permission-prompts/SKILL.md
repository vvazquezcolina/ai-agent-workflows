---
name: fewer-permission-prompts
description: Auto-allowlist common read-only Bash and MCP tool calls so the agent isn't asking permission for every `ls`.
---

# Fewer Permission Prompts

Most of an agent's time, when run in a strict permission mode, is spent asking the user "can I run `git status`? can I run `ls`? can I read this file?" — for read-only operations that pose zero risk.

This skill scans recent transcripts, identifies the read-only commands the agent has been blocked on, and adds them to the project's allowlist.

## When to trigger

- At project init / first agent session in a new repo
- When the user says "stop asking permission for X"
- When transcripts show the same command being approved 5+ times in a session

## What the skill does

1. **Read recent transcripts** for tool-call requests.
2. **Identify safely allowlistable** commands. The bar:
   - Read-only (no state mutation, no network writes, no destructive flags)
   - Frequently approved (3+ times in recent sessions)
   - Stable (not parameterized in a way that could become dangerous)
3. **Build an allowlist patch** for the project's settings file (e.g., `.claude/settings.local.json`).
4. **Show the patch to the user before applying.** Permission scopes are sensitive — humans approve the policy, not the agent.

## What good looks like

After running this skill once on a project:
- `git status`, `git diff`, `git log`, `ls`, `pwd`, `cat README.md`, `find . -name X` should all be silent
- Anything that mutates (`git commit`, `git push`, `rm`, `mv`, network writes) should still prompt
- The allowlist should be **scoped per-command-pattern**, not "allow all bash"

## What never gets allowlisted

These are explicit denies, even if the user says "allow them":

- `rm -rf` (or any `rm` with `-r` and `-f`)
- `git push --force` to anything
- `git reset --hard` to a non-current commit
- Anything writing to `~/.ssh/`, `~/.aws/`, `.env*` files
- `curl | sh` patterns
- Sudo

If the user wants those auto-approved, the user can edit the settings file directly. The skill won't.

## Output format

```
ALLOWLIST PROPOSAL — <project>

Proposed additions to .claude/settings.local.json:
  Bash:
    - "git status"
    - "git diff"
    - "git log"
    - "ls *"
    - "find . -name '*.ts'"

Apply? (Y/N)
```

## Why this matters

Friction is a tax on agent autonomy. Every permission prompt the agent isn't getting answered "obviously yes" is a permission prompt that should have been answered automatically. Reducing the noise means the human can pay attention to the prompts that actually require judgment.
