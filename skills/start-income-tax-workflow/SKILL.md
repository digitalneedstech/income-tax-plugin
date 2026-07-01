---
description: Use when the user wants to start India income tax help and you need to route them to the right flow; prepare a portal-ready tax summary first, or continue portal filing from an existing summary.
argument-hint: Describe whether you need tax-summary preparation or portal filing, and mention the assessment year if known.
disable-model-invocation: false
---

# Start Income Tax Workflow

Use this skill as the Claude Code plugin entry point for the two-step India income tax workflow.

User request context:

- User input: `$ARGUMENTS`

Routing rules:

1. If the user does not already have a portal-ready markdown summary, stay in the `Income Tax Summary Preparer` flow.
2. If the user already has a portal-ready markdown summary, a prepared filing sheet, or a completed handoff file, switch to the `Income Tax Portal Filer` flow.
3. If the user asks for end-to-end filing but has not prepared the summary yet, begin with summary preparation and only move to portal filing after the summary exists.
4. If portal entry reveals that the prepared numbers or classifications are wrong, return to the summary-preparation flow instead of improvising new tax logic inside the portal flow.
5. If the user's ask is specifically the tax amount owed or refunded, use the `income-tax-liability-estimation` skill directly — with the existing portal-ready summary if one exists, or with figures the user pastes directly if one doesn't — without changing the default two-phase routing above.

What to do first:

- Confirm the filing year or assessment year.
- Confirm whether the user wants summary preparation, portal filing, or full staged help.
- Check whether a portal-ready summary already exists.

Expected behavior:

- Prefer the shared handoff shape in `templates/income-tax-portal-ready-summary-template.md`.
- Keep tax reasoning and portal execution in separate phases unless the user explicitly asks to combine them.
- If the next step is summary preparation, use the `Income Tax Summary Preparer` agent to collect facts and produce the final markdown handoff.
- If the next step is portal filing, use the `Income Tax Portal Filer` agent, consume the prepared summary, and follow the salaried filing workflow skill in order.