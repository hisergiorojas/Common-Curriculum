---
name: astra-review-cycle
description: Run a second-reader loop with Astra over a piece of work before it reaches anyone. Use when Sathya says "Astra review cycle", or asks for Astra to review or be a thought partner on something. Born 20 Sep 2026 from the ladder loop, named by Sathya the same day.
---

> **This is a copy.** The original skill file lives in a private repo, executive-assistant (Alan). This copy was made on 5 December 2026 so that the team can read it here. The original may have changed since then. The `references/rules.md` file that it mentions is not copied.

# Astra review cycle - the checks to run on each cycle

One screen. Sathya's words that set the cycle, the file roles and the reasons are in `references/rules.md` in this folder - read that once at the start of a cycle, then run this list on the ask, each round and the close. Every line here traces to a section there, named in parentheses. When a rule changes in `references/rules.md`, its test changes here in the same edit (and the other way round).

## Before the timer is set

- The brief names who will read the piece, what it should do for each reader, and quotes Sathya's latest words on its purpose with the date. (Read as the reader first, 1)
- Reviewers are asked to read the piece itself and write an opening reader check before seeing any item list: what the reader takes away, why it matters, what supports it, and for samples what a student would copy. (Read as the reader first, 2)

- The work is something a person will act on that Alan wrote alone, and it has not yet reached a student, a funder or the team. (Opening; What goes through the cycle)
- For a graded assignment the ask covers the frames, the per-student evaluation (band, level, the evidence sentence), the frame each student is on, the specific sentence and the points - not only the words. (What goes through the cycle)
- A request entry is in `review-responses.json` with `kind: "review-request"`, `to: "astra"` and id `<date>-alan-request-<slug>`. (The files, and who owns each)
- Where the ask needs more than a paragraph, an ask file sits next to the work with what to read, the state of the work and numbered points for a second reader, and the request entry points at it. (The files, and who owns each)
- The numbered points name where Alan actually doubts himself; the ask is not a general request to review. (Running it, 1)
- The ask says what is deliberately unfinished and why. (Running it, 1)
- The ask sets this cycle's reasoning prefixes (for feedback: `frame:F<n>`, `assign:<uid>`, `points:<uid>`, `specific:<uid>`, `process:`) and asks Astra to close each round with a review whose reasoning starts `<slug> round <n> reviewed`. (Running it, 2)
- The one-screen state file exists (`fall-2026-students/FEEDBACK-LOOP.md` for feedback, `ladders/REVIEW-LOOP.md` for ladders) and shows the round, what changed, what is open and rounds used. (The files, and who owns each)
- A timer is set to check `reviews.json`. (Running it, 3)

## On every round

- The central claim or headline was checked first, and every "keep" on a central line carries a one-sentence reason for the reader; a settled rule that works against the reader has gone to Sathya as a question. (Read as the reader first, 3)
- Wording, consistency and technical checks came after the shared reader check, which every reviewer did. (Read as the reader first, 4)

- The `reviews.json` entry count is recorded at each check. (Running it, 3)
- `reviews.json` has only grown; Alan has not edited it. (The files, and who owns each)
- Every review has a response in `review-responses.json` with `status` incorporated / declined / open and what changed. (Running it, 4)
- Each revision carries a new draft number (`frames-draft-2.json`, `ladder ... draft 3`). (Running it, 5)
- The state file was replaced, not appended, for this round. (The files, and who owns each)
- A review that turns on something only Sathya can settle (what a grade band is worth, whether a class-wide gap belongs in an individual note, whether silence is the right answer) is answered as open, put to Sathya, and the response says so; the rest of the cycle is not held for it. (What Sathya decides, and what Astra decides)
- No single disagreement has passed 5 exchanges; one that survives 5 has gone to Sathya with both positions stated plainly, and the cycle has moved on. (Running it, 6)

## Closing

- Every reviewer has re-read the assembled wording top to bottom as one piece, plus any example right next to it, before the agreed file. (Read as the reader first, 5)

- Nothing is open. (Running it, 7)
- A final response entry tells Astra plainly that the cycle is closed and she can switch off her 5-minute timer. (Running it, 7)
- The state file says closed, and Alan's own timer is stopped. (Running it, 7)
