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

_____

```mermaid
_____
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
