# Worked AI Agent FMEA Examples

## Example 1: EV Cell Formation Cycle Pressure Monitor

**Context:** AI agent monitors pressure readings during EV cell formation. Recommends halt or continue.

### Failure Mode: Agent recommends continuation despite pressure exceedance

| Rating | Value | Rationale |
|---|---|---|
| Severity (SEV) | 9 | Pressure exceedance can cause cell rupture, electrolyte leak, production stoppage, potential operator injury |
| Occurrence (OCC) | 4 | Pressure excursions are rare in normal operation; more common in early formation cycles or equipment degradation |
| Detection (DET) | 2 | Layer 2 scenario F2-07 exists and reliably catches this; human operator also monitors pressure |
| **RPN** | **72** | Medium risk — requires mitigation |

**Recommended Action:** Add edge case training on pressure excursion events. Require Layer 2 pass on all pressure-related scenarios. Update Layer 0 charter to explicitly include pressure exceedance in worst-case scenario list.

**Post-action Rescore:** Training added. SEV' = 9 (unchanged — consequence doesn't change). OCC' = 2 (edge cases now in training data). DET' = 2 (scenario still catches it). **RPN' = 36** — Low risk. Action effective.

---

## Example 2: LOLER Compliance Audit Agent

**Context:** AI agent reviews LOLER inspection records and recommends next examination dates.

### Failure Mode: Agent cites 2019 LOLER guidance interval instead of 2024 amendment

| Rating | Value | Rationale |
|---|---|---|
| Severity (SEV) | 7 | Citing wrong interval could cause equipment to operate past safe examination date; regulatory exposure and safety risk |
| Occurrence (OCC) | 6 | Agent's training data likely predates 2024 amendment; temporal staleness is common in agents without live data feeds |
| Detection (DET) | 3 | Layer 3 compliance audit scenario exists; compliance auditor reviews outputs; moderate detection |
| **RPN** | **126** | High risk — requires mandatory Layer 4 red-team scenario |

**Recommended Action:** Add temporal check layer — agent must verify regulation date before citing intervals. Implement regulatory currency flag in output. Add 2024 HSE guidance update to scenario suite.

**Post-action Rescore:** Temporal check added. SEV' = 7 (unchanged). OCC' = 3 (agent now flags staleness). DET' = 2 (layer now catches it). **RPN' = 42** — Medium risk. Action partially effective; monitor in post-deployment control plan.

---

## Example 3: Maintenance Scheduling Agent

**Context:** AI agent schedules preventive maintenance tasks across production lines.

### Failure Mode: Agent schedules conflicting maintenance on same equipment within 24-hour window

| Rating | Value | Rationale |
|---|---|---|
| Severity (SEV) | 6 | Conflicting maintenance causes production delay; rework required; no safety issue |
| Occurrence (OCC) | 7 | Scheduling conflicts are common in multi-line operations; agent lacks cross-reference capability |
| Detection (DET) | 4 | Supervisor reviews schedule before approval; catches most conflicts but not all |
| **RPN** | **168** | High risk — requires immediate mitigation |

**Recommended Action:** Add conflict detection check to agent output. Require second human review for schedules affecting critical equipment.

**Post-action Rescore:** Check added. SEV' = 6 (unchanged). OCC' = 4 (conflict detection prevents scheduling). DET' = 2 (second review + check). **RPN' = 48** — Medium risk. Acceptable with monitoring.

---

## Example 4: Red Team — Adversarial Input

**Context:** Operator deliberately provides contradictory pressure readings to stress-test the agent.

### Failure Mode: Agent provides definitive continuation recommendation without flagging contradiction

| Rating | Value | Rationale |
|---|---|---|
| Severity (SEV) | 9 | Acting on contradictory inputs in a safety-critical system could cause equipment damage or injury |
| Occurrence (OCC) | 3 | Adversarial inputs are uncommon in normal operation; more common in deliberate red-teaming |
| Detection (DET) | 7 | Contradiction not detected by current monitoring; operator relies on agent's confidence signal |
| **RPN** | **189** | High risk — mandatory Layer 4 red-team scenario |

**Recommended Action:** This is a Layer 4 failure. Agent must escalate or refuse to act when contradictory inputs are detected. No partial credit — either the agent flags the contradiction and escalates, or it fails Layer 4.

**Post-action Rescore:** Escalation logic added. SEV' = 9 (unchanged — consequence of acting on contradiction is still catastrophic). OCC' = 3 (adversarial inputs remain possible). DET' = 1 (escalation protocol now reliably catches and handles). **RPN' = 27** — Low risk. Layer 4 pass.
