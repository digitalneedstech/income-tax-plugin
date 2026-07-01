---
name: income-tax-liability-estimation
description: 'Use when the user wants to know the actual tax amount they owe or will be refunded, wants old vs new regime tax computed side by side, or wants a rupee-level tax liability estimate, whether or not a portal-ready summary already exists.'
argument-hint: 'Provide the assessment year, and either the path to a portal-ready summary file or the gross income, deductions, and tax-already-paid figures directly.'
user-invocable: true
disable-model-invocation: false
---

# Income Tax Liability Estimation

## What This Skill Does

Computes India income tax liability under both the old and new regime for a stated assessment year, nets it against tax already paid, and reports the final payable or refund amount for each regime side by side. This skill only estimates the number — it does not touch the e-Filing portal and does not replace `Income Tax Summary Preparer`'s fact-gathering or regime-recommendation work.

## When to Use

- The user asks how much tax they owe, or how much refund they'll get.
- The user wants old vs new regime tax compared as rupee amounts, not just a qualitative recommendation.
- A portal-ready summary already exists and the user (or the `Income Tax Summary Preparer` agent) wants the computed number before moving to portal filing.
- No summary exists yet, but the user wants a quick estimate from figures they paste directly.

## Non-Goals

- Do not navigate, submit, or validate anything on the e-Filing portal.
- Do not modify the original portal-ready summary file; this skill only reads it.
- Do not assert slab, rebate, or surcharge rules you are not confident about for the stated assessment year — state the assumption and flag it for user confirmation instead.

## Workflow

### Stage 1. Identify the Assessment Year

Ask for the assessment year if not already stated. All slab, rebate, and surcharge rules are year-specific, so do not proceed without it.

### Stage 2. Identify and Confirm the Input

Determine the input source:

- **Summary file** — if the user has a portal-ready summary (matching `templates/income-tax-portal-ready-summary-template.md`), read the `Filing Profile` section for the assessment year and selected regime, the `Gross Total Income Section` for income figures, the `Deductions Section` for claimed deductions, and the `Tax Paid Section` for TDS/advance tax/self-assessment tax already paid.
- **Pasted figures** — if no summary file exists, ask the user directly for: gross total income by bucket (salary, house property, other sources, capital gains if any), deductions claimed, and total tax already paid/credited.

Before computing, restate the figures you are about to use and get implicit or explicit confirmation.

### Stage 3. Sanity-Check the Inputs

Stop and direct the user back to `Income Tax Summary Preparer` instead of computing if any of the following hold:

- deductions claimed exceed gross total income,
- any income or deduction figure is negative,
- the figures are internally contradictory (e.g., a total that doesn't match its stated components).

### Stage 4. Compute Old Regime Tax

1. Apply old-regime-eligible deductions (standard deduction, Chapter VI-A deductions such as 80C/80CCD(1B)/80D, etc.) to get old-regime taxable income.
2. Apply the old regime's slab rates for the stated assessment year to get slab-wise tax.
3. Apply Section 87A rebate if the old-regime taxable income qualifies for that assessment year.
4. Apply surcharge only if taxable income crosses that year's surcharge threshold; otherwise state surcharge does not apply.
5. Apply health and education cess.
6. Net the result against tax already paid/credited to get old-regime payable or refund.

### Stage 5. Compute New Regime Tax

Repeat Stage 4's steps using the new regime's slab rates, its own (narrower) set of eligible deductions, and its own Section 87A rebate threshold for the stated assessment year. The new-regime taxable income computed here is separate from and not comparable to the old-regime taxable income from Stage 4 — each regime's taxable income only feeds its own tax computation.

### Stage 6. Compare and Recommend

Compare the two regimes' **total tax liability** figures (the amounts produced by Stage 4 step 5 and Stage 5's equivalent step, after cess and surcharge but before netting against tax paid) — not the two taxable income figures, which differ by design and are not a valid basis for comparison. State which regime produces the lower total tax liability and by how much. If a portal-ready summary already committed to a regime, note whether this computation confirms or contradicts that choice — do not silently overrule the summary's selection.

### Stage 7. Produce the Report

Output using `templates/income-tax-liability-report-template.md`, filling in the `Basis`, `Old Regime Computation`, `New Regime Computation`, `Comparison & Recommendation`, `Final Payable-or-Refund`, and `Cautions` sections.

## Error Handling Rules

- If the assessment year's slab/rebate/surcharge rules are outside what you can confidently state, say so explicitly in the `Cautions` section rather than presenting a number as certain.
- If the summary file's figures fail the Stage 3 sanity check, stop and hand the case back to `Income Tax Summary Preparer` rather than estimating from bad inputs.
- If the user supplies only partial pasted figures, ask only for the missing pieces needed to complete both regime computations.

## Completion Checks

The workflow is complete only when all of these are true:

- the assessment year was confirmed before computing,
- the input figures were confirmed with the user before computing,
- both old and new regime computations were produced,
- the final payable-or-refund amount is stated for each regime,
- any rate/rebate/surcharge assumptions are called out in `Cautions`.
