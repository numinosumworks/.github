# 0001. Share rules and settings in one repository

- **Status:** Accepted
- **Date:** 2026-12-27

## Context

Tinctura, Nekyia and Rubedo follow the same rules. A copy in each repository would slowly become different.

## Decision

Rules, the Renovate settings and the ADR instructions live in the `.github` repository. Projects link to them and only keep their own exceptions and decisions.

## Options considered

| Option | Good | Bad |
|---|---|---|
| The existing `.github` repository | One place, no extra repository, and GitHub already uses it for shared files | A change affects every project at once |
| A copy in each project | Works without the other repository | Copies become different |
| A separate repository for rules and templates | Clear purpose | One more repository to maintain, for only three projects |

## Consequences

- A change to a shared file needs extra care, and always the owner's approval.
- Files that Git or an editor reads locally, such as `.gitattributes`, cannot be shared this way. Each repository has its own copy.
- With many more projects, a starter template in its own repository may be worth it.
