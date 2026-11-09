---
name: minimal-scope-repo-change
description: Use when modifying an existing repo, fixing a bug, adding a narrow feature, preserving user changes, choosing where code should live, or verifying a change with project-specific commands.
---

# Minimal-Scope Repo Change

## Core Rule

Make the smallest design-correct, repo-appropriate change that satisfies the request, then verify it with the project's real path. Smallest does not mean the fewest-line patch.

## Before Editing

After inspecting the relevant code, check whether the work is a complex feature or introduces material choices about ownership/interfaces, state/resource lifetimes, async/concurrency, persistence/export/reload, compatibility, performance-sensitive behavior, or user-visible edge cases. If so, use design-first-project-planning to present the technical proposal and obtain confirmation before implementation. A general feature request and a reversible patch do not bypass this gate. Do not implement or delegate unconfirmed choices while awaiting feedback.

Retain the fast path for small, clear, localized, reversible changes without such impacts or unresolved technical choices. Routine wording or local display edits need only the final diff and the cheapest relevant check. Classify by behavior and risk, not lines changed; a one-line change to a lifetime or compatibility contract can still require confirmation.

Once the proposal is confirmed, implement within it without repeatedly requesting approval. If new evidence exposes an important boundary decision or requires a material design change, pause the dependent work and present the choice and impact for confirmation; continue independent work already covered by the agreement.

## Workflow

1. Establish the task mode, requirement boundary, and relevant acceptance level before editing.
2. Read the nearby code and ownership boundaries.
3. Identify the module, node, command, component, or subsystem that already owns similar behavior.
4. Check whether the change affects module boundaries, data ownership or shape, or a plausible hot path. Preserve high cohesion and low coupling; justify the smallest structural widening when a local patch would put behavior under the wrong owner.
5. Prefer existing helpers, conventions, config formats, and test style. If the chosen path starts requiring auxiliary assets, compensating conversions, or new user restrictions, reassess it against the existing representation and workflow before extending the patch. Explain whether these costs are inherent or avoidable; confirm newly exposed material impacts outside existing authorization. Do not encode a workaround's limitations as export or input validation requirements without this review. Keep equivalent local fixes on the fast path.
6. Avoid unrelated refactors, metadata churn, broad rewrites, and speculative abstractions. When successive fixes keep adding special-case branches, state variables, or fallbacks, revisit the problem model and existing invariants before adding another patch.
7. Protect user work: do not revert unrelated dirty files or edits you did not make.
8. Inspect the final diff: connect each logical change to its requirement or evidenced problem, and remove obsolete attempts, redundant checks, and temporary workarounds introduced by this task. If the approach changed, apply the replacement checks below to the cumulative task diff. Keep cleanup within confirmed ownership and preserve other work. Verify with the narrowest meaningful command that reaches the required acceptance level.
9. Report changed files, verification evidence, unverified behavior, and residual risk.

## When an Approach Is Replaced

- Establish cleanup ownership from the task history and targeted diff or blame. Limit removal to code introduced by this task or explicitly within our responsibility. Being on the current feature branch, being in a touched file, or appearing unused is not sufficient. Preserve other contributors' work and pre-existing shared behavior; if ownership is uncertain, investigate before deletion. For a necessary change outside that scope, first explain the reason and affected behavior and obtain authorization for that scope unless the user already provided it.
- Review the whole task's changes, including earlier commits and attempts, against the selected design. Trace active callers, parameter writes and reads, and observable effects. References alone do not prove usefulness: fixed neutral values, always-disabled branches, and wrappers that no longer change behavior can be obsolete.
- Within that ownership, remove obsolete parameters, branches, helpers, resources, and stale comments or tests. Revert interface or code-location changes made solely for the abandoned approach when no longer justified. Preserve pre-existing APIs and behavior, and comparison modes or fallbacks the user still requires.
- Keep an old path only for an evidenced current requirement or compatibility contract within the cleanup scope; state the reason when it is not obvious. Investigate uncertain callers or contracts before removal and report unresolved limits. Update the explanation and documentation to describe the final behavior, so obsolete scaffolding is not presented as necessary implementation.

## Placement Heuristics

| Question | Default |
| --- | --- |
| Where should this behavior live? | Near the existing owner of the same state, lifecycle, render path, or persistence hook |
| Should shared code change? | Only if multiple real call sites need the same contract |
| Should config be added? | Use existing config when present; otherwise prefer a small user-tunable default over hardcoded assumptions |
| Should values be normalized or clamped? | Preserve original semantics unless the user requested normalization or evidence proves it is required |
| Should the data structure change? | Only when dominant operations, scale, lifetime, ownership, ordering, or concurrency requirements justify it |
| Should performance be optimized now? | Only when constraints or evidence indicate material risk; measure with representative inputs when practical |

## Verification Ladder

Choose the required levels before implementation. Run only the levels relevant to the request, but do not imply that a lower level proves a higher one.

Base important expected results on agreed requirements, existing contracts, real input/output examples, or an independent calculation. Tests generated from the implementation's current branches or helpers can share its mistakes; they are not independent evidence of the intended behavior. For example, a save/reopen round trip can preserve the same incorrect default, so compare the resulting behavior with the agreed contract as well. This does not require new tests for every edit.

| Level | Evidence |
| --- | --- |
| Inspection | Current diff, call path, ownership, or configuration is understood |
| Build | The affected target compiles or type-checks |
| Focused tests | The smallest relevant automated tests pass |
| Runtime | The real executable, process, logs, or reproduction path confirms behavior |
| Visible result | UI state, rendering, output, or user-visible behavior matches the acceptance criteria |
| Persistence | Reopen, restart, replay, or a fresh shell/session preserves the intended state |

For complex changes, include one focused challenge in the existing final review: identify the weakest consequential assumption and a plausible input, state, or failure that could invalidate it, and compare the delivered behavior with the agreed requirements for material omissions. Use an existing test, independent example, code trace, or the smallest relevant runtime check to resolve it where practical. Report any remaining uncertainty. Do not manufacture unlikely cases, start an extra approval stage, or repeat this review without new evidence.

## Completion Reporting

Separate implemented, verified, and unverified work. If the full acceptance path is blocked by existing workspace issues, run the narrow viable command and state the exact limitation.

Explain the problem, the key implementation choice and its reason, the resulting behavior change, and the supporting verification. For complex changes, summarize the consequential decisions from the existing record, distinguishing user-confirmed choices, inherited contracts, and choices made within authorized implementation scope; state remaining assumptions and point to a few code entrypoints that help a reviewer follow the logic. Do not treat this handoff as retrospective approval for a material unconfirmed choice.

Tie each material verification claim to the behavior it establishes, a concrete result or artifact, and relevant limits. A passing command alone does not establish every acceptance criterion. Make the important evidence accessible through a concise result excerpt or file reference, rather than relying on the user seeing tool output. Keep simple changes to one or two sentences when sufficient.

Apply these checks within the confirmed implementation and final-diff review. Preserve the low-risk fast path; the technical confirmation gate does not require long plans, extra review stages, or broad test runs for routine changes.
