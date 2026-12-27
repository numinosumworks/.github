# Architecture decision records

An architecture decision record (ADR) explains one important choice: why it was made, and what follows from it. People and agents can then see the reason instead of guessing it or repeating the discussion.

This folder holds decisions that apply to every repository. Decisions about one project are in the `docs/adr/` folder of that project.

| Number | Decision | Status |
|---|---|---|
| [0001](0001-share-rules-and-settings-in-one-repository.md) | Share rules and settings in one repository | Accepted |
| [0002](0002-license-blood-projects-under-apache-2.md) | License the Blood projects under Apache-2.0 | Accepted |
| [0003](0003-repair-only-what-cannot-lose-data.md) | Repair automatically only when no data can be lost | Accepted |

## When to write one

Write an ADR when a choice is hard to undo, affects other parts, or would make a newcomer ask "why like this?". Do not write one for choices that are easy to change.

## How it works

1. Copy [template.md](template.md) to the right folder. Use the next number and a short title, such as `0003-choose-a-log-format.md`.
2. Set the status to **Proposed**, add it to the table in that folder and open a pull request.
3. The owner decides. When it is approved, the status becomes **Accepted**, before the merge.
4. An accepted ADR is not rewritten. If the decision changes, write a new one and set the old one to **Replaced by** with a link.

Agents may propose an ADR but never accept one.
