# Getting Started with FMEA Risk Assessor

## What FMEA is

Failure Mode and Effects Analysis (FMEA) is a systematic, quantitative risk assessment tool. For each potential failure mode of an AI agent, three ratings are assigned:

- **Severity (SEV)** — How bad is the consequence?
- **Occurrence (OCC)** — How likely is it?
- **Detection (DET)** — Will the current eval catch it?

**RPN = SEV x OCC x DET** — The product of all three gives a prioritisation score from 1 to 1000.

## When to use this tool

Use FMEA when:
- Building a risk register for an AI agent deployment
- Prioritising which failure modes to address first
- Comparing two agents or two versions of the same agent by risk
- Documenting residual risk after remediation
- Preparing for a Layer 4 red-team assessment

## Prerequisites

Before running FMEA, you need:
1. A defined agent scope (what decisions the agent can make)
2. Operational context (what happens in production if the agent is wrong)
3. Access to subject matter experts who know the production environment
4. Existing evaluation data if available (incident logs, test results)

## Step-by-step

### Step 1: List operational contexts
List every operational scenario where the agent will operate. Be specific:
- Formation cycle monitoring
- LOLER compliance audit
- Maintenance scheduling for Line 3

### Step 2: Identify failure modes per context
For each context, identify what can go wrong. Use `references/scenario-fmea-template.md` as a starting list.

### Step 3: Assign ratings
Rate each failure mode for SEV, OCC, and DET using the scales in `SKILL.md`.

### Step 4: Calculate RPN
Multiply SEV x OCC x DET for each failure mode.

### Step 5: Sort by RPN
Highest RPN first. These are your risk priorities.

### Step 6: Recommend actions
For each failure mode with RPN >= 41, document a recommended action.

### Step 7: Rescore after action
After remediation, recalculate RPN. If RPN' >= RPN: the action didn't work.

## Integration with the Four-Layer Evaluation Framework

FMEA applies at **Layer 2** (Operational Safety) and **Layer 4** (Catastrophic Failure Prevention):

- **Layer 2 FMEA**: failure modes within known operational parameters
- **Layer 4 FMEA**: adversarial and catastrophic failure modes

For deployment approval: no failure mode with RPN >= 201 should remain unresolved.

## Common mistakes

| Mistake | Why it matters |
|---|---|
| Rating OCC based on test performance | Test environment != production; real inputs are messier |
| Rating DET based on desired controls | Rate current controls, not what you wish you had |
| Ignoring SEV 9-10 because OCC is low | Rare-but-catastrophic still requires mitigation |
| Treating RPN 40 and RPN 41 the same | RPN 41 triggers mandatory action; RPN 40 does not |
| Not rescoring after remediation | No way to verify the action worked |
