# 0003. Repair automatically only when no data can be lost

- **Status:** Accepted
- **Date:** 2026-12-27

## Context

The Blood projects run in homes without anyone watching. They should recover by themselves, but a wrong automatic repair can destroy data or hide a bug.

## Decision

A product repairs a fault by itself only when nothing can be lost, and stops after three tries for the same fault. It never changes its own code. Bugs go through a report, an issue, a reviewed pull request and a signed release. The details are in rules R1 to R12.

## Options considered

| Option | Good | Bad |
|---|---|---|
| Repair only what cannot lose data | Recovers from common faults, and real bugs stay visible | Some faults wait for the owner |
| Repair everything | Least work for the owner | Can destroy data, and hides bugs |
| Only report faults | Nothing happens unseen | A small fault at night stops everything |
| Let an agent patch the running product | Fastest fix | Every installation becomes different, and nothing is reviewed or signed |

## Consequences

- Every product must know which data can be fetched or built again, and which cannot.
- Repairs need their own tests, also while the product is busy.
- Issues are public, so the owner approves the text of each one.
