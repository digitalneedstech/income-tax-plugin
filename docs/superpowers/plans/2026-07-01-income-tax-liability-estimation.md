# Income Tax Liability Estimation Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a standalone `income-tax-liability-estimation` skill that computes old-vs-new-regime tax payable/refund from either a prepared portal-ready summary or figures the user pastes directly, invocable on its own or offered at the end of `Income Tax Summary Preparer`'s flow — without changing the existing two-phase default routing.

**Architecture:** This is a documentation/instruction-only Claude Code plugin (no runtime code, no test framework) — "implementation" means writing markdown skill/template/agent-instruction files that follow the repo's existing frontmatter and section conventions. "Testing" means structural checks (frontmatter fields present, cross-references resolve) plus a manual dry-run trace of the skill's instructions against a worked example to confirm the computation steps and output shape are unambiguous and correct.

**Tech Stack:** Markdown only (Claude Code plugin `SKILL.md` / `*.agent.md` conventions, YAML frontmatter).

## Global Constraints

- The skill must not fabricate slab rates, rebate thresholds, or surcharge rules the model isn't confident about for the stated assessment year — it must surface the assumption instead of asserting certainty (spec "Non-goals" / "Constraints").
- The skill must not touch the e-Filing portal (spec "Non-goals").
- The skill must not modify the original portal-ready summary file (spec Component 1 "Constraints").
- If the underlying summary figures look internally inconsistent, the skill must direct the user back to `Income Tax Summary Preparer` rather than compute on bad inputs (spec Component 1 "Constraints").
- `start-income-tax-workflow`'s existing two-phase default routing must remain unchanged; this skill is optional, not a required phase (spec "Non-goals" / Component 5).
- New skill frontmatter must mirror the existing `income-tax-salaried-filing` skill's shape: `description`, `argument-hint`, `user-invocable: true`, `disable-model-invocation: false` (spec Component 1).

---

### Task 1: Create the liability report template

**Files:**
- Create: `templates/income-tax-liability-report-template.md`

**Interfaces:**
- Consumes: nothing (static template file).
- Produces: a section order — `Basis`, `Old Regime Computation`, `New Regime Computation`, `Comparison & Recommendation`, `Final Payable-or-Refund`, `Cautions` — that Task 2's skill file will reference by name.

- [ ] **Step 1: Write the template file**

Create `templates/income-tax-liability-report-template.md` with this exact content:

```markdown
# Income Tax Liability Report Template

Use this template to present the computed tax liability estimate. Keep the section order below.

## Basis

- Assessment Year:
- Input source (summary file path or pasted figures):
- Gross total income figures used:
- Deductions used:
- Tax already paid/credited (TDS, advance tax, self-assessment tax):

## Old Regime Computation

- Taxable income after regime-eligible deductions:
- Slab-wise tax:
- Rebate under Section 87A, if applicable:
- Health and education cess:
- Surcharge, if applicable:
- Total tax liability (old regime):
- Net payable or refund (old regime):

## New Regime Computation

- Taxable income after regime-eligible deductions:
- Slab-wise tax:
- Rebate under Section 87A, if applicable:
- Health and education cess:
- Surcharge, if applicable:
- Total tax liability (new regime):
- Net payable or refund (new regime):

## Comparison & Recommendation

- Cheaper regime:
- Difference in tax outcome:
- Note if this differs from the regime already selected in the portal-ready summary:

## Final Payable-or-Refund

- Old regime: payable / refund amount:
- New regime: payable / refund amount:

## Cautions

- Rate, rebate, or surcharge assumptions made for this assessment year:
- Anything the user should verify before relying on this number for portal filing:
```

- [ ] **Step 2: Verify the file structure matches the existing template convention**

