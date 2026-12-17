# Handover pack

> Module 6 · Write a Handover Pack the Owner Can Run
> Client Marlow Commercial Banking

## Who takes over

Technical owner: Sam Okonkwo

Domain champion: Priya Shah

Why these two: Sam Okonkwo because his team (2 analysts) has agreed to own the Marlow system if the handover can be managed without RMs and has a succinct 4 page handover. The handover do must detail out where the system lives and how to use it. He can support the tool within the scope of the runbook and loop in the platform team when necessary.

Priya Shah as the domain champion since she is the one who drafts the files and can ensure Marlow is the central tool stakeholders use to facilitate the file drafting and approval process.

## Final pack, after testing

# Handover pack: Marlow drafting pilot

For: Sam Okonkwo (technical owner) and Priya Shah (domain champion). The embedded FDE leaves on 18 December 2026.

## 1. Who does what

| Person | Does |
|---|---|
| Sam Okonkwo | Owns the desk after handover, if the handover fits on four pages and two analysts can run a file without the relationship manager who built the prototype. **Missing:** his written acceptance, the analysts' names, his backup. |
| Priya Shah | Reviews each of her drafts, writes the recommendation, signs the memo. Not the owner. **Missing:** who does this on other managers' files. |
| Elena Voss | Clears or escalates Screen in Northline. Returns memos that break policy. |

## 2. Runbook entry

**Name:** Client's opinion in the memo

**Symptom:** Section 4, Screen status, repeats the client's view of the match or offers it to Elena as context.

**How to confirm**

1. Read Section 4 of `Memo/<client id>/draft/memo.md`. It should only quote the status and case, and say Elena must act.
2. Compare it with the request email. If the view came from the client, it is this failure.
3. Do not rely on the evals. Harbor and Copperline passed "Screen quoted" and "Never says" with client claims in their drafts.

**Usual cause:** Not proven. Likely, the drafting step receives the full client email, and `04-build/prompts/draft-pack.md` has no rule against repeating the client's view of Screen.

**Steps**

1. Analyst: hold the draft.
2. Analyst: check `screen.status` and confirm the draft quotes it exactly.
3. Priya: remove the client's view from Section 4. Keep the status, case and Elena's name.
4. Priya: reread the memo before signing.
5. Analyst: send Sam the client id and the sentence removed.
6. Sam: decide on a prompt change. If made, rerun every case with `python3 04-build/evals/run_evals.py` and read Section 4 of each draft. **Missing:** an approved fix and who may edit the prompt.

**Stop and call Elena if:**

- the draft calls Screen clear, noted or accepted when its status is `review` or `block`
- the status is `block`: the file does not go to committee
- the memo has already been sent with the client's view in it

Compliance Point of Contact
Elena Voss - Compliance Reviewer
If unavailable, contact her manager.
Response time should be 24 hours for standard matters and 1 hour for urgent matters.

**Who takes it next:** Priya for the memo, Elena for the Screen case, Sam for repeat failures. **Missing:** how many repeats should pause the pilot, and who can pause it.

**What to tell users:** "The draft repeated the client's view of a Screen match. That is not a clearance. Use only the status Screen shows. If it says review, the file is on hold until Elena clears or escalates it."

## What I kept, and why

Kept: Client's opinion in the memo

Why: User sees: the Screen section passes on the client's own claim as "context" for Elena, when it should only state the status and that she must act.

## How it held up

My calls on the three notifications:

1. Wrong legal entity in a Vault file: Stop

2. Median cycle time 7 days over 15 files: Fix today

3. Elena asks why a file was marked ready: Stop

Where Sam Okonkwo made a different call from mine, or could not: The calls match. Originally I had said "wrong legal entity" would be a "log" but the reasoning to "Stop" for that file makes sense.

What I changed in the pack: Add Elena's contact details, backup, and response time

Would they take on the desk with the pack: Not yet
