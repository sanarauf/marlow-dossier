# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Write the access boundary.`

## Who holds what

| System | Who holds it | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Onboarding operations, led by Sam Okonkwo. Example: Sam Okonkwo's onboarding operations team. They are the only ones who write to it, and only after a committee minute exists in Memo. | Read access to FAC-1844 for the service account. Example: Read access through ledger.read for the pilot's service account, one facility at a time, and confirmation that the breach flag clears only when the waiver sits in the facility's folder. | ledger.read returns the limit, the outstanding balance, the covenant history and any open breach flags. Example:  The limit, balance and covenant history, and any open breach flag. Here: the Q3 2024 breach at 1.6x against a 2.0x floor, flag still open. |
| Atlas | The relationship data team, with no person named. Each RM is assigned to a client, in this case it would be Priya. | Read access to client records by client id, for the service account svc-onboarding-draft. | atlas.read returns the legal entity, the relationship owner and the last meeting note. |
| Vault | The relationship manager, Priya Shah on this file | Read-only lookup of document paths under both names, Harbor & Co and the old Harbor Logistics folder. It's lookup only, with no access to move files. | vault.lookup returns the folder path and whether the document is filed under the right legal entity. |
| Screen | Northline, a vendor, operates it. Nobody at Marlow. | Read access to the Northline status feed for the client. No write access, because Elena does the clearing. | screen.status returns clear, review or block, plus the match string. |
| Memo | Priya Shah drafts the memo; Ruth Pell records the minute | Ask Priya for permission to create staging drafts in Memo/CL-7781/draft/ only. That means no submit and no minute. | memo.draft creates a staging draft of the committee pack, with the recommendation left blank for Priya. |

## System architecture

Map: my own, 02-workflow/decomposition.md

### Before: my process map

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

### Proposed architecture

A fixed pipeline reads four systems and the request email, checks the file against policy, and writes one staging draft for Priya. It never sends, clears, moves or books anything. Three blocks use a model, 14 are plain code and none are agentic, because the order of steps can be written down in advance.

#### Blocks

Step numbers are the rows in the process map. "Workflow" means workflow with a model step.

| Block | Step | Input | One job | Output | Type | Client system |
|---|---|---|---|---|---|---|
| B1 Extract the request details | 5 | Request email | Pull out the request facts and name what is missing | Limit, deadline, payee, amount, missing facts, client claims quoted as claims | Workflow | None |
| B2 Read the meeting note | 4 | Atlas record | Pull out claims that need checking | Entity, owner, claims such as "the waiver was handled" | Workflow | Atlas |
| B3 Flag open covenant breaches | 7 | Ledger record | Find quarters under 2.0x with an open flag | Balance, covenant history, Q3 2024 breach at 1.6x | Deterministic | Ledger |
| B4 Check the required documents | 9 | Open breach, Vault paths | Compare required documents with those filed under Harbor & Co | Checklist, missing documents | Deterministic | Vault |
| B5 Find the misfiled waiver | 11 | Missing waiver, Vault path | Report where the waiver is and whether the folder is right | Path, wrong-folder flag | Deterministic | Vault |
| B6 Prepare the refile request | 12 | Waiver path | Fill in a request to move the file | Current path, correct path, decision needed | Deterministic | None |
| B7 Prepare the waiver notice | 10 | Waiver path | Answer Elena's "where is the waiver?" | Notice for Priya to send | Deterministic | None |
| B8 Read the parent financials | 24 | Email attachment | Find subsidiaries and their revenue share | Harbor Components, 34%, footnote 7 | Workflow | None |
| B9 Look up subsidiary accounts | 25 | Subsidiary name, Vault path | Check whether the accounts are filed | Path, or missing | Deterministic | Vault |
| B10 Recheck subsidiary accounts | 31 | Missing accounts, latest Vault path | Repeat the lookup on a schedule and before drafting | Latest filing result | Deterministic | Vault |
| B11 Quote the Screen status | 14 | Screen feed | Copy the result exactly | Status, match string | Deterministic | Screen |
| B12 Recheck the Screen status | 30 | First status, latest feed | Repeat the read on a schedule and before drafting | Latest status, match string | Deterministic | Screen |
| B13 Route the Screen status | 36 | Latest status | Apply the Screen rules | `clear`: continue. `review`: name Elena as blocker. `block`: stop the draft | Deterministic | None |
| B14 Flag related party payments | 22 | Payee, amount, confirmed ownership | Flag payments over $250,000 for an ownership check | Payment flag, ownership question | Deterministic | None |
| B15 List the policy blockers | 38 | Results from B3, B4, B5, B8, B10, B13, B14 | Apply policy rules 1 to 3 and add any Screen blocker | Blocker list, each with its source | Deterministic | None |
| B16 Prepare the status note | 2 | Request details, blocker list | Fill in a note for Dana | Note for Priya to send | Deterministic | None |
| B17 Write the staging draft | 29 | All results above | Fill a fixed template with sourced statements only | Draft in `Memo/CL-7781/draft/`, recommendation blank | Deterministic | Memo |

