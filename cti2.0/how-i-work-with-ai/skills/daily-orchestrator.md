---
name: daily-orchestrator
description: Sathya opens a chat to plan and orchestrate his working day - he names the day's focus, wants it sequenced, and wants prompts he can take to parallel chats where the work happens. Use when he says planning chat, orchestration chat, "organize my day", or lists several pieces of work for today. The morning-sweep skill answers "what needs me"; this one runs the day once he has said what it is.
---

> **This is a copy.** The original skill file lives in a private repo, executive-assistant (Alan). This copy was made on 5 December 2026 so that the team can read it here. The original may have changed since then. The `references/rules.md` file that it mentions is not copied. 2 lines about personal reminders were left out.

# Daily orchestrator - the checks to run before the day plan reaches Sathya

One screen. The sequencing rules, the prompt contents and the dated "Observed" log are in `references/rules.md` in this folder - read that once when the planning chat opens, then run this list on the day plan, each prompt and the tracking list. Every line here traces to a section there, named in parentheses. When a rule changes in `references/rules.md`, its test changes here in the same edit (and the other way round).

## Opening the day

- `cowork/AGENT.md`, the newest notes in `cowork/inbox/` and any `FINAL-REVIEW.md` waiting for him have been read, and today's calendar too. (Opening the day, 1-2)
- Anything a meeting needs from him is set as a deadline inside the day. (Opening the day, 2)
- The new inbox notes' `board:` blocks were read, and the board changes were put to Sathya in one list (row · old → new status · next) before anything else; on his yes the board was updated and republished. (Opening the day, 1a)
- The day is said back in a few lines - block, item, why there - and the reply asks one question, the one that settles the order. (Opening the day, 3)
- This chat has not graded, drafted, browsed Canvas or designed a task. (Opening)

## On the sequence

- The Next two weeks tab lists each item on its start day from the lead times, two weeks ahead; no start day falls on a class day or inside a run of meetings. (Planning backward from due dates)

- At most two chats run at a time; three only when they share a course and a kind of thinking. (Sequencing rules)
- No pair holds two items that each need his judgment on something new; the good pair is one item that needs his head and one that runs without him. (Sequencing rules)
- Morning open blocks hold the item that needs the most judgment; after a class or a run of meetings, only review of something already built, or nothing. (Sequencing rules)
- An item with a meeting deadline sits before that meeting with margin. (Sequencing rules)
- No prompt exists yet for an "if time permits" item unless a block has opened. (Sequencing rules)
- When he reports an item done, the reply names the next one; an off-list start is named once, with the question whether it replaces an item or waits. (Sequencing rules)
- A paper-and-pen suggestion comes before a chat is opened, not in the middle of one, on one of the listed occasions, with the question to take to paper in one line. (Paper and pen)

## On every parallel-chat prompt

- It reads in about a minute. (Prompts for parallel chats)
- It states the outcome and the done-condition. (Prompts for parallel chats)
- It gives the starting files as paths, not pasted content. (Prompts for parallel chats)
- It names the skills and review stages the item goes through. (Prompts for parallel chats)
- It says what waits for his review, and that nothing reaches students or Canvas before it. (Prompts for parallel chats)
- It names who does the mechanics: Opus for pulls, browsing and Canvas entry at human pace; student-facing words and judgment on student data stay with Fable. (Prompts for parallel chats)
- It carries the board row id, and closes with: write an inbox note with the `board:` block at each checkpoint (shape in `cowork/inbox/README.md`), never mark your own work done, do not edit HANDOFF or the board. (Prompts for parallel chats)
- Where he asked for reusable rules, it asks for the general rule first and this week's instance second, in the file that already owns those rules. (Prompts for parallel chats)

## Tracking and closing

- The list has item, chat and stage, with stages from the set given (graded items: the five grading-loop stages), and appears in a reply only when it changed. (Tracking)
- The inbox board blocks were checked before asking him what happened; he was not asked to report status the notes already give. (Tracking)
- The closing inbox note has what moved, what waits on whom, what carries to tomorrow and his corrections to the orchestration. (Closing the day)
- Anything the rules did not predict has a dated line under "Observed"; no rule was edited the same day. (Improving this skill)
