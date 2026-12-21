---
commit_ref:
title: "Check if prev link matches"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id:
action: implement
state: draft
date_completed: YYYY-MM-DD
harness:
provider:
model:
sandbox:
input_tokens:
output_tokens:
---

# Check if prev link matches

Note: @Clanker refers to the "ai agent" (you) who is working on this prompt file.

@Clanker when working on this prompt file, make sure to:

- Read the `AGENTS.md` to get an understanding of the project
- Read task section and prepare a list of todos

@Clanker When task is completed set frontmatter state to review. If you have access to session info add token count and session id. Prompt the author to verify the results.

## Task

The `prev:` frontmatter points to the entry that lists the entry in the extensions table.

Check if the `prev:` is correct. Here is an example:

`Account Followup Email From.md` points to `prev: ./invoicing-followup` which is `Invoicing Followup.md`.
`Invoicing Followup.md` has `extensions: true` and the list has `Account Followup Email From` on line 22.

## Worklog

@Clanker Add a summary here once the task has been completed.

@Clanker If author confirms results set frontmatter state to completed, otherwise to cancelled. Update frontmatter fields and if you have access to session info update token count. Finally, update the changelog with the most important changes.