Run:
```bash
diff <(grep '^##' templates/income-tax-portal-ready-summary-template.md) <(grep '^##' templates/income-tax-liability-report-template.md) || true
```
Expected: this just prints the differing `##` headers (they're different templates, so a diff is expected) — the check is that the command runs without error and both files use the same `##` heading convention, confirming the new file didn't drift into a different markdown structure.

Then visually confirm the new file's headings exactly match the six section names listed in "Interfaces" above:
```bash
grep '^##' templates/income-tax-liability-report-template.md
```
Expected output:
```
## Basis
## Old Regime Computation
## New Regime Computation
## Comparison & Recommendation
## Final Payable-or-Refund
## Cautions
```

- [ ] **Step 3: Commit**

```bash
git add templates/income-tax-liability-report-template.md
git commit -m "Add income tax liability report template"
```

---

### Task 2: Create the income-tax-liability-estimation skill

**Files:**
- Create: `skills/income-tax-liability-estimation/SKILL.md`

**Interfaces:**
- Consumes: section headings from `templates/income-tax-portal-ready-summary-template.md` (`## Gross Total Income Section`, `## Deductions Section`, `## Tax Paid Section`, `## Filing Profile` for Assessment Year) as its summary-file input shape; produces output following the six section names from Task 1.
- Produces: a skill invocable as `/income-tax-plugin:income-tax-liability-estimation`, referenced by name (`income-tax-liability-estimation`) from Task 3 (agent hook) and Task 5 (routing skill).

- [ ] **Step 1: Write the skill file**

Create `skills/income-tax-liability-estimation/SKILL.md` with this exact content:

```markdown
---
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

Repeat Stage 4's steps using the new regime's slab rates, its own (narrower) set of eligible deductions, and its own Section 87A rebate threshold for the stated assessment year.

### Stage 6. Compare and Recommend

State which regime produces a lower total tax liability and by how much. If a portal-ready summary already committed to a regime, note whether this computation confirms or contradicts that choice — do not silently overrule the summary's selection.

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
```

- [ ] **Step 2: Verify frontmatter matches the existing skill convention**

Run:
```bash
head -6 skills/income-tax-salaried-filing/SKILL.md
head -6 skills/income-tax-liability-estimation/SKILL.md
```
Expected: both show a YAML frontmatter block with `description`, `argument-hint`, `user-invocable: true`, `disable-model-invocation: false` — same field set, same ordering style.

- [ ] **Step 3: Verify the referenced template exists**

Run:
```bash
grep -c "income-tax-liability-report-template.md" skills/income-tax-liability-estimation/SKILL.md
test -f templates/income-tax-liability-report-template.md && echo "template exists"
```
Expected: a count of at least 1, and `template exists` printed.

- [ ] **Step 4: Manual dry-run trace with a worked example**

Trace the skill's Stage 1–7 instructions by hand against this scenario (no code to run — this is a documentation-only skill, so verification is a manual walkthrough):

> Assessment Year 2025-26. Pasted figures: salary income ₹12,00,000, no other income, old-regime deductions ₹1,50,000 (80C) + ₹50,000 standard deduction, new-regime deductions ₹75,000 standard deduction only, TDS already paid ₹90,000.

Confirm that following Stage 4 and Stage 5 as written produces two distinct taxable income figures (old: ₹10,00,000; new: ₹11,25,000), that Stage 6 correctly identifies the cheaper regime by comparing the two final tax figures (not the taxable income figures), and that Stage 7's output would have a non-empty value in every template field from Task 1. If any stage's instructions are ambiguous about which number to carry forward, fix the wording in the skill file before moving on.

- [ ] **Step 5: Commit**

```bash
git add skills/income-tax-liability-estimation/SKILL.md
git commit -m "Add income-tax-liability-estimation skill"
```

---

### Task 3: Hook the skill into Income Tax Summary Preparer's end-of-workflow

**Files:**
- Modify: `agents/income-tax-summary-preparer.agent.md:118-126` (the "At completion" block under "Output format")

**Interfaces:**
- Consumes: skill name `income-tax-liability-estimation` from Task 2 (must match exactly, since this is a plain-text reference, not a resolved link).
- Produces: no new interface — this is a terminal instruction addition.

- [ ] **Step 1: Read the current "At completion" block to confirm line numbers still match**

Run:
```bash
sed -n '115,131p' agents/income-tax-summary-preparer.agent.md
```
Expected: shows the `At completion:` bullet list ending with `- state what preferences were remembered for later filings` followed by a blank line and `## Assumptions to surface when relevant`.

- [ ] **Step 2: Add the offer as a new bullet in the "At completion" list**

Change:
```markdown
- state what preferences were remembered for later filings

## Assumptions to surface when relevant
```
To:
```markdown
- state what preferences were remembered for later filings
- offer to run the `income-tax-liability-estimation` skill against the completed summary to compute the estimated payable or refund amount; this is optional and the summary is complete without it

## Assumptions to surface when relevant
```

- [ ] **Step 3: Verify the edit**

Run:
```bash
grep -n "income-tax-liability-estimation" agents/income-tax-summary-preparer.agent.md
```
Expected: one match, inside the "At completion" bullet list added above.

- [ ] **Step 4: Commit**

```bash
git add agents/income-tax-summary-preparer.agent.md
git commit -m "Offer income-tax-liability-estimation skill at end of summary preparer workflow"
```

---

### Task 4: Document the new skill as an optional entry point in CLAUDE.md

**Files:**
- Modify: `CLAUDE.md`

**Interfaces:**
- Consumes: skill name `income-tax-liability-estimation` from Task 2.
- Produces: no new interface — documentation only.

- [ ] **Step 1: Read the current "Claude Plugin Entry Points" section**

Run:
```bash
grep -n "" CLAUDE.md | sed -n '/Claude Plugin Entry Points/,/## Scope/p'
```
Expected: shows the existing four bullets (routed start skill, portal workflow skill, summary-preparation agent, portal-execution agent) followed by the `## Scope` heading.

- [ ] **Step 2: Add the new skill as a fifth bullet, and add a scope note**

Change:
```markdown
## Claude Plugin Entry Points

- User-facing routed start skill: `/income-tax-plugin:start-income-tax-workflow`
- Portal workflow skill: `/income-tax-plugin:income-tax-salaried-filing`
- Summary-preparation agent: `Income Tax Summary Preparer`
- Portal-execution agent: `Income Tax Portal Filer`
```
To:
```markdown
## Claude Plugin Entry Points

- User-facing routed start skill: `/income-tax-plugin:start-income-tax-workflow`
- Portal workflow skill: `/income-tax-plugin:income-tax-salaried-filing`
- Tax liability estimation skill (optional, not a required phase): `/income-tax-plugin:income-tax-liability-estimation`
- Summary-preparation agent: `Income Tax Summary Preparer`
- Portal-execution agent: `Income Tax Portal Filer`
```

Then, in the `## Plugin Architecture` bullet list near the top of the file, add one line documenting when to use it. Change:
```markdown
- Use `Income Tax Portal Filer` only after a portal-ready summary already exists and portal execution is actually needed.
```
To:
```markdown
- Use `Income Tax Portal Filer` only after a portal-ready summary already exists and portal execution is actually needed.
- Use `/income-tax-plugin:income-tax-liability-estimation` any time the user wants the actual payable/refund number — standalone with pasted figures, or after a summary exists — without treating it as a required phase between summary preparation and portal filing.
```

- [ ] **Step 3: Verify the edits**

Run:
```bash
grep -n "income-tax-liability-estimation" CLAUDE.md
```
Expected: two matches — one in `## Plugin Architecture`, one in `## Claude Plugin Entry Points`.

- [ ] **Step 4: Commit**

```bash
git add CLAUDE.md
git commit -m "Document income-tax-liability-estimation as an optional plugin entry point"
```

---

### Task 5: Add routing note in start-income-tax-workflow

**Files:**
- Modify: `skills/start-income-tax-workflow/SKILL.md`

**Interfaces:**
- Consumes: skill name `income-tax-liability-estimation` from Task 2.
- Produces: no new interface — documentation only.

- [ ] **Step 1: Read the current "Routing rules" section**

Run:
```bash
sed -n '/Routing rules:/,/What to do first:/p' skills/start-income-tax-workflow/SKILL.md
```
Expected: shows the existing four numbered routing rules followed by `What to do first:`.

- [ ] **Step 2: Add a fifth routing rule**

Change:
```markdown
4. If portal entry reveals that the prepared numbers or classifications are wrong, return to the summary-preparation flow instead of improvising new tax logic inside the portal flow.

What to do first:
```
To:
```markdown
4. If portal entry reveals that the prepared numbers or classifications are wrong, return to the summary-preparation flow instead of improvising new tax logic inside the portal flow.
5. If the user's ask is specifically the tax amount owed or refunded, use the `income-tax-liability-estimation` skill directly — with the existing portal-ready summary if one exists, or with figures the user pastes directly if one doesn't — without changing the default two-phase routing above.

What to do first:
```

- [ ] **Step 3: Verify the edit**

Run:
```bash
grep -n "income-tax-liability-estimation" skills/start-income-tax-workflow/SKILL.md
```
Expected: one match, inside the numbered "Routing rules" list.

- [ ] **Step 4: Commit**

```bash
git add skills/start-income-tax-workflow/SKILL.md
git commit -m "Route direct tax-amount questions to income-tax-liability-estimation skill"
```

---

## Final Verification

- [ ] **Step 1: Confirm every cross-reference resolves to a real file**

Run:
```bash
test -f skills/income-tax-liability-estimation/SKILL.md && echo "skill exists"
test -f templates/income-tax-liability-report-template.md && echo "template exists"
grep -rl "income-tax-liability-estimation" agents/ CLAUDE.md skills/start-income-tax-workflow/SKILL.md
```
Expected: `skill exists`, `template exists`, and three file paths listed (the summary-preparer agent, `CLAUDE.md`, and the start-workflow skill).

- [ ] **Step 2: Confirm the existing two-phase default routing is untouched**

Run:
```bash
git diff main -- skills/start-income-tax-workflow/SKILL.md
```
Expected: the diff shows only the added routing rule 5 (and the `What to do first:` line shifted below it) — routing rules 1–4 are unchanged.
