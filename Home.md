Execution board: https://github.com/dlworrell/P0/issues/15

Project log: https://github.com/dlworrell/P0/discussions/16

# P0: purpose, local work and delivery phases

**Current work gate: Phase 1 of 5 — Purpose and scope.**
Current phase is the first gate still requiring evidence. Implemented capabilities beyond that gate remain recorded in the source; this is not a percentage-of-code estimate or a new AES certification.

## Purpose and authority

Coordinates remediation and onboarding of existing repositories; its copied AES README currently contradicts this role.

Owner repository: [dlworrell/P0](https://github.com/dlworrell/P0). Catylist inventory class: **control-plane**. Repository code/specifications/ADRs remain authoritative; Wiki and Discussions are coordination views.
Purpose source: [README at the inspected revision](https://github.com/dlworrell/P0/blob/5d63e766ae6d5a6b4e82cb9b78e71871c7237da5/README.md), Git blob `e95b3f39068acbc907e6412cbb561a248469bb48`.

## Phase graph

```mermaid
flowchart LR
  P1["1. Purpose and scope"]
  P2["2. Engineering foundation"]
  P3["3. Bounded implementation"]
  P4["4. Verification and recovery"]
  P5["5. Release and operation"]
  P1 --> P2 --> P3 --> P4 --> P5
  classDef active fill:#fff1b8,stroke:#9d6b00
  class P1 active
```

## Phase exit evidence

| Phase | Evidence needed to clear the gate | Current disposition |
|---|---|---|
| 1. Purpose and scope | Source-backed purpose, ownership, bounded scope and unresolved mission decisions recorded | Open: prepare the bounded charter below |
| 2. Engineering foundation | Repository identity/manifest, adopted applicability, verified publication, useful CI and traceable local work | Open: reconcile the repository-specific gaps below |
| 3. Bounded implementation | One supported vertical slice and reproducible build/use contract | Retain existing implementations; reconcile the selected slice's evidence |
| 4. Verification and recovery | Functional/negative/security evidence, provenance and restore/rollback exercise | Open until exact-subject evidence is linked |
| 5. Release and operation | Owning release decision, supported limits and durable operating documentation | Not inferred from a passing build or this planning record |

## Next bounded work

- [ ] **1. Prepare a Proposed P0 charter and corrected README grounded in Catylist's authority chain; remove the copied AES identity claim.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **2. Reconcile the legacy ATARIX-specific P0 issues with ATARIX ownership while retaining their original links and history.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **3. Run the existing AEMS assessment against one clean fixture and one inconsistent fixture; retain both reports without applying settings.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

## Existing repository work

- [#13: Ecosystem P0: Track AES, AEMS, repo_template, and Atarix Project Zero integration](https://github.com/dlworrell/P0/issues/13) — retain this issue and its acceptance criteria.

Legacy P0 #1–12 describe ATARIX migration work. Reconcile their owning repository and preserve the redirect/history; they are not new P0 product features.

## Coordination and updates

Use Issues for executable tasks and defects; use Discussions for purpose clarification, decisions under review and progress explanations; use the Wiki as the maintained navigation and evidence index. Link existing specifications and ADRs instead of copying competing normative text.
Update this record after a verified source change, not merely after a chat claim. Record the exact PR/merge, test or artifact, current phase and next work gate. Preserve human-owned priorities and historical source links.
Donovan reviews/approves from iOS. Agents produce verified commits and complete authorized merges. No desktop, Working Copy or second signing pass is a dependency for agent-created work.

PM method: the requested Dropbox Senior Project Manager prompt, applied to the repository's actual stack and source. Its website-specific framework examples are not imposed on these projects.
