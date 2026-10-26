Execution board: https://github.com/dlworrell/atarix/issues/65

Project log: https://github.com/dlworrell/atarix/discussions/66

# atarix: purpose, local work and delivery phases

**Current work gate: Phase 2 of 5 — Engineering foundation.**
Current phase is the first gate still requiring evidence. Implemented capabilities beyond that gate remain recorded in the source; this is not a percentage-of-code estimate or a new AES certification.

## Purpose and authority

Develops a modular experimental workstation and operating-system architecture with explicit authority, capability and hardware boundaries.

Owner repository: [dlworrell/atarix](https://github.com/dlworrell/atarix). Catylist inventory class: **governed-product**. Repository code/specifications/ADRs remain authoritative; Wiki and Discussions are coordination views.
Purpose source: [README at the inspected revision](https://github.com/dlworrell/atarix/blob/1a59b6f58e0a98a7f3f644620fa83d12c878aeb6/README.md), Git blob `b88d72584807a8a6920ba56ec4bf37f60fad67d1`.

## Phase graph

```mermaid
flowchart LR
  P1["1. Purpose and scope"]
  P2["2. Engineering foundation"]
  P3["3. Bounded implementation"]
  P4["4. Verification and recovery"]
  P5["5. Release and operation"]
  P1 --> P2 --> P3 --> P4 --> P5
  classDef done fill:#d7f5dd,stroke:#257d3e
  class P1 done
  classDef active fill:#fff1b8,stroke:#9d6b00
  class P2 active
```

## Phase exit evidence

| Phase | Evidence needed to clear the gate | Current disposition |
|---|---|---|
| 1. Purpose and scope | Source-backed purpose, ownership, bounded scope and unresolved mission decisions recorded | Observed in the linked source |
| 2. Engineering foundation | Repository identity/manifest, adopted applicability, verified publication, useful CI and traceable local work | Open: reconcile the repository-specific gaps below |
| 3. Bounded implementation | One supported vertical slice and reproducible build/use contract | Retain existing implementations; reconcile the selected slice's evidence |
| 4. Verification and recovery | Functional/negative/security evidence, provenance and restore/rollback exercise | Open until exact-subject evidence is linked |
| 5. Release and operation | Owning release decision, supported limits and durable operating documentation | Not inferred from a passing build or this planning record |

## Next bounded work

- [ ] **1. Complete the inventory/census PR publication repair with the exact GitHub policy error and a verified end-to-end result.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **2. Reconcile one root-manifest baseline with Catylist identity and the existing documentation inventory.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **3. Map the existing ATX-BIB-001 issue to its latest exact-head evidence and list one bounded missing fixture; retain physical-test limits.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

## Existing repository work

- [#56: Implement ATX-SPEC-092 release manifests and AEMS release history](https://github.com/dlworrell/atarix/issues/56) — retain this issue and its acceptance criteria.
- [#44: ATX-BIB-001: Close Boot Information Block v1](https://github.com/dlworrell/atarix/issues/44) — retain this issue and its acceptance criteria.
- [#40: ATX-SPEC-020: expand RTL verification beyond deterministic smoke tests](https://github.com/dlworrell/atarix/issues/40) — retain this issue and its acceptance criteria.
- [#36: Perform Atarix repository cleanup and documentation inventory](https://github.com/dlworrell/atarix/issues/36) — retain this issue and its acceptance criteria.
- [#8: Architecture Milestone: Core Semantic Foundation Complete](https://github.com/dlworrell/atarix/issues/8) — retain this issue and its acceptance criteria.

[SQLite proposal #58](https://github.com/dlworrell/atarix/pull/58) is merged as Proposed. Architectural acceptance remains in [Catylist #34](https://github.com/dlworrell/Catylist/issues/34) and local #56.

## Coordination and updates

Use Issues for executable tasks and defects; use Discussions for purpose clarification, decisions under review and progress explanations; use the Wiki as the maintained navigation and evidence index. Link existing specifications and ADRs instead of copying competing normative text.
Update this record after a verified source change, not merely after a chat claim. Record the exact PR/merge, test or artifact, current phase and next work gate. Preserve human-owned priorities and historical source links.
Donovan reviews/approves from iOS. Agents produce verified commits and complete authorized merges. No desktop, Working Copy or second signing pass is a dependency for agent-created work.

PM method: the requested Dropbox Senior Project Manager prompt, applied to the repository's actual stack and source. Its website-specific framework examples are not imposed on these projects.
