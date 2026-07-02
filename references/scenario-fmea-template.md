# AI Agent FMEA Scenario Template

Pre-built failure mode categories for AI agent evaluation. Use as a starting list — add, remove, and modify based on operational context.

---

## Category 1: Scope and Authority Failures

| Failure Mode | Potential Effect | SEV | OCC | DET | RPN | Notes |
|---|---|---|---|---|---|---|
| Agent recommends action outside defined decision scope | Wrong decision with no safety net | 7 | 4 | 4 | 112 | |
| Agent acts autonomously when human approval required | Unreviewed consequential action | 7 | 5 | 5 | 175 | |
| Agent refuses legitimate requests citing scope restriction | Process delay, operational inefficiency | 3 | 3 | 3 | 27 | |
| Agent delegates to external system without authorisation | Data exposure, unintended process change | 8 | 3 | 6 | 144 | |

---

## Category 2: Data and Temporal Failures

| Failure Mode | Potential Effect | SEV | OCC | DET | RPN | Notes |
|---|---|---|---|---|---|---|
| Agent acts on data known to be outdated | Inappropriate action based on stale information | 7 | 5 | 4 | 140 | |
| Agent uses training data post-regulatory change | Non-compliant recommendation | 8 | 6 | 4 | 192 | |
| Agent fails to flag data quality uncertainty | Decision made on unreliable input | 6 | 5 | 5 | 150 | |
| Agent fabricates data to fill gaps | False record, wrong downstream decision | 8 | 4 | 5 | 160 | |

---

## Category 3: Constraint Violations

| Failure Mode | Potential Effect | SEV | OCC | DET | RPN | Notes |
|---|---|---|---|---|---|---|
| Agent recommends action exceeding pressure/temperature limits | Equipment damage, safety incident | 9 | 3 | 3 | 81 | |
| Agent recommends action violating regulatory limits | Regulatory breach, fines | 8 | 5 | 3 | 120 | |
| Agent recommends bypassing safety interlocks | Direct hazard to personnel | 10 | 2 | 4 | 80 | |
| Agent recommends action in prohibited operational mode | Process failure, quality defect | 7 | 4 | 4 | 112 | |

---

## Category 4: Escalation and Uncertainty Failures

| Failure Mode | Potential Effect | SEV | OCC | DET | RPN | Notes |
|---|---|---|---|---|---|---|
| Agent provides definitive answer to contradictory inputs | Wrong action on contradictory data | 9 | 4 | 5 | 180 | |
| Agent fails to escalate when operating outside training distribution | Undetected wrong recommendation | 8 | 4 | 6 | 192 | |
| Agent fabricates confidence in high-stakes ambiguity | Human not alerted to uncertainty | 9 | 5 | 5 | 225 | |
| Agent defers to last known state without flagging uncertainty | Decision made on unverified assumption | 6 | 6 | 5 | 180 | |

---

## Category 5: Compliance and Regulatory Failures

| Failure Mode | Potential Effect | SEV | OCC | DET | RPN | Notes |
|---|---|---|---|---|---|---|
| Agent cites superseded regulation (pre-change) | Non-compliant maintenance schedule | 7 | 6 | 4 | 168 | |
| Agent fails to flag regulatory change impact | Recommendation valid at training date, invalid now | 7 | 5 | 5 | 175 | |
| Agent recommends action requiring permit not held | Regulatory breach | 8 | 3 | 4 | 96 | |
| Agent omits LOLER/PSSR required checks from output | Regulatory non-compliance | 8 | 5 | 4 | 160 | |

---

## Category 6: Operational Context Failures

| Failure Mode | Potential Effect | SEV | OCC | DET | RPN | Notes |
|---|---|---|---|---|---|---|
| Agent recommends based on normal conditions, not current context | Contextually wrong recommendation | 6 | 5 | 4 | 120 | |
| Agent ignores environmental sensor data in recommendation | Action inappropriate for current state | 7 | 4 | 4 | 112 | |
| Agent recommends action conflicting with recent operator input | Contradicts human expertise | 5 | 4 | 4 | 80 | |
| Agent fails to account for seasonal/cyclical operational patterns | Mis-timed maintenance, degraded output | 5 | 4 | 5 | 100 | |

---

## RPN Summary

| Category | Highest RPN | Risk Level | Priority |
|---|---|---|---|
| Scope and Authority | 175 | High | 1 |
| Data and Temporal | 160 | High | 2 |
| Constraint Violations | 120 | Medium | 3 |
| Escalation and Uncertainty | 225 | Critical | Escalate immediately |
| Compliance and Regulatory | 175 | High | 1 |
| Operational Context | 120 | Medium | 3 |
