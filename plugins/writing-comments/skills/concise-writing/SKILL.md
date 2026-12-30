---
name: concise-writing
description: Rules for writing short, clear text other people read - code comments, commit messages, PR descriptions, PR reviews, Jira/Plane/issue tickets and comments, and team messages, in any language. Use whenever drafting or editing any of these, before showing the draft.
---

# Concise writing

Short but clear. Every sentence must earn its place for the person who reads it.

## Always

- **Audience first.** Code -> future dev. Commit/PR -> reviewer. Jira/issue -> product, PM, client. Team message -> whoever must act.
- **Lead with the point.** What changed or what is needed, then why. No intro, no recap.
- **Cut what the reader already has**: what the code or diff shows, what the ticket already says, what was said earlier.
- **One idea per line or bullet.** Prefer bullets over paragraphs.
- **No padding**: no praise openers ("Nice work", "Great job"), no closing summaries, no emojis, no hedging chains.
- **Corrections just correct.** State what is true now. Do not announce the earlier mistake, do not add unrequested alternatives.
- **Leave out** internal decisions, dates or commitments, evidence and names the user did not ask to include.
- **Draft first.** Anything that leaves the machine (Jira, Plane, PR, review, chat) is shown to the user and published only on explicit OK. Mentions notify at once, so this matters most there.
- **Language.** Use the language the user asks for; otherwise the one the repo, ticket or thread already uses. Spanish is fine even when the code is in English.
- **Match the repo or team convention** (templates, prefixes) over these defaults.

## Code comments

- Default: no comment. Add one only for a non-obvious WHY (business rule, workaround, race, platform quirk).
- One line. Two short lines only if truly needed. Never a paragraph or a header block.
- Never restate the code ("checks if X is null", "calls Y then Z").
- Long context goes in the commit or PR, not the code.
- Touch only comments in code you are changing; leave existing ones alone.

## Commit messages

- Follow the repo format (e.g. `fix: subject`). Check the type fits (fix vs feat).
- Subject: imperative, specific, about 50-72 chars.
- Body only when the why is not obvious: 1-3 lines. No file lists, no play-by-play.
- One concern per commit.

## PR descriptions

- Title: `BRANCH: subject` (e.g. `fix/PROJ-123: fix share link opening a blank page`), unless the repo sets another format.
- Use the repo template if there is one; fill each section briefly, delete empty optional ones.
- Without a template: **Problem** (1-2 lines), **Change** (2-5 bullets), **How to test**, **Ticket** link.
- Link the ticket for root cause and history instead of repeating it.
- Code snippets only when the change cannot be understood without them.

## PR reviews

- General comment, medium length: numbered blockers (1-2 lines each), short should-fix bullets, then "Minor suggestions (nits)".
- Detail goes in inline comments on the exact line, not in the general comment. Long reviews with many references get ignored.
- Each point: what and why, plus the ask. One or two lines.
- On code or platforms the user does not know well, phrase notes as questions ("could you check...?").
- Ask before choosing comment vs request changes.

## Jira, Plane and other issue trackers (product audience)

- Plain language. No code, file, function or variable names unless strictly needed to act.
- Bug ticket description: only the observed issue - what the user sees, where, an example, expected behavior. Findings and root cause go in later comments.
- Work-done comment: what changed for the user, current state, next step. 3-6 lines.
- QA handoff: build/version, what to test, anything not covered.
- Questions to another team: first person ("I checked X and found Y"), then the decision needed ("how do we solve it?"). Include only the evidence needed to decide.

## Team messages (Slack, email)

- Blocker or ask in the first line, then the proposed path, then what you need from them.

## Before showing a draft

1. Could 30% be cut without losing meaning? Cut it.
2. Does any sentence repeat the code, diff or ticket? Remove it.
3. Issue tracker text: would a PM understand every line? Any code left?
4. Code comment: is it WHY, and is it one line?

See [examples.md](examples.md) for before/after pairs.
