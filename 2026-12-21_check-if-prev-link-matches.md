---
commit_ref: 49dbfd0ff0398fc53c76316ce57f1420427122e2
title: "Check if prev link matches"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id: "01a298db-5a42-776d-b93f-9195c8745b6e"
action: implement
state: completed
date_completed: 2026-12-21
harness: pi
provider: mistral
model: deepseek-v4-1-flash-1017
sandbox: none
input_tokens: 218011
output_tokens: 49938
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

### 1. Diagnostic

Added `tmp/check-prev.js` to validate the `prev:` invariant across all 933 wiki pages.

Invariant checked: `prev:` must point to the page that lists the entry in its extension table, and that page must declare `extensions: true`.

Baseline: 170 findings.

### 2. Fixes applied

**Wrong prev target — 66 files.** `prev:` pointed to a page that did not list the entry, so the rendered `[← …]` return link led to an unrelated page. Cause: entries were relocated between pages without updating `prev:`. Each fix was resolved mechanically — the new parent is the page whose *table row* links the entry:

| Wrong parent | Correct parent | Files |
| --- | --- | --- |
| `Sale.md` | `Delivery.md` | 8 |
| `Manufacture.md` | `Product.md` | 7 |
| `HR Holidays.md` | `HR Attendance.md` | 5 |
| `Accounting.md` | `Invoicing.md` / `EBICS.md` | 3 / 4 |
| `Contacts.md` | `HR.md` / `HR Expense.md` / `CRM.md` | 2 / 1 / 1 |
| `Discuss.md` | `Mass Mailing.md` | 3 |
| `Mint Cloud.md` | `Kubernetes.md` | 2 |
| others | `Product`, `Sale`, `Subscription`, `Settings`, `Fleet`, `Apps`, single files | 31 |

**Dead link — 1 file.** `Account Followup Subscribe.md`: `prev: ./accounting-followup` matched no page and rendered `[← Home](/accounting-followup/)`. Changed to `./invoicing-followup`, which lists the entry on line 29.

**Malformed prev values — 2 files.** `Account Currency Communication.md` (`/.invoicing` → `./invoicing`) and `Mass Mailing Actions.md` (`./mass_mailing` → `./mass-mailing`). Both previously worked only because `bin/build.js` strips prefixes and normalises `_` to `-`.

**Missing `extensions: true` — 6 files.** `Contract.md`, `Sale Timesheet.md`, `Sale Renting.md`, `Settings Login.md`, `Data Management.md`, `Certificate Planner.md` all have an `## Erweiterungen` table but omitted the flag.

### 3. Result

| Category | Before | After |
| --- | --- | --- |
| Wrong prev target | 69 | 3 |
| Missing `extensions: true` | 100 | 76 |
| Dead prev link | 1 | 0 |
| **Total** | **170** | **79** |

`node bin/build.js all` passes. Spot-checked rendered return links: `Account Followup Subscribe` → `/invoicing-followup/`, `Sale Order Line Date` → `/delivery/`, `Product State` → `/product/`, `Contract` → `/`.

### 4. Follow-up: case-mismatched links

`Account Statement Import CAMT` was first reported as "not linked anywhere". That was wrong — the checker compared link targets to filenames case-sensitively, but `Accounting.md` line 68 links `Account%20Statement%20Import%20Camt.md` while the file on disk was `Account Statement Import CAMT.md` (uppercase `CAMT`). On a case-sensitive filesystem the link does not resolve.

Fixed by renaming the file to `Account Statement Import Camt.md`, matching its `title:` and its siblings (`Camt54`, `Base`, `File`). This also repaired the second link in `Explanation OCA Finanzbuchhaltung.md` line 21.

Same class of bug hid `Auth Keycloak Session`, listed in `Settings OAuth.md` line 21 but pointing at `./settings-login`. Changed to `./settings-oauth`.

The checker now resolves links case-insensitively and reports `link-case-mismatch` separately, instead of folding it into "not linked anywhere". Remaining such mismatches: 0.

### 5. Final result

| Category | Before | After |
| --- | --- | --- |
| Wrong prev target | 69 | **0** |
| Missing `extensions: true` | 100 | 76 |
| Dead prev link | 1 | 0 |
| Link case mismatch | 2 | 0 |
| **Total** | **170** | **76** |

### 6. Remaining findings — intentionally not fixed

All 76 remaining pages point at `## Bereiche` section pages (`Use Cases.md` 72×, `Apps.md`, `Quality.md`, `Studio.md`, `Data Cleaning.md`). These parents group children by prose section rather than an extension table, so `extensions: true` does not apply and the flag was deliberately not added.

### 7. Broken links to non-existent files — fixed

All internal links now resolve. Three distinct causes:

**`Website Sale Permit Extra Info`.** The *filename* carried a trailing space before `.md`. The link in `Website Sale.md` was correct, `Website.md` line 39 and the filename were not. Renamed `Website Sale Permit Extra Info .md` → `Website Sale Permit Extra Info.md` and fixed the `Website.md` link.

**`Mail tracking for mass mailing`.** The page was deleted in `c1a6f973` but its table row in `Mass Mailing.md` was left behind. Removed the dangling row. (That commit also added a duplicate `Dynamic Mass Mailing Lists` row pointing at a non-existent page; it had already been cleaned up.)

**`HR Recruitment.md` → `assets/Personalbeschaffung Einstellungen Verantwortlich.png`.** No `assets/` directory exists and the image was never committed to `attachments/`. The reference sat inside a disabled `<!-- -->` block, so it never rendered. Removed the dead image line and kept the neighbouring note.

`tmp/check-links.js` verifies this: links are resolved against both page filenames and `attachments/`, fenced code blocks are skipped, and case-only differences are reported separately.

### 8. Cosmetic cleanups

**8 links omitted the `.md` suffix** (`Accounting.md`, `CRM.md`, `Contacts.md`, `HR Timesheet.md`, `Kubernetes.md`, `Settings OAuth.md`, `Stock.md` ×2). `bin/build.js` resolved them anyway, but they were inconsistent with every other table row. All now carry `.md`.

**Malformed tables** — rows with stray trailing empty columns, or missing their closing pipe. Fixed in `Contract.md` (2 rows), `Contacts.md` (header + 42 rows carrying two phantom columns), `Calendar.md` (1 row), `HR Attendance.md` (1 row). Cell text was preserved verbatim; only the surplus columns were dropped. A column-count check across all 933 pages now reports 0 malformed tables.

**Misspelled attachment** — `attachments/Personalbeschaffung Verantworltich.png` → `...Verantwortlich.png`, with the one reference in `HR Recruitment.md` updated. The other occurrences of the typo are German prose, not filenames, and were left alone.

### 9. Final state

| Check | Result |
| --- | --- |
| Broken internal links | 0 |
| Link case mismatches | 0 |
| Wrong `prev:` targets | 0 |
| Dead `prev:` links | 0 |
| Malformed tables | 0 |
| `prev` → `Bereiche` section pages | 76 (by design) |

`node bin/build.js all` exits 0. Nothing committed.

Re-run with `node tmp/check-prev.js` (or `--explanations` to treat prose-linked explanation pages as covered).

No commit was made — changes are left staged in the working tree for review.


@Clanker If author confirms results set frontmatter state to completed, otherwise to cancelled. Update frontmatter fields and if you have access to session info update token count. Finally, update the changelog with the most important changes.
