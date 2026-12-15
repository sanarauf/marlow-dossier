# Incident note: Screen did not answer on go-live day

To: Elena Voss (compliance) and Dana Ruiz (head of commercial banking)
Cc: Priya Shah (relationship manager)
From: the FDE on the Marlow pilot

## What happened, and when

From Monday 00:02  to 11:35 on go-live day, the system was not receiving a response from Screen which resulted in all six files being marked for review.

### Timeline (Monday)

- 00:02 First Screen call with no answer, in the overnight batch.
- 09:04 Go-live run drafts four files. Every Screen call times out.
- 09:30 Priya reports that every draft says Screen review.
- 10:25 Found where it fails: the Screen call gets no answer, since midnight.
- 10:27 Triage call: Fix today.
- 10:30 Holding message to Priya.
- 10:42 Messaged Elena with the evidence.
- 10:47 Elena: Northline moved the feed to v3 at midnight on Sunday. She calls Marlow IT.
- 11:17 Marlow IT points the pilot at the v3 feed.
- 11:20 Re-drafted Kestrel.
- 11:28 Re-drafted every file from the outage window (six files).
- 11:35 Priya confirms the re-drafted queue.

## What we first thought

The step that fails is the Screen check: the system asked Northline and got no response. The drafts say "review" because the failure path reports a missing answer as a review. Screen last answered at Sun 22:15 and first failed Monday 09:04:02. I think the feed stopped answering because of the network maintenance that reloaded the firewall rules on Sunday night. I would be wrong if Screen answered successfully after the network maintenance.

## Triage

Fix today. Why: It is Fix today because Kestrel goes to committee at 14:00 and Priya needs the draft for the committee meeting. It is not Stop because the error holds files back, it does not let them through. It cannot wait for the weekly fixes because that would increase the cycle time.

## Who it affected

Six files, drafted between 00:02 and 09:04: Albury, Fenmore, Kestrel, Harbor, Copperline and Ridgeway. All six said "review" because Screen did not answer, not because of a Northline finding. What did not happen: no file went to committee with a wrong Screen status.

## What we did and what happens next

I traced the failure to the Screen step, which was calling Northline's v2 feed and getting no answer, and sent Elena the evidence. Marlow IT pointed the pilot's Screen connection at Northline's v3 feed. I tested Kestrel on its own, then re-drafted all six files at 11:28. Four came back clear. Harbor (NS-4491) and Copperline (NS-5102) are real reviews and stay on hold for Elena. Priya confirmed her screen was right at 11:35. One change: when Screen does not answer, the draft will say "Screen: no answer, file on hold" instead of "review". Owner: me. Date: this Friday.

## When you will hear from us again

Today at 15:00, after the committee meeting, and again on Friday when the change is live.
