---
name: design-first-project-planning
description: Use when the user wants a plan, requirements discussion or design spec, or an unresolved technical decision materially affects the outcome. Skip routine implementation of settled contracts.
---

# Design-first project planning

Respect the requested stopping point. When asked only for a plan, deliver the proposal and stop before implementation. An implementation request can proceed once the consequential choices are settled. Complexity alone does not require a design review.

## What needs a decision?

Check the current implementation, contracts, and earlier decisions. Separate user requirements, verified constraints, and limitations of a proposed approach. Look for a solution that preserves the user's workflow before proposing extra steps or resources.

For example, restoring an exporter to a documented format can proceed with a focused compatibility check. If missing inputs have no defined behavior, skipping an entry, failing the export, and generating an extra asset have different consequences. Show how each viable choice affects the output and ask before choosing.

## Make the tradeoff reviewable

- Explain the goal, evidence, recommendation, material alternatives, and cost. For complex designs, trace a representative input through the owning modules to expected output and a relevant failure. Cover state, lifetime, dependencies, compatibility, and performance where they affect the choice.
- Describe how to verify the result against a requirement or independent example. Call out a runtime, visual, or reload check when it matters.
- Present related unresolved points together as a concise numbered review list. Give the assumption, recommended default, and impact for each. Ask a single blocking question separately only if its answer determines the remaining options.

Keep short proposals in chat. When a document is warranted and authorized, use the project's existing design location. Update the current proposal in place. Keep confirmed decisions, their rationale, important boundaries, and open choices. Distinguish user decisions from existing contracts and implementation judgment.

Omit the discussion history. Keep a rejected alternative only when it explains a tradeoff that still matters. Include the evidence or next validation step where it helps resolve a choice.

While awaiting a decision, limit dependent work to investigation and authorized proposal drafting. Silence or a partial reply leaves other choices open. For requested implementation, approval of the proposed defaults is sufficient. Revisit only decisions affected by new evidence and continue independent approved work.
