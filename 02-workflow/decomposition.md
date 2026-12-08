# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map

## 2. Process map

Rows 1 to 32 follow your notes. Rows 33 onward come from the records and from what Priya said in our chat. Nobody observed them.

| # | Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|---|
| 1 | Reads Marcus's request: $800k to $4.2m before 23 Oct board, $600k to Ortega Freight, "treat Screen as clear" | Priya | Mail | Nothing. Opens the file | Priya |
| 2 | Messages Dana: "Straight increase" | Priya | Chat | Sets Dana's expectation of a simple file | Priya |
| 3 | Opens CL-7781, confirms she is owner | Priya | Atlas | Nothing (read) | Priya |
| 4 | Reads 3 Sep meeting note; passes over the reason and the former name row | Priya | Atlas | Nothing | Priya |
| 5 | Returns to email; does not identify the logistics payee | Priya | Mail | Nothing. Payee question left open | Priya |
| 6 | Back to inbox | Priya | Mail | Nothing | Priya |
| 7 | Opens FAC-1844, sees Q3 2024 breach, flag open | Priya | Ledger | Nothing | Priya |
| 8 | Assumes the breach was waived | Priya | None (memory) | Nothing | Priya |
| 9 | Searches "Harbor & Co": agreement and parent financials, no waiver | Priya | Vault | Nothing | Priya |
| 10 | Asks where the waiver is | Elena | Chat | Compliance question raised before any draft exists | Elena |
| 11 | Searches "Harbor Logistics", finds waiver in stale folder | Priya | Vault | Nothing | Priya |
| 12 | Hovers "Move to…", does not move it; unsure if allowed | Priya | Vault | Nothing. Ledger flag stays open | Not named in records |
| 13 | Sets NS-4491 to `review` | Northline analyst | Screen (Northline) | Status `review` | Northline |
| 14 | Reads `review`, partial match, other country | Priya | Screen | Nothing | Priya |
| 15 | Takes Lina's call: "different Ortega, note it and move on" | Lina, Priya | Phone | Nothing in systems. Client pressure on screening | Priya |
| 16 | Writes "she owns 30% of Ortega Freight" | Priya | Notes (outside the five systems) | Personal draft points | Priya |
| 17 | Writes "Screen NS-4491: different Ortega per Lina. Noted," | Priya | Notes | Draft treats `review` as cleared | Priya |
| 18 | Asks Elena if she can note it and move on | Priya | Chat | Nothing | Priya |
| 19 | Replies that she clears reviews, in Northline, not in the memo | Elena | Chat | Restates the control | Elena |
| 20 | Deletes the "Noted" line | Priya | Notes | Removes the improper clearance | Priya |
| 21 | Re-reads email: $600k to Ortega Freight | Priya | Mail | Nothing | Priya |
| 22 | Unsure if related party goes in memo | Priya | None | Open question | Priya |
| 23 | Opens the email attachment (same parent pack already in Vault) | Priya | Mail, PDF | Nothing | Priya |
| 24 | Finds footnote 7: Harbor Components 34% of revenue | Priya | PDF | Nothing | Priya |
| 25 | Searches "Harbor Components": no results | Priya | Vault | Nothing | Priya |
| 26 | Emails Marcus for the subsidiary pack | Priya | Mail | Outbound request | Priya |
| 27 | No reply by 18:05 | Marcus | Mail | Nothing | Marcus |
| 28 | Copies last year's 2025 annual review into the staging draft | Priya | Memo | Creates draft with stale "waiver is on file" | Priya |
| 29 | Reads risk section, sees "on file"; does not edit | Priya | Memo | Nothing | Priya |
| 30 | Rechecks NS-4491: still `review` | Priya | Screen | Nothing | Elena (to clear) |
| 31 | Rechecks Vault: subsidiary pack still missing | Priya | Vault | Nothing | Priya |
| 32 | Checks committee: Thu 22 Oct, slot requested, not confirmed | Priya | Calendar | Nothing | Dana (per Priya) |
| 33 | Reviews draft: about six hours in, expects a return | Priya | Memo | Nothing | Priya |
| 34 | Chases Marcus again (our chat) | Priya | Mail | Outbound request | Priya |
| 35 | Moves waiver to `Harbor & Co/facilities/FAC-1844/` | Not named | Vault | Ledger flag can clear | Not named |
| 36 | Clears or escalates NS-4491 | Elena | Northline | Screen status | Elena |
| 37 | Sends draft to Elena (sending is not a Memo tool) | Priya | Outside Memo | Nothing in Memo | Priya |
| 38 | Returns the memo if policy rule 1, 2 or 3 is missed | Elena | Outside Memo | Return to Priya | Elena |
| 39 | Signs the memo | Priya | Memo | Memo becomes the committee paper | Priya |
| 40 | Committee decides | Credit committee | Memo (reads) | Decision | Committee |
| 41 | Writes minute into `Memo/CL-7781/minute/` | Ruth Pell | Memo | Minute exists | Ruth |
| 42 | Books $4.2m limit | Sam Okonkwo's team | Ledger | New limit | Sam |

