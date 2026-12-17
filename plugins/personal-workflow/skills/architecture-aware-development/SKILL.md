---
name: architecture-aware-development
description: Use when comparing designs or reviewing changes with material tradeoffs in module ownership, shared interfaces, resource lifetimes, data structures, or performance.
---

# Architecture-aware development

Trace a representative operation from entry to completion. Identify the owner of the relevant state and the callers that rely on its behavior. Check failures, teardown, or reload when these can break the contract.

## Choosing between designs

- Aim for cohesive ownership and one-way dependencies. Widen a local patch only enough to keep behavior with its owner. A new layer should own a distinct policy, dependency, or lifetime. Avoid abstractions for hypothetical futures.
- Match storage to dominant reads, writes, lookups, traversal, ordering, uniqueness, scale, and concurrency. Explain the tradeoff that affects the actual workload.
- For shared state or asynchronous work, trace who creates, uses, cancels, and releases it. Check a plausible late completion or partial failure where relevant.
- Compare changes in representation with preserving existing data and authoring steps. Expose added dependencies, conversions, and compatibility costs before committing to them.
- For a plausible hot path, identify the relevant cost, such as repeated work, allocation, I/O, or synchronization. Measure representative behavior before claiming a gain.

Explain the choice through the constraint and its effect on callers. Include data structures, lifetimes, or performance details only when they help the reader understand that choice or its consequences. Bring unresolved tradeoffs to the user's existing design discussion. A design review alone does not authorize implementation.
