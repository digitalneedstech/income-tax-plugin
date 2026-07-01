---
name: income-tax-salaried-filing
description: 'Use when filing an India income tax return for a salaried individual, preparing ITR-1 online, following the mandatory e-Filing portal step order, checking ITR-1 eligibility, comparing old vs new regime, handling tax payment before submission, and completing e-verification.'
argument-hint: 'Provide assessment year or filing year, salary details, deductions, and whether the user wants advice only or full filing.'
user-invocable: true
disable-model-invocation: false
---

# Income Tax Salaried Filing

## What This Skill Does

This skill gives the agent a mandatory, ordered workflow for helping a salaried individual file an India income tax return through the e-Filing portal. It is intentionally general-first, so custom portal actions or repo-specific automation can be layered on later without changing the core order of operations.

## When to Use

- The user wants to file an India income tax return as a salaried individual.
- The user wants help deciding whether ITR-1 is the right form.
- The user wants step-by-step filing in the correct portal order.
- The user needs old vs new regime guidance before submission.
- The agent is about to navigate the e-Filing portal and should follow a fixed sequence.

## Non-Goals

- Do not pretend this skill fully supports complex non-salaried cases.
- Do not skip to portal submission before validating ITR eligibility and core facts.
- Do not treat the final filing step as autonomous; a final confirmation is still required.

## Mandatory Workflow

Follow these stages in order. Do not skip forward unless an earlier stage is already complete and verified.

### Stage 1. Confirm Scope and Eligibility

1. Confirm the user is filing an India income tax return for the requested year.
2. Confirm whether the user is primarily a salaried individual.
3. Check whether ITR-1 appears applicable before opening the filing flow.
4. Continue with this skill only if the case fits the supported scope well enough.

Use this general eligibility gate for the initial decision:

- Usually continue with ITR-1 if the user is a resident individual with income within the typical ITR-1 scope, such as salary, one house property, permitted interest or other-source income, and total income within the ITR-1 limit for the selected year.
- Pause and re-route if the user clearly has unsupported complexity, such as business income, multiple unsupported house-property situations, larger or unsupported capital gains, NRI or RNOR status, or any other condition that makes ITR-1 unsuitable.

### Stage 2. Collect Prerequisites Before Portal Filing

Collect and confirm the minimum required inputs before starting the portal flow:

- assessment year or enough information to infer it
- salary details and Form 16 information
- TDS and tax credit details
- bank interest and other simple income details
- deduction and exemption details relevant to the chosen regime
- active PAN status and, where relevant, Aadhaar linkage readiness
- at least one refund bank account preference
- mobile or verification channel readiness for e-verification

If facts are missing, ask grouped questions and fill the checklist before moving on.

### Stage 3. Decide the Filing Strategy Before Data Entry

1. Determine whether the user wants advice only or full filing.
2. Compare old vs new regime when the user has enough deduction or exemption detail.
3. Explain the recommended regime in plain language.
4. Mark the recommendation as tentative if the input data is incomplete.

Important rule:

- Decide or at least narrow the regime choice before the deductions section, because visible deduction options and tax computation behavior can depend on the chosen regime and assessment year.

### Stage 4. Start the Official Portal Flow

Use named portal skills or tools first if they exist. Otherwise follow this navigation order:

1. Log in to the e-Filing portal.
2. Go to `e-File > Income Tax Returns > File Income Tax Return`.
3. Select the correct assessment year.
4. Select online filing mode when the workflow is online.
5. If a saved return exists, decide between `Resume Filing` and `Start New Filing`.
6. Select the taxpayer status applicable to the user.
7. Select the correct ITR form.
8. Review the portal's document checklist.
9. Start the filing flow.
10. Select the reason for filing if the portal asks for it.

### Stage 5. Complete the Form Sections in Mandatory Order

Within the ITR-1 filing flow, complete these sections in this order and confirm each one before moving on:

1. Personal Information
2. Gross Total Income
3. Total Deductions
4. Tax Paid
5. Total Tax Liability

Section rules:

- In `Personal Information`, validate prefilled profile details, contact details, filing details, bank details, and regime selection.
- In `Gross Total Income`, review salary and permitted other income, then add or correct missing values.
- In `Total Deductions`, enter only deductions applicable to the chosen regime and the selected year.
- In `Tax Paid`, verify TDS, TCS if relevant, advance tax if any, and self-assessment tax if any.
- In `Total Tax Liability`, review the portal-computed result before proceeding.

Do not continue past a section until:

- the section has been reviewed
- required fields are complete
- the portal accepts the section without blocking validation errors

### Stage 6. Handle the Tax Computation Branch Correctly

After all sections are confirmed, proceed based on the tax computation result.

If tax is payable:

1. Review the demand amount with the user.
2. Prefer `Pay Now` unless the user explicitly wants another route.
3. Complete e-Pay Tax.
4. Return to the filing flow after successful payment.
5. Reconfirm that the payment is reflected before moving ahead.

If there is no demand or a refund is due:

1. Move to `Preview Return`.
2. Review the summary before validation.

### Stage 7. Validate Before Submission

1. On the preview page, confirm the declaration.
2. Proceed to validation.
3. If the portal returns errors, go back to the relevant section, correct them, and re-run validation.
4. Only continue when internal validation passes.
5. Preview again if the portal requires it.
6. Proceed to verification only after upload-level or final validation succeeds.

### Stage 8. Stop for Final Human Confirmation

Before the final irreversible filing action, present a concise checkpoint that includes:

- selected assessment year
- selected ITR form
- selected tax regime
- major income totals
- claimed deductions
- tax payable, nil demand, or refund status
- any residual uncertainties

Require explicit user confirmation before filing.

### Stage 9. Complete Verification

After submission, complete verification in the correct order:

1. Open the verification step.
2. Prefer immediate e-verification when possible.
3. If the user chooses `e-Verify Later`, remind them about the deadline and risk of an invalid return if not verified in time.
4. If the user chooses physical ITR-V, explain that signed dispatch is still required within the applicable time limit.
5. Capture the acknowledgement number and transaction details after successful verification.

### Stage 10. Close the Filing Session Properly

At the end of the workflow:

1. Summarize what was filed.
2. Summarize why the regime and deduction path were chosen.
3. Mention payment, refund, or no-demand status.
4. Remind the user to retain proofs and acknowledgements.
5. Remember durable preferences for future filing only when appropriate.

## Error Handling Rules

- If the portal session expires, re-establish session state before re-entering data.
- If a validation error occurs, fix the smallest blocking issue first instead of restarting the whole return.
- If the portal prefill conflicts with user-provided facts, surface the mismatch and ask which source should control.
- If the form selected appears wrong after eligibility review, stop and switch form strategy before continuing.
- If a payment succeeds outside the immediate filing view, verify that the challan or payment state is reflected before moving on.

## Completion Checks

The workflow is complete only when all of these are true:

- the chosen ITR path matches the user profile closely enough
- all mandatory sections were completed in order
- tax computation was reviewed
- any payable tax branch was resolved
- final confirmation was obtained
- submission and verification status were clearly explained
- acknowledgement or next verification step was recorded

## Reference

See [official-itr1-notes.md](./references/official-itr1-notes.md) for the general official basis used for this first version.