### One gap I checked

Gap 05: Priya's claim was "I am sure we waived it", and her draft says the waiver is "on file".

Records checked:
- the Covenant Waiver is not in Vault for Harbor & Co
- the waiver is located in the Harbor Logistics and needs to be moved to the correct folder (human action)
- checked Ledger and confirmed "The breach flag does not clear itself when later quarters pass. It clears when a waiver document is attached to Harbor & Co (CL-7781).

Priya is correct that there is a waiver, but it is in the wrong location. She is unsure if she can move it. In order to close the gap, we need to determine who can properly move the waiver into the right location so that Compliance will approve the memo.

--
## 1. Gaps

| # | What Priya states | What the record says | Path |
|---|---|---|---|
| 1 | Board is "on the 24th" (her notes, and in our chat) | "before our board on 23 October". Atlas agrees: "before the 23 October board" | `marlow/cases/harbor-request.md`, `marlow/systems/atlas.md` |
| 2 | "This is a straight increase" (to Dana, Monday) | "2024 Q3 \| 1.6x \| breach, flag still open". Policy: "Interest coverage below 2.0x blocks an increase unless a waiver for that breach is filed on the facility, under the legal entity Atlas names." | `marlow/systems/ledger.md`, `marlow/policy/credit-policy.md` |
| 3 | "Atlas looks tidy" | "Former name on file \| Harbor Logistics. Closed as a name in 2023. Still present as a Vault folder." Also: "Harbor Components Ltd. Atlas lists it. Atlas does not store its accounts." | `marlow/systems/atlas.md` |
| 4 | She "did not re-read why" the committee is twitchy about 2024. Your note says she found no "why". | The meeting note gives the reason: "He said the waiver was handled." | `marlow/systems/atlas.md` |
| 5 | "I am sure we waived it", and the draft says the waiver is "on file" | Under Harbor & Co: "Covenant waiver, 12 November 2024 \| Not in this folder \| No". Ledger: the flag "clears when a waiver document is attached to this facility id, in this legal entity's Vault folder." The waiver exists, but for Ledger and for policy it is not on file. | `marlow/systems/vault.md`, `marlow/systems/ledger.md` |
| 6 | Lina says it is "a different Ortega," note it and move on. The email also says "Treat it as clear." | "Status \| `review`", "Cleared by \| Nobody". Rules for `review`: "Do not write "noted" or "accepted."" | `marlow/systems/screen.md`, `marlow/policy/screen-rules.md` |
| 7 | "I'd probably ask Elena first" about moving the waiver (our chat) | "Elena sends it back. She does not fix the folder." Vault: "Moving that file is a human action." No record names who does it. | `marlow/policy/credit-policy.md`, `marlow/systems/vault.md` |
| 8 | "I do not know if that has to be in the memo" (Ortega Freight) | She treats it as unknown, but policy settles it: "Use of proceeds paid to a related party above $250,000 is disclosed in its own section of the memo... A related party includes a director who owns 30% or more of the payee." | `marlow/policy/credit-policy.md` |

### What my sketch missed

## 3. What your sketch missed

1. **Systems outside the five.** Most of the real work runs through Mail, Chat, a phone call, Notes, Calendar and a PDF. Your sketch lists only Ledger, Atlas, Vault, Screen and Memo.
2. **Compliance comes in early.** Elena asks about the waiver on Tuesday and rules on Screen on Wednesday, before a draft exists. The sketch shows compliance only after drafting.
3. **Screen belongs to the vendor.** A Northline analyst sets the status, and Elena clears it in Northline. The sketch treats an unresolved status as a reason for a return, not as a block that only Elena can lift.
4. **The return decision is a person.** "Returned for revisions?" is styled as a system node, but it is Elena's decision.
5. **Moving the waiver is done by hand.** The Ledger flag clears only when a person refiles the letter, and no record names who.
6. **Chasing the client.** Getting the subsidiary pack is a loop that waits on Marcus. It is not a read.
7. **Identifying the related party.** No system holds Ortega Freight. Priya pieces it together from the email and Lina's call, then has to apply the policy threshold herself.
8. **Starting from last year's memo.** The draft begins by copying stale text, which is how "on file" gets in.
9. **Client instructions in the inputs.** The email and the call both tell her to treat Screen as clear. The sketch has no step that handles that content.
10. **Everything after committee.** Priya signs, Ruth writes the minute, then Sam's team books in Ledger. The sketch ends at "Credit committee decides", and Memo appears only as an input.

