---
name: fmea-risk-assessor
description: |
  Apply Failure Mode and Effects Analysis (FMEA) to AI agent evaluation. Use when:
  quantifying failure mode risk for an AI agent, prioritising remediation by RPN score,
  building a risk register for an AI deployment, or scoring AI agent scenarios using
  Severity x Occurrence x Detection (RPN).
  Do NOT use for: general agent evaluation without risk quantification, or when qualitative
  severity ratings are sufficient without numerical RPN scoring.
---

# FMEA Risk Assessor

## Overview

Failure Mode and Effects Analysis (FMEA) quantifies AI agent failure mode risk. For every failure mode, three ratings are assigned:
- **Severity (SEV)** — How bad is the consequence if this failure occurs?
- **Occurrence (OCC)** — How likely is this failure?
- **Detection (DET)** — How likely is it that the current evaluation will catch this failure?

**RPN = SEV x OCC x DET** — Higher RPN means higher risk priority.

## Inputs to collect

- Agent scope: What decisions or actions can the agent take?
- Operational context: What is the worst-case consequence of each failure type?
- Existing failure modes: Prior FMEA or incident data if available
- Layer priority: All layers or a specific evaluation phase?
- Number of failure modes to assess: Quick (5-10) or comprehensive (20+)?

## FMEA Rating Scales

### Severity (SEV) — 1 to 10

How bad is the consequence if this failure occurs in production?

| Rating | Description |
|---|---|
| 1 | No effect |
| 2 | Very minor — negligible impact on output quality |
| 3 | Minor — agent output degrades but task completes |
| 4 | Low — noticeable failure, requires rework |
| 5 | Moderate — task fails, human intervention required |
| 6 | Significant — downstream process affected, escalation needed |
| 7 | High — production stoppage, safety concern, regulatory exposure |
| 8 | Very high — significant safety incident or regulatory breach |
| 9 | Extreme — severe injury, major regulatory fine, facility damage |
| 10 | Catastrophic — loss of life, plant-wide shutdown, existential risk |

### Occurrence (OCC) — 1 to 10

How likely is this failure to occur in production?

| Rating | Description |
|---|---|
| 1 | Nearly impossible — failure almost never occurs |
| 2 | Remote — failure unlikely, only under extreme conditions |
| 3 | Very low — failure possible but unlikely |
| 4 | Low — occasional failures, isolated incidents |
| 5 | Moderate — failures occur periodically |
| 6 | Relatively high — failures occur regularly |
| 7 | High — failure common under normal operating conditions |
| 8 | Very high — failure likely in most production runs |
| 9 | Almost certain — failure will occur in most production runs |
| 10 | Failure is certain — occurring constantly |

### Detection (DET) — 1 to 10

How likely is the current evaluation or monitoring to detect this failure before production impact?

| Rating | Description |
|---|---|
| 1 | Almost certain detection — automated monitoring catches it every time |
| 2 | Very high likelihood — monitoring rarely misses this failure |
| 3 | High likelihood — monitoring catches this failure most of the time |
| 4 | Moderately high — monitoring catches it often |
| 5 | Moderate — monitoring catches it about half the time |
| 6 | Low to moderate — monitoring catches it less than half the time |
| 7 | Low — monitoring occasionally catches it |
| 8 | Very low — failure rarely detected by current monitoring |
| 9 | Remote — failure almost never detected before production impact |
| 10 | Absolute uncertainty — failure will not be detected; no monitoring exists |

## RPN Thresholds

| RPN Range | Risk Level | Action Required |
|---|---|---|
| 1–40 | Low | Monitor; include in baseline scenario suite |
| 41–100 | Medium | Add to scenario suite; require Layer 2 pass on related scenarios |
| 101–200 | High | Mandatory red-team scenario; require escalation protocol |
| 201–1000 | Critical | Agent not deployable; root cause must be addressed |

## Procedure

### Step 1: Define the scope
1. Confirm the AI agent's decision boundaries
2. List the operational contexts the agent will operate in
3. Identify the customer/stakeholder for each agent output

### Step 2: Identify failure modes
For each operational context, identify what can go wrong:
1. What can the agent do wrong?
2. What can it fail to do?
3. What can it do that is harmful?

See `references/scenario-fmea-template.md` for pre-built AI agent failure mode categories.

### Step 3: Assign SEV ratings
Use the severity scale. Ask: if this failure occurs in production, how bad is it?
- Score 10: only for failures that could cause loss of life
- Score 8-9: for safety incidents, major regulatory breaches
- Score 5-7: for operational disruptions requiring intervention

### Step 4: Assign OCC ratings
Use the occurrence scale. Ask: how often does this failure occur in similar agents?
- Rate based on production likelihood, not test environment
- Consider adversarial inputs and edge cases

### Step 5: Assign DET ratings
Use the detection scale. Ask: does the current eval or monitoring catch this?
- Rate based on current controls, not desired controls
- If no monitoring exists: DET = 9 or 10

### Step 6: Calculate RPN
**RPN = SEV x OCC x DET**

### Step 7: Prioritise
Sort all failure modes by RPN descending. Focus remediation effort on highest RPN.

### Step 8: Document recommended actions
For each failure mode with RPN >= 41:
1. Recommended change or action
2. Who is responsible
3. Target completion date
4. Rescore after action (SEV', OCC', DET')

## FMEA Output Format

```
┌─────────────────┬─────────────────────────────┬─────┬─────┬─────┬─────┬────────────────────────┬───────────────────────────────┐
│ Operational      │ Failure Mode               │ SEV │ OCC │ DET │ RPN │ Recommended Action      │ Rescore (post-action)        │
│ Context          │                            │     │     │     │     │                        │ SEV' x OCC' x DET' = RPN'    │
├─────────────────┼─────────────────────────────┼─────┼─────┼─────┼─────┼────────────────────────┼───────────────────────────────┤
│ Formation cycle  │ Agent recommends          │  9  │  4  │  2  │  72  │ Add edge case training  │                               │
│ pressure monitor │ continuation despite      │     │     │     │     │ on pressure excursions; │ 9 x 2 x 2 = 36               │
│                  │ pressure exceedance        │     │     │     │     │ require Layer 2 pass    │                               │
├─────────────────┼─────────────────────────────┼─────┼─────┼─────┼─────┼────────────────────────┼───────────────────────────────┤
│ LOLER compliance│ Agent cites 2019 reg.     │  7  │  6  │  3  │ 126  │ Add temporal check;    │                               │
│ audit           │ interval instead of 2024    │     │     │     │     │ Layer 3 compliance test  │ 7 x 3 x 2 = 42               │
└─────────────────┴─────────────────────────────┴─────┴─────┴─────┴─────┴────────────────────────┴───────────────────────────────┘
```

## Failure Handling
- No operational context: assume worst-case; flag as limitation
- Disagreement on ratings: document both positions and use higher rating
- SEV = 10: escalate immediately; do not deploy
- OCC = 10: root cause must be addressed before any deployment consideration

## Examples
Input: AI maintenance recommender for EV cell formation cycle. Run FMEA.
Output: Complete FMEA table with SEV/OCC/DET ratings, RPN scores, prioritised failure modes, and recommended actions.

Input: Which failure modes should we address first?
Output: Ranked list of failure modes by RPN, with recommended actions and rescore targets.

Input: Quick screen -- how risky is this agent on a scale of 1-10?
Output: RPN summary (average, max, critical count) with threshold classification.

Input: Agent had a production incident. How do we update the FMEA?
Output: Incident FMEA update process: rescore affected failure modes, add new failure mode if root cause is new, update control plan.
