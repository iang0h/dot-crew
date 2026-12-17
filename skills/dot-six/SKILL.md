---
name: dot-six
description: Prepare six independent assignments for a ChatGPT dot, or interpret a Dot quota experiment from user-provided readings. Use for Dot delegation prompts, concurrency checks and before-and-after usage comparisons.
---

# Dot Six

Return one self-contained copyable prompt plus a compact measurement log. If the user only wants analysis, use their existing results without launching another run.

## Prepare the handoff

- Identify the decision, audience, constraints and deliverable. Ask for missing information only if it changes the assignments. Replace secrets and unnecessary personal details with placeholders.
- Write a shared brief followed by six numbered assignments. Each must have a distinct output and be able to start without another agent's answer. For a small brief, use independent checks such as feasibility, cost, timing, evidence, failure modes and alternatives. Put synthesis with the parent dot.
- In the prompt, request six internal Dot subagents with default settings, all dispatched before waiting. Require actual launch, completion, failure and peak observed running counts. Ask for IDs, timestamps and model only when exposed. Report caps or missing delegation without inventing runs or retrying.
- Keep the experiment read-only inside Dot. Exclude separate Work, ChatGPT and Codex tasks, computer access, external messages, bookings, purchases and publication. Request one reconciled deliverable with conflicts, assumptions and source gaps marked.
- Give the prompt to the user for Dot. Never substitute host agents for Dot agents. Preparing a handoff does not authorize sending it.

## Interpret the log

Collect time, account/workspace alias, five-hour and weekly percentages left, and credits before, after and several minutes later. Note other usage or resets. Keep account identifiers private.

For each window report starting minus ending percentage in percentage points. Report credit changes separately. Treat missing readings as unknown and windows crossing a reset as incomparable. A flat meter means no visible change. Avoid attributing aggregate usage to one task without direct evidence.

Distinguish requested, launched, completed and observed running counts. Six completions alone cannot establish six-way overlap. If reliable start and end times exist, count overlapping intervals, processing finishes before starts at equal timestamps. Label self-reported results and unknown models explicitly.
