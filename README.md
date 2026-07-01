# Income Tax Plugin

Income Tax Plugin is a Claude Code plugin for India income tax filing workflows. It is designed primarily for salaried individual taxpayers and separates tax reasoning from portal execution so each phase stays explicit, reviewable, and easier to correct.

## What This Plugin Does

- routes users into the correct tax-help workflow
- prepares a portal-ready tax summary before filing begins
- supports ITR-1 oriented salaried filing on the India e-Filing portal
- compares old vs new tax regime when enough data is available
- keeps tax analysis and portal actions as separate stages

## Workflow Design

The plugin follows a two-stage model.

1. `Income Tax Summary Preparer`
   Collects facts, reviews salary and deduction details, compares old vs new regime where needed, and produces a portal-ready markdown handoff.

2. `Income Tax Portal Filer`
   Uses the prepared summary to guide portal execution in the correct order for salaried income tax filing.

If portal filing reveals that prepared values or classifications are wrong, the workflow should return to the summary-preparation stage instead of improvising new tax logic during portal entry.

## Entry Points

- Start workflow skill: `/income-tax-plugin:start-income-tax-workflow`
- Salaried filing skill: `/income-tax-plugin:income-tax-salaried-filing`
- Tax liability estimation skill (optional, not a required phase): `/income-tax-plugin:income-tax-liability-estimation`
- Summary agent: `Income Tax Summary Preparer`
- Portal agent: `Income Tax Portal Filer`

## Supported Scope

- India income tax workflows
- primary focus on salaried individual taxpayers
- ITR-1 style filing assistance when the case fits supported eligibility

This plugin is not intended to silently handle unsupported complex cases. If the filing scenario does not fit the supported scope, the workflow should pause and re-route instead of forcing the wrong filing path.

## Shared Handoff

The summary-preparation and portal-filing stages should use the shared handoff template in `templates/income-tax-portal-ready-summary-template.md`.

## Repository Structure

- `agents/` contains the workflow-specific agents
- `skills/` contains the routed start flow and salaried filing workflow
- `templates/` contains the shared portal-ready summary template
- `.claude-plugin/` contains plugin metadata for publishing and discovery

## Intended Use

Use this plugin when a user needs guided India income tax support inside Claude Code, especially when the task needs structured fact collection first and portal filing second.