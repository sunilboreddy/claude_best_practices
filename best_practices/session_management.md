# Session Management

How to get the most out of Claude Code sessions for data engineering work.

---

## When to start a fresh session

Start a new session when:
- Switching to a different project or repo
- Starting a genuinely new task after completing one
- The current session feels slow or Claude is losing track of context
- You've used `/compact` and the summary feels incomplete

Do NOT start a new session just because a task is large — work through it in one session
with good checkpointing.

---

## When to use /compact

Use `/compact` when:
- The conversation is long and mostly resolved context (e.g. debugging is done, now building)
- Claude is referencing old, superseded approaches
- You're about to start a new phase of work within the same repo

After `/compact`, verify Claude still knows the key project context by asking:
"What are the naming conventions in this project?" or "What warehouse are we targeting?"

---

## Structuring a session for long tasks

1. **Open with context**: let Claude read CLAUDE.md automatically (it will if present)
2. **State your goal clearly**: one sentence on what you want to accomplish this session
3. **Checkpoint at natural breakpoints**: after each discrete task, confirm the output before moving on
4. **Use /compact before pivoting**: if you've finished one workstream and are starting another

---

## When to open a new session per repo

Each Claude Code session is scoped to a working directory. Best practice:
- One session per active repo
- Start a new session each time you return to a repo after a break
- Do not try to manage multiple repos in one session

---

## Handling interrupted sessions

If a session ends mid-task:
- Read the relevant files before starting fresh — don't rely on session memory
- Check `git diff` to see what was actually written
- Re-state your goal; don't assume Claude remembers where you were

---

## Signs a session has gone stale

- Claude asks questions that CLAUDE.md already answers
- Claude reverts to generic SQL instead of warehouse-native functions
- Responses are getting slower or more verbose
- Claude suggests an approach you already rejected earlier in the session

When you see these signs: use `/compact` or start fresh.
