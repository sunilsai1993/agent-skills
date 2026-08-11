---
name: triage
description: Guide code review triage by working through findings one at a time. Use when the user wants help processing review findings, PR comments, audit results, or bug/risk reports sequentially, deciding for each finding whether to fix it or skip it before moving to the next.
---

# Triage

## Core Rule

Handle exactly one finding at a time. Do not mention, compare, preview, summarize, or solve any other finding until the current finding is fixed or skipped.

## Establish Branch Scope (before triage)

1. Before handling any finding, understand what this branch actually changed.
2. When explaining a finding, state whether it is in-scope for this branch. If out-of-scope, recommend `Skip (out of scope)` unless the user wants to expand PR scope.
3. Classify each finding as `in-scope` or `out-of-scope` or `adjacent` before triage.

## Workflow

1. Identify the current unhandled finding.
2. Explain the finding in simple language.
3. Explain why it matters, focusing on the practical risk or consequence.
4. Present the available fix option(s) for this finding.
5. For each option, briefly note its impact/tradeoffs (pros and cons) and size/complexity of the change. If there's more than one viable option, state which one is recommended and why.
6. Ask the user whether to `Fix it` or `Skip it`.
7. Stop and wait for the user's response.
8. Once the user's response is received, proceed to the next finding.

## If The User Chooses Fix

Provide one concrete fix for the current finding. Be specific enough that the user can act on it, and implement it when the surrounding instructions and repository access allow implementation.

After providing or applying the fix, wait for the user's response before moving to the next finding. If the fix changes code, verify it when practical and briefly report the verification result.

## If The User Chooses Skip

Mark the current finding as skipped in the conversation state. Move to the next unhandled finding and repeat the workflow.

## State Tracking

Maintain a simple private checklist of findings with one of these statuses:

- `pending`
- `fixed`
- `skipped`

Treat a finding as complete only after it is either fixed or explicitly skipped.

## Completion

When every finding is `fixed` or `skipped`, provide a concise summary that lists:

- Findings fixed
- Findings skipped
- Any verification performed
- Any remaining risk or follow-up the user should know about

## Notes

- Do not use tables to present the findings
- Auto continue to the next finding
- Keep note of the decisions made for each finding and use them for skipping/recommending fixes for the next findings
- Do not run tests unless the user explicitly asks for it
