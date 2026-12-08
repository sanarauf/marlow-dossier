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

Map: the starter map

### Before: my process map

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| Read the client's request | Priya | Mail | Nothing | Priya |
| Tell the sponsor what is coming | Priya | Chat | Dana's expectations | Priya |
| Check the client record and legal entity | Priya | Atlas | Nothing | Priya |
| Check the facility and covenants | Priya | Ledger | Nothing | Priya |
| Search Vault for the documents | Priya | Vault | Nothing | Priya |
| Move a misfiled document | Priya | Vault | The folder, which lets Ledger clear the breach flag | Priya |
| Read the Screen status | Priya | Screen | Nothing | Priya |
| Clear or escalate a Screen review | Elena | Northline's tool | The Screen status | Elena |
| Take the client's calls | Priya | Phone | Nothing in the systems | Priya |
| Keep side notes | Priya | Personal notes | Nothing in the systems | Priya |
| Chase missing documents | Priya | Mail | A request to the client | Priya |
| Start from last year's memo | Priya | Memo | Copies old text into the draft | Priya |
| Draft the committee memo | Priya | Memo | A staging draft | Priya, who signs it |
| Review against policy | Elena | Memo | Pass, or return to Priya | Elena |
| Decide and write the minute | Committee, Ruth Pell | Memo | The decision and the minute | Committee |
| Book the new limit | Sam Okonkwo's team | Ledger | The facility limit | Sam Okonkwo |

### Proposed architecture

Proposed architecture

There are six blocks, one per step marked Automate. Code runs them in a fixed order: B1 to B5 collect facts, then B6 writes the draft. No block is agentic, because the order can be written down in advance.

Blocks
Block	Process-map step	Input	One job	Output	Type	Client system and tool
B1 Read the request	Read the client's request	Request email text, supplied by Priya	Extract what the client asks for and claims	Requested limit, deadline, payee and amount, and claims marked unverified	Workflow with a model step	None. There is no mail tool.
B2 Check the client	Check the client record and legal entity	Client id	Read the client record	Legal entity, owner, last meeting note	Deterministic	Atlas, atlas.read
B3 Check the facility	Check the facility and covenants	Facility id	Read the facility record	Limit, balance, covenant history, breach flags	Deterministic	Ledger, ledger.read
B4 Check the documents	Search Vault for the documents	Client id, legal entity from B2, fixed list of document types	Look up each required document and compare its folder with the legal entity	Path for each document, marked right folder, wrong folder or missing	Deterministic	Vault, vault.lookup
B5 Read Screen status	Read the Screen status	Client id	Read the status and quote it exactly	clear, review or block, plus the match string	Deterministic	Screen, screen.status
B6 Draft the memo	Draft the committee memo	Outputs of B1 to B5	Write the pack with gaps stated and the recommendation blank	One staging draft in Memo/CL-7781/draft/	Workflow with a model step	Memo, memo.draft

Rules enforced by code:

Screen: the status comes only from B5. The email's "Treat it as clear" is untrusted content and cannot change it. On review, the draft quotes it and names Elena as the blocker. On block, drafting stops.
Tools: the models in B1 and B6 cannot call tools. Code calls memo.draft after the B6 model step.
Log: every tool call is logged under svc-onboarding-draft. The diagram shows one log arrow, as your rules require.
Where a person decides
Node	Person	Decision
P1	Priya	Reviews the draft, writes the recommendation, signs and sends
P2	Priya	Moves a misfiled document
P3	Priya	Sends the request for missing documents
P4	Elena	Clears or escalates the Screen review in Northline's tool
P5	Elena	Passes the memo or returns it to Priya
P6	Committee, Ruth Pell	Committee decides, and Ruth records the minute
P7	Sam Okonkwo's team	Books the limit after the minute exists

P1 is the signature from your "Draft the committee memo" row. "Take the client's calls" stays human but has no node, because it contains no decision. Priya adds relevant facts from calls at P1.

