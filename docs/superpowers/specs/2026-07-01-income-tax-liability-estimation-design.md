# Income Tax Liability Estimation Skill — Design

## Problem

The plugin currently has two phases: `Income Tax Summary Preparer` (facts + regime guidance + portal-ready markdown handoff) and `Income Tax Portal Filer` (executes the handoff on the e-Filing portal). Neither phase tells the user the actual rupee number: how much tax they still owe, or how much refund they can expect. The user wants that number available after the summary is prepared and before portal filing begins, without turning it into a mandatory third phase.

## Goals

- Compute old-regime and new-regime tax liability side by side, for a stated assessment year, from either a prepared portal-ready summary or figures the user pastes directly.
- Make the estimate available two ways: standalone (user asks directly, any time), and as an offered step at the end of `Income Tax Summary Preparer`'s workflow.
- Keep it a skill, not a new agent — no new required phase, no change to the existing two-agent routing.

## Non-goals

- No portal interaction of any kind.
- No mandatory routing change: `start-income-tax-workflow` keeps its existing two-phase default; this skill is an optional lookup.
- No invention of slab rates, rebate thresholds, or surcharge rules the model isn't confident about for the stated assessment year — surface uncertainty instead of guessing.

## Components

### 1. `skills/income-tax-liability-estimation/SKILL.md` (new)

- `user-invocable: true`, `disable-model-invocation: false` (mirrors `income-tax-salaried-filing`).
- Frontmatter `description` should trigger on phrasing like "how much tax do I owe", "will I get a refund", "compute my tax liability", "old vs new regime tax amount".
- **Inputs accepted** (either one):
  - A portal-ready summary file matching `templates/income-tax-portal-ready-summary-template.md` — pull Gross Total Income section, Deductions section, Tax Paid section, and the assessment year from Filing Profile.
  - Figures pasted directly by the user (gross total income by bucket, deductions claimed, TDS/advance/self-assessment tax paid) when no summary file exists yet.
- **Workflow**:
  1. Identify the assessment year. If unknown, ask.
  2. Identify the input source (summary file vs pasted figures) and confirm the figures being used before computing.
  3. Compute slab-wise tax for the old regime and the new regime independently, using standard applicable slabs, cess, and Section 87A rebate for that assessment year.
  4. Apply surcharge only if income crosses a surcharge threshold; otherwise state that surcharge doesn't apply.
  5. Net each regime's computed tax against the total tax already paid/credited (TDS, advance tax, self-assessment tax) to get a payable or refund figure per regime.
  6. State which regime is more favorable and by how much.
  7. Produce the output using `templates/income-tax-liability-report-template.md`.
- **Constraints**:
  - Do not fabricate slab rates or rebate limits for an assessment year the model isn't confident about — state the uncertainty and ask the user to confirm the applicable rates instead of guessing silently.
  - Do not modify the original portal-ready summary file.
  - If the underlying summary figures look internally inconsistent (e.g., deductions exceed gross income, negative totals), stop and direct the user back to `Income Tax Summary Preparer` instead of computing on bad inputs.
  - Do not touch the e-Filing portal.

### 2. `templates/income-tax-liability-report-template.md` (new)

Sections, in order:

- **Basis** — assessment year, input source (summary file path or pasted figures), figures used.
- **Old Regime Computation** — slab-wise breakup, cess, rebate applied, total tax, net payable/refund after tax paid.
- **New Regime Computation** — same breakup.
- **Comparison & Recommendation** — which regime is cheaper and by how much; note if the summary already committed to one regime and this changes the recommendation.
- **Final Payable-or-Refund** — one-line headline number per regime.
- **Cautions** — rate/rebate assumptions made, anything the user should verify before relying on the number for portal filing.

### 3. `agents/income-tax-summary-preparer.agent.md` (edit)

- After producing the portal-ready markdown summary (end of "Output format" / operating rule 9), add: offer the user the `income-tax-liability-estimation` skill to compute the estimated payable/refund number before moving to portal filing. Non-blocking — the summary is still considered complete without it.

### 4. `CLAUDE.md` (edit)

- Add the new skill to "Claude Plugin Entry Points" as an optional entry point, callable standalone or after summary preparation, explicitly not a required phase.

### 5. `skills/start-income-tax-workflow/SKILL.md` (edit)

- Add a routing rule: if the user's ask is specifically about the tax amount owed/refunded, point at `income-tax-liability-estimation` directly (using a summary file if one exists, otherwise asking for quick figures), without altering the existing two-phase default routing.

## Open risks

- Tax slab/rebate/surcharge rules change by assessment year and by Finance Act amendments; the skill must lean on stating assumptions rather than asserting certainty for years outside well-established public knowledge.
