---
name: dot-crew
description: Prepare a two-agent draft check or six independent assignments for a ChatGPT dot, or interpret a Dot quota experiment from user-provided readings. Use for Dot delegation prompts, concurrency checks and before-and-after usage comparisons.
---

# Dot Crew

Return one self-contained copyable prompt plus a compact measurement log. If the user only wants analysis, use their existing results without launching another run.

## Choose a workflow

Respect an explicit agent count of two or six. Otherwise choose two when the user wants a single deliverable checked against constraints, or six for independent workstreams. Avoid turning ordinary chat into a permanent delegation rule.

For two, write a prompt assigning the same relevant brief to two internal Dot agents in parallel. A drafts. B independently extracts the requirements without seeing the draft. Tell Dot to compare, correct omissions, flag missing information and return the final result with a short check note. Preserve the original author for follow-ups when available. Use defaults unless requested otherwise. Report model and reasoning settings only if verified. If delegation fails, explain and stop.

## Prepare the handoff

- Identify the decision, audience, constraints and deliverable. Ask for missing information only if it changes the assignments. Replace secrets and unnecessary personal details with placeholders.
- For six, write a shared brief followed by six numbered assignments. Each must have a distinct output and be able to start without another agent's answer. For a small brief, use independent checks such as feasibility, cost, timing, evidence, failure modes and alternatives. Put synthesis with the parent dot.
- For six, request six internal Dot subagents with default settings, all dispatched before waiting. Require actual launch, completion, failure and peak observed running counts. Ask for IDs, timestamps and model only when exposed. Report caps or missing delegation without inventing runs or retrying.
- Keep the experiment read-only inside Dot. Exclude separate Work, ChatGPT and Codex tasks, computer access, external messages, bookings, purchases and publication. Request one reconciled deliverable with conflicts, assumptions and source gaps marked.
- Give the prompt to the user for Dot. Never substitute host agents for Dot agents. Preparing a handoff does not authorize sending it.

## Interpret the log

Collect time, account/workspace alias, five-hour and weekly percentages left, and credits before, after and several minutes later. Note other usage or resets. Keep account identifiers private.

For each window report starting minus ending percentage in percentage points. Report credit changes separately. Treat missing readings as unknown and windows crossing a reset as incomparable. A flat meter means no visible change. Avoid attributing aggregate usage to one task without direct evidence.

Distinguish requested, launched, completed and observed running counts. Six completions alone cannot establish six-way overlap. If reliable start and end times exist, count overlapping intervals, processing finishes before starts at equal timestamps. Label self-reported results and unknown models explicitly.
