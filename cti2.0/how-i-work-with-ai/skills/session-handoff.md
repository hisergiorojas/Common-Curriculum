---
name: session-handoff
description: Run at the start of every CoWork session in any project that mounts cowork, at every mid-session checkpoint, and at session end. Keeps the two-machine setup in sync and prevents context loss between Sathya's laptop and desktop.
---

> **This is a copy.** The original skill file lives in a private repo, cowork. This copy was made on 5 December 2026 so that the team can read it here. The original may have changed since then. The `references/rules.md` file that it mentions is not copied.

# Session handoff - the checks to run at start, checkpoints and end

One screen. The steps, the `HANDOFF.md` shape and the reasons behind them are in `references/rules.md` in this folder - read that once at session start, then run this list at each moment below. Every line here traces to a section there, named in parentheses. When a rule changes in `references/rules.md`, its test changes here in the same edit (and the other way round).

## At session start

- This project's `HANDOFF.md` was read, and its Last session date and Next step line were given to Sathya in one sentence. (At session start, 1-2)
- If that date contradicts what Sathya says happened more recently elsewhere, the reply says so plainly, and work does not go ahead on the stale context. (At session start, 3)

## At every checkpoint (a task completed, a decision made, the next step changed, a deliverable produced)

- A short note is in the repo-root `inbox/`, in the shape in `inbox/README.md`, with its `board:` block filled (goal, row id, status, next, due), and saved. The status is never `done` unless Sathya said so in this chat. (During the session - checkpoints)
- `HANDOFF.md` was not edited mid-session. (During the session - checkpoints)
- Each loose end (an idea floated, an offer he did not answer, something awaiting his yes, a decision that must land elsewhere) has one dated line in root `PENDING.md`. (During the session - checkpoints)

## At session end

- A chat that is not the orchestrator wrote a final inbox note with its board block and left `HANDOFF.md` and the Operating Board alone. (At session end, 1)
- The orchestrator chat applied the notes' board blocks to the Operating Board after Sathya's yes, deleted notes per the inbox README, then replaced `HANDOFF.md` in the shape: title, Last session, Next step (one, then at most two more), Open decisions (his), Last seven days (one line per day), Where things live. (At session end, 1)
- `HANDOFF.md` has no stacked dated bullets, and a day's line was rewritten rather than added to. (At session end, 1)
- `HANDOFF.md` is under about 700 words; if it was cut down, the old text is in `<project>/archives/HANDOFF-through-<date>.md`. (At session end, 1)
- Anything worth keeping beyond seven days is in the project's record or project memory (a decision) or `PENDING.md` (a loose end), not a handoff line. (At session end, 1)
- Loose ends from the session sweep are appended to root `PENDING.md`, one dated line each. (At session end, 2)
- Nothing private is in the folder, and anything durable is promoted or stubbed. (At session end, 3)
- Files are saved, and no git command was run from the sandbox. (At session end, 4)
- The close is the step 5 line saying the helper will sync it; if the helper is down (no recent `auto-sync` commits in `git log`), Sathya gets the Terminal commands instead. (At session end, 5)