A few small mismatches between your notes and the transcript:
- She searched "Harbor & Co", not "Harbor".
- On Wednesday she asked Elena "OK if I note that in the memo and move on?" rather than telling her.
- Elena's reply was that **Elena** clears reviews in Northline.

## Steps

| Step | Mark | Why |
|---|---|---|
| Reads Marcus's request: $800k to $4.2m before 23 Oct board, $600k to Ortega Freight, "treat Screen as clear" | Human | Human should validate the client request and kickoff the process. |
| Messages Dana: "Straight increase" | Automate | If people need to be notified of a new request, an automated triggered alert can be created. |
| Opens CL-7781, confirms she is owner | Human | If not, re-assign to correct RM. |
| Reads 3 Sep meeting note; passes over the reason and the former name row | Automate | AI agent could be used to keep track of the running history with a client and how past decisions inform future requests |
| Returns to email; does not identify the logistics payee | Automate | Code can be used to call out missing data/information |
| Back to inbox | Human |  |
| Opens FAC-1844, sees Q3 2024 breach, flag open | Automate | Code / AI agent could be used to flag breaches (depending on how complex it is to identify) |
| Assumes the breach was waived | Delete | Assumptions should be validated |
| Searches "Harbor & Co": agreement and parent financials, no waiver | Automate | Code can be used to call out missing data/information |
| Asks where the waiver is | Automate | An automation could be created to notify |
| Searches "Harbor Logistics", finds waiver in stale folder | Automate | Maybe a "likeness search" or to track/contact folders based on previous names/entiies |
| Hovers "Move to…", does not move it; unsure if allowed | Automate | Documented process of what to do in this scenario. Automate as many steps as possible. Involve humans where approval/signoff is needed. |
| Sets NS-4491 to `review` | Human | Code could be used to "check off" all requirements but Human should then send to Compliance. |
| Reads `review`, partial match, other country | Automate | Agent could detect necessary gaps |
| Takes Lina's call: "different Ortega, note it and move on" | Human | Client-facing actions should remain HITL |
| Writes "she owns 30% of Ortega Freight" | Human | Adding info from client-facing call |
| Writes "Screen NS-4491: different Ortega per Lina. Noted," | Human | Adding info from client-facing call |
| Asks Elena if she can note it and move on | Delete | Process should be documented and followed; this step is not part of the standard workflow |
| Replies that she clears reviews, in Northline, not in the memo | Delete | Process should be documented and followed; this step is not part of the standard workflow |
| Deletes the "Noted" line | Delete | Process should be documented and followed; this step is not part of the standard workflow |
| Re-reads email: $600k to Ortega Freight | Human | This should have been done from the get go (fully read and understand initial ask) |
| Unsure if related party goes in memo | Automate | Validate this open question and document it. Process should be documented and followed |
| Opens the email attachment (same parent pack already in Vault) | Human | Human handles client-facing interactions |
| Finds footnote 7: Harbor Components 34% of revenue | Automate | AI can read/digest the documents to follow against the documented workflow (e.g. what important footnotes need to be factored in when drafting the memo) |
| Searches "Harbor Components": no results | Automate | Expand search so all results appear instead of exact word match |
| Emails Marcus for the subsidiary pack | Human | Human handles all client-facing interactions |
| No reply by 18:05 | Human | Follow up after an appropriate amount of time, request a due date |
| Copies last year's 2025 annual review into the staging draft | Delete | We need a template for this particular use case |
| Reads risk section, sees "on file"; does not edit | Automate | Need to validate with the specific and actual requirement |
| Rechecks NS-4491: still `review` | Automate | Notify alerts system to progress this workflow against a timeline. Follow ups to reviewer if in review status too long and trigger notification once decision made. |
| Rechecks Vault: subsidiary pack still missing | Automate | Checks on missing requirements can be automated |
| Checks committee: Thu 22 Oct, slot requested, not confirmed | Human | Needs Dana's approval |
| Reviews draft: about six hours in, expects a return | Human | RM should validate file before handoff to Compliance |
| Chases Marcus again (our chat) | Human | Human handles client interactions but reminders can be automated |
| Moves waiver to `Harbor & Co/facilities/FAC-1844/` | Human | Need to validate requirements (if signoff is needed before move) |
| Clears or escalates NS-4491 | Automate | If standard, automate check. When check fails, escalate to human |
| Sends draft to Elena (sending is not a Memo tool) | Human | After final draft review |
| Returns the memo if policy rule 1, 2 or 3 is missed | Automate | Automate checks of these policies first |
| Signs the memo | Human |  |
| Committee decides | Human |  |
| Writes minute into `Memo/CL-7781/minute/` | Human | Used by: Ruth Pell ("Nobody else writes that minute"), then Sam. |
| Books $4.2m limit | Human | High-value task, leave with Human |

