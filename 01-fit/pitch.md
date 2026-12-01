# Day-one pitch

> Module 1 · Choose the Right Client and Pitch the Plan

Marlow, commercial onboarding. Your first meeting with the sponsor.

## 1. The problem or the use case

Currently, credit files take up to 11 days on average to complete and are returned by the Compliance team for revisions up to 2.3x average. The first approach we would take is to reduce the the number of revisions down to 0 and validate how that reduces the total time it takes to compile each file/memo. From there, we can further automate the workflow to compiling the credit files since relationship managers have to reference 5 systems in order to compile each file.

## 2. How the work is done today

A relationship manager builds each credit file from five systems, compliance reviews it, and the credit committee reads one memo. Last quarter the desk handled 118 files, compliance sent each one back 2.3 times on average, and the median file took 11 days.

## 3. A rough system sketch

```mermaid
flowchart LR
    RM["Relationship manager<br/>drafts the credit file<br/><small>reads Ledger, Atlas, Vault, Screen, Memo</small>"]
    C["Compliance<br/>reviews the file"]
    D{"Returned for<br/>revisions?"}
    F(["Final memo"])
    CC["Credit committee<br/>decides"]

    RM --> C --> D
    D -. "Yes: missing source document, wrong legal entity in Vault,<br/>unresolved Screen status, undisclosed related party use" .-> RM
    D -- No --> F --> CC

    classDef person fill:#FBEBDD,stroke:#C9773A,color:#1a1a1a
    classDef system fill:#E3E8FB,stroke:#3B5BDB,color:#1a1a1a
    classDef neutral fill:#F1F1F1,stroke:#888,color:#1a1a1a
    class RM,C,CC person
    class D system
    class F neutral
```

## 4. How we will know it works

We will measure total time it takes to complete a credit file and # of revisions per file. The target goal is 5 days to complete a credit file with 0 revisions for the in-scope checks for 15 files in a row.

## 5. What we don't know yet

1. Is the 5-day median even reachable?
2. How many days from the 11 day median are reduced if we address the four in-scope checks?
3. Are we able to validate the in-scope checks prior to the credit file reaching the Compliance review step in the workflow?
4. Who signs each step, and are we allowed to read the systems? (access and control risk)

## 6. The ask

1 + 2: stage-by-stage timestamps for last quarter's 118 files

3. Define requirements with stakeholders (Compliance: Elena)

4. Access to the 5 systems: Ledger, Atlas, Vault, Screen, Memo