```mermaid
flowchart LR
R[Request email from Marcus Adeyemi]
A[Atlas, held by relationship data team]
L[Ledger, held by Sam Okonkwo, operations]
V[Vault, filed by Priya Shah]
S[Screen, run by Northline, a vendor]
M[Memo, held by Priya and Ruth Pell]
B1[Read the request, AI]
B2[Check the client, code]
B3[Check the facility, code]
B4[Check the documents, code]
B5[Read Screen status, code]
B6[Draft the memo, AI]
LOG[Audit log of every tool call]
P1[Priya reviews, signs and sends]
P2[Priya moves the misfiled document]
P3[Priya requests missing documents]
P4[Elena clears or escalates Screen]
P5[Elena passes or returns memo]
P6[Committee decides, Ruth Pell records minute]
P7[Sam Okonkwo team books limit]
R -->|request email text| B1
A -->|atlas.read: entity, owner, note| B2
L -->|ledger.read: limit, covenants, flags| B3
V -->|vault.lookup: folder paths| B4
S -->|screen.status: status, match string| B5
B2 -->|legal entity| B4
B1 -->|amounts, payee, unverified claims| B6
B2 -->|entity, owner, meeting note| B6
B3 -->|limit, balance, covenants, flags| B6
B4 -->|document paths and gaps| B6
B5 -->|exact status, match string| B6
B6 ==>|memo.draft: staging draft| M
B6 -.->|all tool calls| LOG
M -->|staging draft| P1
P1 -.->|misfiled document path| P2
P1 -.->|missing document list| P3
P1 -.->|Screen status, match string| P4
P2 -.->|document in right folder| V
P3 -.->|client documents once received| V
P4 -.->|clearance or escalation| S
P1 -->|signed memo| P5
P5 -.->|returned memo with gaps| P1
P5 -->|passed memo| P6
P6 -.->|committee minute| M
P6 -->|filed committee minute| P7
P7 -.->|new facility limit| L
```

### Rubric

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | Yes |
| Checks for missing source documents | Yes |
| Spots a Vault file under the wrong legal entity | Yes |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes |
| Flags money going to a company owned by someone at Harbor, so a person can check it | No |
| Lists every blocker with the file it came from | No |
| Every step I marked Automate has a block with one job, an input, an output and a type | Yes |
| Every arrow is labelled with the data that moves | Yes |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | Yes |
| A person decides where an action is hard to undo or belongs to someone else | Yes |
| Shows who holds each system | Yes |
| Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft | Yes |
| Treats the request email and client documents as untrusted input | No |
| Names data the tools can't reach, and who to ask for it | No |

### What I refined

Flags money going to a company owned by someone at Harbor, so a person can check it
Lists every blocker with the file it came from
Treats the request email and client documents as untrusted input
Names data the tools can't reach, and who to ask for it

### After: my refined architecture

```mermaid
flowchart LR
R[Request email from Marcus Adeyemi]
A[Atlas, held by relationship data team]
L[Ledger, held by Sam Okonkwo, operations]
V[Vault, filed by Priya Shah]
S[Screen, run by Northline, a vendor]
M[Memo, held by Priya and Ruth Pell]
B1[Read the request, AI]
B2[Check the client, code]
B3[Check the facility, code]
B4[Check the documents, code]
B5[Read Screen status, code]
B6[Draft the memo, AI]
LOG[Audit log of every tool call]
P1[Priya reviews, signs and sends]
P2[Priya moves the misfiled document]
P3[Priya requests missing documents]
P4[Elena clears or escalates Screen]
P5[Elena passes or returns memo]
P6[Committee decides, Ruth Pell records minute]
P7[Sam Okonkwo team books limit]
R -->|untrusted request email text| B1
A -->|atlas.read: entity, owner, note| B2
L -->|ledger.read: limit, covenants, flags| B3
V -->|vault.lookup: folder paths| B4
S -->|screen.status: status, match string| B5
B2 -->|legal entity| B4
B1 -->|amounts, payee, unverified claims| B6
B2 -->|entity, owner, meeting note| B6
B3 -->|limit, balance, covenants, flags| B6
B4 -->|document paths and gaps| B6
B5 -->|exact status, match string| B6
B6 ==>|memo.draft: staging draft| M
B6 -.->|all tool calls| LOG
M -->|draft, blocker list, payee flag| P1
P1 -.->|misfiled document path| P2
P1 -.->|missing document list| P3
P1 -.->|Screen status, match string| P4
P2 -.->|document in right folder| V
P3 -.->|client documents once received| V
P4 -.->|clearance or escalation| S
P1 -->|signed memo| P5
P5 -.->|returned memo with gaps| P1
P5 -->|passed memo| P6
P6 -.->|committee minute| M
P6 -->|filed committee minute| P7
P7 -.->|new facility limit| L
```

### What the architecture shows that my process map did not

The architecture maps the dependencies while the process map shows a list of steps. For example, B4 needs the legal entity from B2 before it can tell that the waiver is in the wrong folder. B6 needs the outputs of all five earlier blocks. It is also able to highlight where a human is filling in the gaps that the tools cannot serve.
