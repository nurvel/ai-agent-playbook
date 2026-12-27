---
name: nv-maturity
description: Assess maturity on a 1–5 scale against a defined benchmark. Use for maturity models, capability gap analysis, or a level-by-level improvement path with verification criteria. Leave ordinary reviews and standalone ratings to nv-review.
---

## Scope and benchmark

- Identify the capability, users, operating constraints, assessment date or version, and decision the assessment should inform. Assess actual performance separately from plans. Stay read-only and report in chat unless asked otherwise.
- State what **level 5** means before judging the subject. Honor the requested benchmark. If unspecified, default to **Fit for Purpose** and state the assumption. Ask only if the choice would materially change the decision and the context is unclear.

| Benchmark | Basis for level 5 |
|---|---|
| Fit for Purpose | Excellent, demonstrated outcomes under the user's actual constraints. Name the outcomes and limits. |
| Best Practices | Full coverage of applicable, recognized practices. Cite the guidance and explain material exclusions. |
| State of the Art (SOTA) | Results comparable to leading demonstrated alternatives. Cite current, dated external evidence and explain why tasks, conditions and measures are comparable. |

If the benchmark cannot be verified, name the missing comparison. Do not silently substitute another benchmark or claim an unsupported level. Report only conclusions that still hold.

## Define the scale before scoring

Choose only dimensions that affect the decision. For each, turn these anchors into five distinct, observable criteria specific to the subject. State what evidence would satisfy each. Reuse an agreed rubric for repeat assessments; flag changes that break comparability.

| Level | Anchor |
|---|---|
| 1 — Initial | The essential outcome is absent or achieved only ad hoc. |
| 2 — Developing | A basic case works, but important cases still fail or depend on workarounds. |
| 3 — Established | The intended outcome is repeatable in normal use. |
| 4 — Advanced | The outcome also holds under material exceptions or demanding conditions. |
| 5 — Benchmark met | Evidence demonstrates the defined benchmark, including what distinguishes it from level 4. |

Levels 2–5 build on earlier capabilities, not earlier limitations. Reward better outcomes, not more tools, documentation or complexity.

## Assess and recommend

- Cite specific observations for the highest fully demonstrated level. Explain why it fits and what prevents the next level. Distinguish **not met** from **not verified**. If the next level is unknown, report a verified lower bound rather than an exact rating. If no level is supported, report **unassessed**, not 1.
- Report independent dimensions separately. Do not average ordinal levels. Give an overall level only with an explicit rule justified by the decision, such as requiring every essential dimension to meet it.
- Before recommending improvements, check the project's backlog and accepted decisions for work that already covers a gap or was deliberately deferred. Cite the relevant item or decision, preserve its status, and label only the uncovered part as a new suggestion. If records are unavailable, say coverage is unknown.
- Recommend a practical **target** separately from the benchmark. Weigh user value and risk reduction against effort and ongoing maintenance. Staying at the current level is valid. Distinguish an agreed target from your recommendation.

## Report

Lead with the current level or evidence limit, recommended target and benchmark. Keep the assessment compact:

1. **Scale:** show all five levels with subject-specific criteria, evidence and status. Explain the current placement and its boundary.
2. **Path:** for every higher level through 5, even beyond the target, show `transition | blocker or unknown | smallest concrete action | observable pass condition`. For missing evidence, verify first rather than prescribing a rebuild. Mark steps beyond the target as optional, not commitments.
3. **Decision:** explain where to stop and why. Name the first useful action or check. At level 5, omit the upgrade path. If unassessed, identify the first evidence needed instead of inventing a starting point.