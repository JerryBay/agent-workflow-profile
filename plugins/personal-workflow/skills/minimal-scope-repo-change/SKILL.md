---
name: minimal-scope-repo-change
description: Use when a repository change needs care around ownership, existing edits, replacing an approach, or choosing verification across build, runtime, and persistence. Skip straightforward local edits.
---

# Minimal-scope repo change

Choose the smallest change that satisfies the contract and fits the existing owner. The fewest-line patch can put behavior in the wrong module. Check the working tree and nearby patterns before editing.

## Scope

- Follow the relevant caller through the existing owner to the observable effect. Reuse established helpers, formats, and tests. Preserve semantics such as ordering, defaults, and valid ranges unless the task calls for a change.
- If special cases or extra state accumulate, check the original invariant. Reconsider a data structure or performance assumption when the real workload justifies it.
- If the approach creates a new dependency, asset conversion, or authoring restriction, look for an equivalent path within scope. Surface unresolved costs before imposing them.

## When replacing an approach

Review the cumulative task diff, including earlier attempts. Trace callers, writes, reads, and effects. A referenced wrapper or parameter can be obsolete if it always passes a neutral value.

Remove superseded helpers, branches, resources, and tests introduced by this task. Preserve unrelated edits, existing contracts, and required fallbacks. Use history or a targeted diff if ownership is uncertain. Being on the current branch does not establish ownership.

## Verification ladder

Select the checks that establish the requested result. There is no required sequence.

| Claim | Useful evidence |
| --- | --- |
| Scope | Final diff and affected calls |
| Build | Affected target compiles |
| Behavior | Focused test against a contract or independent example |
| Runtime | Actual executable, loaded artifact, and reproduction |
| Visible result | Relevant UI state, rendered frame, or output comparison |
| Persistence | Reopen, restart, or replay and compare with the expected values |

A round trip can preserve the same incorrect default. For consequential changes, challenge the weakest assumption with a discriminating example and check for omitted requirements.

Report the key change, evidence, and remaining uncertainty. Explain retained compatibility paths and distinguish user decisions from inherited contracts or implementation choices when relevant. If full validation is blocked, run the narrow viable check and state its limits.