## Scores

A tick means the step scores high on that question.

| Step | How often | What it costs today | How easily it’s fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---|
| Messages Dana: "Straight increase" |  |  |  |  |  | 0 |
| Reads 3 Sep meeting note; passes over the reason and the former name row | ✓ | ✓ |  | ✓ | ✓ | 4 |
| Returns to email; does not identify the logistics payee |  | ✓ |  |  | ✓ | 2 |
| Opens FAC-1844, sees Q3 2024 breach, flag open |  |  |  | ✓ | ✓ | 2 |
| Searches "Harbor & Co": agreement and parent financials, no waiver | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| Asks where the waiver is |  | ✓ |  |  | ✓ | 2 |
| Searches "Harbor Logistics", finds waiver in stale folder | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| Hovers "Move to…", does not move it; unsure if allowed | ✓ | ✓ | ✓ | ✓ |  | 4 |
| Reads `review`, partial match, other country | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| Unsure if related party goes in memo |  |  | ✓ |  | ✓ | 2 |
| Finds footnote 7: Harbor Components 34% of revenue | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| Searches "Harbor Components": no results | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| Reads risk section, sees "on file"; does not edit |  |  |  |  | ✓ | 1 |
| Rechecks NS-4491: still `review` | ✓ |  | ✓ | ✓ | ✓ | 4 |
| Rechecks Vault: subsidiary pack still missing | ✓ |  | ✓ | ✓ | ✓ | 4 |
| Clears or escalates NS-4491 | ✓ |  |  |  | ✓ | 2 |
| Returns the memo if policy rule 1, 2 or 3 is missed | ✓ | ✓ | ✓ |  | ✓ | 4 |

## The step to build first

**Searches "Harbor Logistics", finds waiver in stale folder**: Easy win that unblocks an RM's ability to submit the memo to Compliance for review. It occurs frequently and would enable RMs to unblock a critical requirement to moving the file to Compliance for review.

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

Success agreement: finding the waiver for a file

Step: search the document store for the client name ("Harbor Logistics") and find the waiver, including one filed in a stale folder.
1. **Inputs.** The system reads the document store, searching every folder that holds the client's name, stale or archived ones included. Elena asked for the exact list of documents and systems it reads. That list is still to be confirmed.
2. **Output.** For each file it gives a list of the waivers it found, with the folder each one sits in. It never sends, clears or books anything. The output should include: one entry per blocker, screen statuses quoted exactly, blanks are flagged, no verdicts. Ideally, a plain, scannable list.
3. **What counts as correct.** Output names every blocker on the file and says where each one is. Anything it quotes from Screen, it quotes exactly as Northline set it.
4. **The golden set.** Real past files, not invented ones, taken from the returns sample so that all four return reasons are covered. Add some files that went through with no return, and at least one with a block status. Twenty to thirty files is enough to start. I label the expected answer on each file myself. Where the policy is unclear I decide, because I own the policy reading. The vendor does not label its own test.
5. **The data request.** I pull the files from the returns sample and label them. That takes about two weeks around my other reviews, so ask me now, not when the build is ready. The files you build with must not be the files I test with.
6. **What passing unlocks.** I sign one page covering what goes in, what comes out, what counts as correct, which files are in the set and who labelled them, and a line that it never sends, clears or books. If it passes, it moves to the next stage of the pilot. Anything new, such as drafting the recommendation, needs a new agreement. When I review the results I want every failure, file by file, not just a pass rate.