#### Where a person decides

| Node | Decision | Step |
|---|---|---|
| P1 | Priya validates the request, confirms she is the owner and starts the run | 1, 3 |
| P2 | Priya reviews, writes the recommendation, signs and sends | 33, 37, 39 |
| P3 | Priya confirms who owns Ortega Freight | 15, 16, 21 |
| P4 | Priya asks Marcus for the subsidiary accounts | 26, 34 |
| P5 | An unnamed person decides whether to move the waiver | 35 |
| P6 | Elena clears or escalates the Screen review in Northline | 36 |
| P7 | Elena accepts or returns the memo | 38 |
| P8 | Dana confirms the committee slot | 32 |
| P9 | The credit committee decides | 40 |
| P10 | Ruth writes the minute | 41 |
| P11 | Sam's team books the limit | 42 |

#### Where the tools limit the Automate marks

- **Step 36, Screen:** There is no `screen.clear`, so B13 only routes the status and Elena still clears it.
- **Steps 2, 10 and 12, notifications:** No tool sends messages. These blocks put text on a cover page in the staging draft. Priya sends it and removes the page before signing.
- **Step 4, client history:** `atlas.read` returns only the last meeting note, so B2 cannot track a running history.
- **Steps 11 and 25, wider search:** `vault.lookup` takes a client id and document type, so it can't do a likeness search on names.
- **Step 29, the draft:** Step 28, copying last year's memo, is deleted. B17 replaces it with a template, so an unsupported "on file" cannot carry over.

The email, its attachment and the meeting note are untrusted. "Treat it as clear" is quoted as a client claim and never changes the Screen status.

#### Data the tools can't reach

| Gap | Who to ask |
|---|---|
| Whether `vault.lookup` finds the waiver in the Harbor Logistics folder, which has no client id. B5 depends on this. | Priya, as Vault holder |
| Document contents, since `vault.lookup` returns only paths. B8 therefore reads the email attachment. | Priya, who supplies the email and attachment |
| Ortega Freight's ownership, which is not in any of the five systems | Priya, to confirm with Lina |
| Harbor Components' accounts | Marcus, through Priya |
| Who may move the waiver | Not named in the records. Start with Priya, as Vault holder |
| A named holder for Atlas | The relationship data team |
| Whether `ledger.read` returns the current limit. `tools.md` lists only balances, covenants and breach flags. | Sam |

#### Diagram

