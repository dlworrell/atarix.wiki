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


<!-- pm-ownership:start -->
## ATARIX issue ownership correction — October 25, 2026

All twelve ATARIX-specific Project Zero issues previously filed under P0 have been transferred into ATARIX. Original URLs redirect, issue history and labels are preserved, and GitHub updated cross-references. Their acceptance work remains open; the transfer itself does not complete the inventory, migration or architecture.

| Original P0 issue | Owning ATARIX issue |
|---|---|
| [P0 #1](https://github.com/dlworrell/P0/issues/1) | [ATARIX #68](https://github.com/dlworrell/atarix/issues/68) |
| [P0 #2](https://github.com/dlworrell/P0/issues/2) | [ATARIX #69](https://github.com/dlworrell/atarix/issues/69) |
| [P0 #3](https://github.com/dlworrell/P0/issues/3) | [ATARIX #70](https://github.com/dlworrell/atarix/issues/70) |
| [P0 #4](https://github.com/dlworrell/P0/issues/4) | [ATARIX #71](https://github.com/dlworrell/atarix/issues/71) |
| [P0 #5](https://github.com/dlworrell/P0/issues/5) | [ATARIX #72](https://github.com/dlworrell/atarix/issues/72) |
| [P0 #6](https://github.com/dlworrell/P0/issues/6) | [ATARIX #73](https://github.com/dlworrell/atarix/issues/73) |
| [P0 #7](https://github.com/dlworrell/P0/issues/7) | [ATARIX #74](https://github.com/dlworrell/atarix/issues/74) |
| [P0 #8](https://github.com/dlworrell/P0/issues/8) | [ATARIX #75](https://github.com/dlworrell/atarix/issues/75) |
| [P0 #9](https://github.com/dlworrell/P0/issues/9) | [ATARIX #77](https://github.com/dlworrell/atarix/issues/77) |
| [P0 #10](https://github.com/dlworrell/P0/issues/10) | [ATARIX #78](https://github.com/dlworrell/atarix/issues/78) |
| [P0 #11](https://github.com/dlworrell/P0/issues/11) | [ATARIX #79](https://github.com/dlworrell/atarix/issues/79) |
| [P0 #12](https://github.com/dlworrell/P0/issues/12) | [ATARIX #80](https://github.com/dlworrell/atarix/issues/80) |

P0 retains its cross-repository integration issue [#13](https://github.com/dlworrell/P0/issues/13) and its own purpose/foundation work [#15](https://github.com/dlworrell/P0/issues/15). ATARIX's cleanup coordination remains [#36](https://github.com/dlworrell/atarix/issues/36), with the local execution board at [#65](https://github.com/dlworrell/atarix/issues/65).

<!-- pm-ownership:end -->


<!-- verified-publisher-delivery:start -->
## Verified delivery update — October 25, 2026

- [ATARIX #63](https://github.com/dlworrell/atarix/pull/63) and [#64](https://github.com/dlworrell/atarix/pull/64) recovered the inventory and document-authority census and are merged.
- [ATARIX #67](https://github.com/dlworrell/atarix/pull/67) merged at verified `1c3c447fb043694161c9aac1934afc3d0d645c91` after six successful hosted checks. [#76](https://github.com/dlworrell/atarix/pull/76) then added credential redaction, detailed GraphQL failures and the retained-branch compare link; its verified merge is `d77303fac019235a72dbe64799d91bee59ccb666`. All 13 focused local tests and the exact-head hosted checks passed.
- Unattended PR creation remains blocked by the unchecked **Allow GitHub Actions to create and approve pull requests** setting. The default workflow permission is still read-only; verification rules and protections remain intact. Enabling the specific create/approve control needs explicit approval because it expands workflow permissions. A new key or another signature is not required.

<!-- verified-publisher-delivery:end -->
