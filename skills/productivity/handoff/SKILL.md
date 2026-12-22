---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up.
argument-hint: "[focus of the next session]"
disable-model-invocation: true
---

Write a handoff document so a fresh agent with none of this conversation's context can continue the work.

Next session's focus (may be empty): $ARGUMENTS
If given, tailor the document to it and leave out anything irrelevant to it.

## Where
Save to `~/.claude/handoffs/<YYYY-MM-DD>-<repo-or-topic>-<short-slug>.md` (create the directory if needed).
Never save inside the current workspace. Never overwrite an existing handoff.

Exception: if a memory note of this project already tracks this work (its name or its line in
`MEMORY.md` says "handoff" or "START HERE"), update that note instead of making a new file:
write the status at its top, and replace its Continue block.

## Continue block
Every handoff, file or memory note, starts with this block (after the frontmatter, if there is
one). The user's sessions page shows it as a card, and shows nothing else from the file. Keep
the two comment lines and the field names exactly as they are here:

```
<!-- continue -->
title: <short name of the work>
repo: <folder name under ~/projects/repos>
status: open
saved: <YYYY-MM-DD, today>
next: <the one next step>
waiting:
- <a decision or an approval that only the user can give>
start: <~/folder to start in> | <first prompt of the new session>
later:
- <when, and what: a step after the next one, in order>
- <when, and what> | <~/folder to start in> | <first prompt>
done:
- <a finished result, with its PR number or tag>
rules:
- <a rule the next session must follow>
<!-- /continue -->
```

- Required: title, repo, saved, next and start. Leave out empty lists.
- One line per item, at most 300 characters, in plain English.
- `start`: exactly one, and it does the `next` step. The user must never have to choose between
  commands.
- `later`: say when each step comes ("After you answer (a): ..."). Add a folder and a prompt only
  when the step must start in another folder than `start` (for example, hooks load only from the
  folder where the session starts).
- A prompt must be enough for a new session: name the memory note if that folder's project loads
  it, else give the full path of this handoff. No `|` in the text or the folder.
- The block goes on a web page (private to the user): no customer data, secrets, emails, person
  names (use a role or team), IP addresses, or subscription or tenant IDs.
- When all the work is finished, set `status: done`.

## Contents
Use these sections; omit any that would be empty:
- **Goal**: what we are trying to achieve and why.
- **Context**: absolute repo path(s), branch, HEAD SHA, summary of uncommitted changes (`git status`).
- **Current state**: what is done, what is in progress.
- **Decisions**: choices made and the reason for each, including options rejected.
- **Dead ends**: approaches tried that failed, and why, so they aren't retried.
- **Next steps**: ordered, concrete, each one actionable.
- **Open questions**: things only the user can decide.
- **References**: PRDs, plans, ADRs, issues, PRs, commits: link by path or URL; do not restate their content.
- **Suggested skills**: only skills from your available-skills list, each with when to use it.

Mark any claim you did not verify against a file or command output as *(unverified)*.

## Rules
- Redact secrets, credentials, tokens, personal data, and customer data.
- Be concise: the next agent can read files; give it pointers, not copies.

## When done
Print the absolute path and the command for `start`, which the user can paste in a terminal:
`cd <folder> && claude '<prompt>'`. If the `sessions-page` skill is in your available-skills
list and the work is in `~/projects/repos`, ask if you should run it now, so the card shows on
the page. Then stop; do not start the next steps yourself.