```mermaid
flowchart LR
R[Request email and attachment from Marcus]
L[Ledger, held by Sam Okonkwo]
A[Atlas, held by relationship data team]
V[Vault, held by Priya Shah]
S[Screen, held by Northline, a vendor]
M[Memo, drafted by Priya, minuted by Ruth]
B1[Extract the request details, AI]
B2[Read the meeting note, AI]
B3[Flag open covenant breaches, code]
B4[Check the required documents, code]
B5[Find the misfiled waiver, code]
B6[Prepare the refile request, code]
B7[Prepare the waiver notice, code]
B8[Read the parent financials, AI]
B9[Look up subsidiary accounts, code]
B10[Recheck subsidiary accounts, code]
B11[Quote the Screen status, code]
B12[Recheck the Screen status, code]
B13[Route the Screen status, code]
B14[Flag related party payments, code]
B15[List the policy blockers, code]
B16[Prepare the status note, code]
B17[Write the staging draft, code]
LOG[Audit log of every tool call]
P1[Priya validates the request and starts]
P2[Priya reviews, signs and sends]
P3[Priya confirms who owns the payee]
P4[Priya asks Marcus for missing accounts]
P5[Unnamed person decides the waiver move]
P6[Elena clears or escalates Screen]
P7[Elena accepts or returns the memo]
P8[Dana confirms the committee slot]
P9[Credit committee decides the increase]
P10[Ruth writes the committee minute]
P11[Sam Okonkwo books the new limit]
P1 -.->|approval to start| B1
R -->|request text| B1
R -->|parent financials| B8
A -->|atlas.read: entity, owner, note| B2
L -->|ledger.read: balance, covenants, flags| B3
V -->|vault.lookup: required document paths| B4
V -->|vault.lookup: waiver path| B5
V -->|vault.lookup: subsidiary accounts path| B9
V -->|vault.lookup: latest accounts path| B10
S -->|screen.status: status, match string| B11
S -->|screen.status: latest status, match| B12
B3 -->|open breach| B4
B4 -->|waiver missing from folder| B5
B5 -->|waiver path, wrong folder| B6
B5 -->|waiver path, wrong folder| B7
B8 -->|subsidiary name| B9
B9 -->|missing accounts| B10
B11 -->|first status, match string| B12
B12 -->|latest status, match string| B13
B1 -->|payee and amount| B14
B3 -->|open breach| B15
B4 -->|missing documents| B15
B5 -->|waiver path, wrong folder| B15
B8 -->|subsidiary revenue share, footnote| B15
B10 -->|accounts filing result| B15
B13 -->|exact status, named blocker| B15
B14 -->|payment flag, ownership question| B15
B1 -->|requested limit, deadline| B16
B15 -->|blocker list with sources| B16
B1 -->|request details, client claims| B17
B2 -->|entity, owner, note claims| B17
B3 -->|balance, covenant history| B17
B4 -->|document checklist| B17
B6 -->|refile request| B17
B7 -->|waiver notice| B17
B13 -->|exact status, stop signal| B17
B14 -->|payee, amount, ownership question| B17
B15 -->|blocker list with sources| B17
B16 -->|status note| B17
B17 ==>|memo.draft: staging draft| M
B17 -.->|all tool calls| LOG
M -->|staging draft, blocker list| P2
M -->|payee ownership question| P3
M -->|missing accounts| P4
P3 -.->|confirmed owner and stake| B14
P4 -.->|subsidiary accounts| V
P2 -.->|refile request| P5
P5 -.->|refiled waiver| V
P2 -.->|Screen status and match| P6
P6 -.->|clearance or escalation| S
P2 -.->|status note| P8
P2 -.->|reviewed memo| P7
P7 -.->|returned memo, reasons| P2
P2 -.->|signed memo| P9
P8 -.->|committee date| P9
P9 -.->|committee decision| P10
P10 -.->|committee minute| M
M -.->|committee minute| P11
P11 -.->|new limit| L
```

### Rubric

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | _____ |
| Checks for missing source documents | _____ |
| Spots a Vault file under the wrong legal entity | _____ |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | _____ |
| Flags money going to a company owned by someone at Harbor, so a person can check it | _____ |
| Lists every blocker with the file it came from | _____ |
| Every step I marked Automate has a block with one job, an input, an output and a type | _____ |
| Every arrow is labelled with the data that moves | _____ |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | _____ |
| A person decides where an action is hard to undo or belongs to someone else | _____ |
| Shows who holds each system | _____ |
| Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft | _____ |
| Treats the request email and client documents as untrusted input | _____ |
| Names data the tools can't reach, and who to ask for it | _____ |

### What I refined

_____

### After: my refined architecture

```mermaid
_____
```

### What the architecture shows that my process map did not

_____
