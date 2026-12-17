---
name: evidence-first-local-debugging
description: Use when tracing a local failure from code, logs, debugger state, or runtime artifacts, or counting and classifying mechanisms across a repository.
---

# Evidence-first local debugging

For diagnosis alone, stay read-only. Use existing files, logs, captures, and debugger state. Describe any needed instrumentation or changes without applying them.

## Find the first divergence

Start at the observed symptom and follow the relevant path. Inspect only the evidence that can change the diagnosis.

- For a binary or symbol mismatch, compare the configured launch target, working directory, loaded module, and symbols against the build under investigation.
- For a missing asset or value, trace the resolved input through loading and post-processing. For a value lost on reopen, compare the stored value, its first read, and later overrides.
- For competing causes, pick a check that distinguishes them. Historical incidents suggest hypotheses. Prefer evidence from the affected run and account for different builds or inputs.

Explain the symptom and cause in plain language, tying the conclusion to the decisive observation. For example, "The file contains 50%, but the loader resets it to 100% on reopen." Skip the investigation diary. If the cause is uncertain, say so and name the check that would distinguish the remaining explanations.

## Repository-wide counts

Define the unit, inclusion, exclusion, and counting rules. Verify how candidates are created, used, owned, and released where relevant. Group aliases and multiple references to the same mechanism. State the coverage and any unresolved cases alongside the count.
