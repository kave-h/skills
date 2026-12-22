---
name: handoff
description: Handoff - save the state of the current work so a new session can continue it. Use when the user asks for a handoff, or asks to save the status or the work to continue later or in another session.
argument-hint: "[focus of the next session]"
---

Write a handoff so a fresh agent, with none of this conversation's context, can continue the work.

Next session's focus (may be empty): $ARGUMENTS
If given, tailor the handoff to it and leave out anything irrelevant to it.
If this session has more than one open work and it is not clear which one to hand off, ask first.

## 1. Find the handoff of this work
One work has one handoff. Look in `~/.claude/handoffs`, `~/projects/handoffs` and the memory notes
(`~/.claude/projects/*/memory`, a name or a `MEMORY.md` line with "handoff" or "START HERE"), and
search them for this work's PRs, branches, worktrees and work items.

- **Same work**: rewrite that file or note to what is true now, in the format below. First copy the
  old version to its support folder (step 2) as `<date>-old.md`, so nothing is lost. Go through
  every old open item, question and urgent item: finished or dropped goes out, the rest goes in
  `waiting` or `later`, also when you cannot check it now. Keep the decisions and dead ends that
  still apply. Correct its line in `MEMORY.md`.
- **Other work on the same branch, worktree or PR**: write in both which one does what.
- **None**: create `~/.claude/handoffs/<YYYY-MM-DD>-<repo-or-topic>-<short-slug>.md`, outside the
  workspace.

If another note states something that this session proved wrong or finished, correct only that line.

## 2. Save what only this session has
The next session cannot see this chat, and scratchpad and `/tmp` files disappear. Copy what it needs
(the plan the user approved, scripts, results, drafts, long commands) to the support folder
`~/.claude/handoffs/<name of the handoff or note>/`, and link it there. Link things that already have
a lasting place, such as PRs, docs and committed files; do not copy them. If a job still runs in the
background, say what it does and where its result will be.

## 3. Write the Continue block
Every handoff, file or memory note, starts with this block (after the frontmatter, if there is
one). The user's sessions page shows it as a card, and shows nothing else from the file. Keep
the two comment lines and the field names exactly as they are here:

```
<!-- continue -->
title: <short name of the work>
repo: <folder name under ~/projects/repos, the repo of `next`>
status: open
saved: <YYYY-MM-DD, today>
next: <the one next step>
waiting:
- <a decision, approval or action that only the user can give; urgent first, with the date if there is one>
start: <~/folder to start in> | <first prompt of the new session>
later:
- <when, and what: a step after the next one, in order>
- <when, and what> | <~/folder to start in> | <first prompt>
done:
- <a finished result, with its PR number or tag>
rules:
- <a limit or correction from the user that still applies; the newest one wins>
<!-- /continue -->
```

- Required: title, repo, saved, next and start. Leave out empty lists.
- One line per item, at most 300 characters, in plain English.
- `next`: the true first step. If a check or an answer must come first, that is `next`. If you can
  choose, take a step that can start without an answer.
- `waiting`: only what the user must still decide or do. Work that the user parked ("later", "not
  now") goes in `later`, without a new question.
- `start`: exactly one, and it does the `next` step. The user must never have to choose between
  commands.
- `later`: say when each step comes ("After you answer (a): ..."). Put small items together in one
  line that names their section in the text. Add a folder and a prompt only when the step must start
  in another folder than `start` (for example, hooks load only from the folder where the session
  starts).
- A prompt must be enough for a new session: name the memory note if that folder's project loads
  it, else give the full path of this handoff. No `|` in the text or the folder.
- The block goes on a web page (private to the user): no customer data, secrets, emails, person
  names (use a role or team), IP addresses, or subscription or tenant IDs.
- When all the work is finished, set `status: done`.

## 4. Write the details
Use these sections below the block; omit any that would be empty. The reader has the block: add what
it does not say, do not say it again.
- **Goal**: the main result, who will use it, and why. Link the newest plan the user approved, and
  say which older plan it replaces.
- **Context**: absolute repo path(s), branch, HEAD SHA, and what uncommitted changes, stashes and
  draft PRs contain.
- **Current state**: what is done, what is in progress.
- **Decisions**: choices made and the reason for each, including options rejected.
- **Dead ends**: approaches tried that failed, and why, so they aren't retried.
- **Next steps**: `next` and `later` in the same order, with how to do each step, what it needs
  (login, VPN, permit) and how to check the result. If `next` waits for somebody, say what can be
  done meanwhile.
- **Open questions**: the options and your recommendation for each question in `waiting`.
- **References**: PRDs, plans, ADRs, issues, PRs, commits: link by path or URL.
- **Suggested skills**: only skills from your available-skills list, each with when to use it.

Mark any claim you did not verify against a file or command output as *(unverified)*.
Redact secrets, credentials, tokens, personal data, and customer data, also in copied files.
Be concise: the next agent can read files; give it pointers, not copies.

## 5. Check it against this chat
Read the handoff again, then go through the user's messages in this chat. It is ready when:
- every request, answer and correction is done, or is in the handoff; an answered question is no
  longer open;
- every plan and file that the next session needs is linked, and every link points to a file that
  exists in a lasting place;
- every open question and urgent item in the text is also in `waiting` or `later`;
- `next`, `start` and step 1 of **Next steps** say the same.

## When done
Print the absolute path and the command for `start`, which the user can paste in a terminal:
`cd <folder> && claude '<prompt>'`. If the `sessions-page` skill is in your available-skills
list and the work is in `~/projects/repos`, ask if you should run it now, so the card shows on
the page. The next steps belong to the new session: do not start them here. If the user also asked
for other work, go on with that.
