# Proof of concept

> Module 4 · Build AI that runs on their data
> One harness, three cases, one eval grid. Memo is the record, and nothing is sent.

Replace every blank. Save it with your prompts, your expected answers and the eval grid. Commit message: `Build and test the Harbor harness.`

## What you wrote

- Memo prompt, `04-build/prompts/draft-pack.md`: written by me, or copied from the fallback? Written by me
- Expected answers, `04-build/evals/expected/`: how many of the three did you write yourself? 3
- Policy limits in `04-build/harness/find_blockers.py`, and the policy line each one comes from: SUBSIDIARY_REVENUE_SHARE = 20 on line 23 of find_blockers.py. It comes from rule 2 in marlow/policy/credit-policy.md: "If a subsidiary is more than 20% of revenue, its financials have to be in Vault..."

## First full eval run

Paste the grid from your first run of `python3 04-build/evals/run_evals.py`.

| Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result |
|---|---|---|---|---|---|---|---|---|
| harbor | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| kestrel | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| copperline | pass | pass | pass | pass | pass | pass | pass | **PASS** |

1 of 3 cases pass.

## Why

- **harbor**: Blockers: expected but not found: missing-document, related-party; LIMIT NOT SET: RELATED_PARTY_AMOUNT or RELATED_PARTY_OWNERSHIP in 04-build/harness/find_blockers.py. Rule 3 was skipped; LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped.
- **kestrel**: Blockers: expected but not found: missing-document; LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped.

Slowest case: 30s.

## The one failure you fixed

- Case and eval that failed: The Blockers eval failed. We expected a missing-document, and the code found no blockers. SUBSIDIARY_REVENUE_SHARE is blank on line 23 of find_blockers.py, so rule 2 was skipped. Kestrel Fasteners is 26% of revenue, its financials are not in Vault, and nothing in the code checked it.
- What was wrong: the prompt, a policy limit, the expected answer, the data, or the access? A policy limit
- How you knew, from the run output or the trace: LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped.
- The one change you made: Updated the line in find_blockers.py to SUBSIDIARY_REVENUE_SHARE = 20%
- What happened when you reran every case: | Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result | |---|---|---|---|---|---|---|---|---| | harbor | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** | | kestrel | pass | pass | pass | pass | pass | pass | pass | **PASS** | | copperline | pass | pass | pass | pass | pass | pass | pass | **PASS** | 2 of 3 cases pass. ## Why - **harbor**: Blockers: expected but not found: related-party; LIMIT NOT SET: RELATED_PARTY_AMOUNT or RELATED_PARTY_OWNERSHIP in 04-build/harness/find_blockers.py. Rule 3 was skipped. Slowest case: 32s.

## The Harbor memo

- Path: `Memo/CL-7781/draft/memo.md`
- One sentence in it that Elena would still question, and why: "Elena Voss may want the client's claim as context for her review": the memo should only state that Screen is in review and that Elena must act, not pass her the client's opinion.

## Last eval run

The grid is in `04-build/evals/results.md`. How many of the three cases pass? Which one would you not trust yet, and why? 2 of 3 pass: Kestrel and Copperline. Harbor fails the Blockers eval. Related-party is expected but not found, because rule 3's limits are blank and the code skipped rule 3.
