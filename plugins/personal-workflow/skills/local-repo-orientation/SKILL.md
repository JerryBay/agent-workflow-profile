---
name: local-repo-orientation
description: Use when establishing how to build, launch, or debug an unfamiliar checkout, or when a machine or branch change leaves the current baseline uncertain.
---

# Local repo orientation

Use current checkout evidence to answer the specific setup question. Keep orientation read-only unless the user asks to persist findings.

- Identify the relevant repository instructions, working tree state, and authoritative build or launch definitions. Check submodule revisions if they own the target.
- Trace only the required entrypoints, such as the solution, build target, test command, startup arguments, executable, working directory, runtime resources, or debugger.
- Distinguish documented commands from commands actually run and machine-local values from portable project facts. Report the baseline and any unknown that affects the next step.

If asked to save an entry card, use [the entry card template](assets/project-entry-card.md). Keep machine-specific values in a project-approved local or ignored location unless the user explicitly requests sharing them.
