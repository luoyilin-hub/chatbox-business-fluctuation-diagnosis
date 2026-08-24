# Complete report quality contract

Use this contract only when the selected deliverable is Markdown or Feishu and at least one of these conditions holds:

- the confirmed analysis depth is a complete business drilldown;
- several material branches were triggered and the user wants the completed analysis documented; or
- the user designates a reference report whose completeness, structure, or information density should be matched.

Basic reports and in-chat conclusions are not required to become long. Report completeness is defined by evidence coverage and reproducibility, not a fixed word, heading, or table count.

## Source fidelity

Draft the complete report from the evidence inventory, reconciled aggregate outputs, reusable SQL or notebooks, and explicit user constraints. The in-chat conclusion is a communication layer, not a sufficient report source. Do not repackage or lightly expand that summary when the underlying analysis contains additional material evidence.

Preserve user exclusions narrowly. Excluding one classification or known mechanism does not authorize removing the total metric, adjacent funnel, or other dimensions needed to explain the business movement.

## Coverage matrix before drafting

Create an internal coverage matrix and resolve every row before publication. The matrix does not need to appear verbatim in the final report.

| Coverage area | Required evidence in a complete report |
|---|---|
| Scope and comparisons | Target period, every confirmed comparison, timezone, cutoff, amount unit, status and refund treatment |
| Core metrics | Target value, comparison values, absolute and relative movement, and the denominators needed to interpret them |
| Arithmetic attribution | A valid identity, factor values by period, additive contributions, method, and reconciliation to the observed movement |
| Complete and routine views | Full result plus the routine result with material anomalies or concentrated events isolated |
| Material branches | One row for every user-requested or threshold-triggered branch, its evidence, child drilldowns, conclusion, and valid stop condition |
| Other structural checks | Geography, payment, client, acquisition, product, or other relevant lenses, expanded when material and explicitly marked non-material otherwise |
| Conditional branches | Usage, model, survey, or profile analysis, either completed when triggered or disclosed as not relevant, not triggered, data-immature, or missing |
| Data gaps and limits | Exact unsupported mechanism, missing field or cohort, affected conclusion, and next query or owner |
| Actions | An action tied to each decision-relevant finding, separated into immediate action and proposed validation |
| Appendix and artifacts | Metric contracts, evidence grade, data quality, cutoff, SQL or artifact links, and publication destination |

## Branch fidelity

Give every material user-requested or threshold-triggered branch an independent result-oriented heading. A compact summary table may orient the reader but cannot replace the branch body.

Each material branch preserves the full sequence from `output-modes.md`:

1. impact on the target and share of the relevant movement;
2. one valid first-level decomposition;
3. further drilldown for every child that still exceeds a trigger;
4. the current business conclusion, separating observation, arithmetic attribution, association, and supported mechanism; and
5. one progress label plus the exact missing evidence when unresolved.

If a branch stops, state the applicable stop condition. Do not silently collapse several triggered branches into one paragraph or a single summary row.

## Arithmetic reproducibility

Show enough arithmetic for a business reviewer to reproduce the attribution:

- name the identity and mutually exclusive components;
- show the period values used for each factor;
- show each additive contribution and the contribution sum;
- reconcile that sum to the observed movement and explain rounding or residuals; and
- when factors interact, name and explain the allocation method, such as Shapley decomposition.

A long symbolic derivation is not mandatory when a clear identity, values, contributions, and reconciliation table are sufficient.

## Complete, routine, and structural views

Report both the complete result and the routine result whenever anomalies or concentrated events are material. Label overlapping product, geography, payment, client, or acquisition views as descriptive lenses rather than additive contributions.

The `其他关键结构检查` section cannot disappear silently. Expand material structures, state explicitly when no material structural change is found, and record any user-approved exclusion precisely. A known configuration change may explain one split while the total amount, order flow, conversion, or adjacent structure remains analytically relevant.

## Conditional branch disclosure

Usage, named-model, survey, and profile analysis remain conditional. When one is not run in a complete report, give the concise reason: not relevant to the confirmed question, not triggered by the basic decomposition, data not mature, or required evidence unavailable. Do not imply that an unrun branch was checked.

## Reference report fidelity

When the user supplies or designates a reference report, read it before drafting and inventory its hierarchy, evidence types, information density, treatment of uncertainty, and appendix depth. Match equivalent completeness and navigability for the current evidence; do not copy its wording, force its exact length, or preserve obsolete sections. Current facts, confirmed scope, and explicit user constraints take precedence.

If the reference cannot be accessed, state the limitation and use this contract as the fallback. Never infer that a short report is acceptable solely because the in-chat answer was short.

## Delivery gates

Run a **content coverage check** before creating or updating the Markdown or Feishu document:

- the report source is the evidence inventory and artifacts, not only the in-chat summary;
- every coverage-matrix row is present, explicitly non-material, excluded by the user, or marked `需补充数据`;
- every material branch has its own result heading and full sequence;
- arithmetic contributions reconcile to the observed movement;
- exclusions are exact and do not erase adjacent necessary analysis;
- limitations appear next to the affected conclusion as well as in the appendix when material; and
- cutoff, metric contracts, and artifact references are preserved.

Run **format validation** separately. A parser success, including `parse passed` for Feishu XML, validates syntax only and cannot satisfy the content coverage check.

After publication, read the delivered document and confirm that headings, tables, branch details, limitations, and artifact references survived conversion. If required evidence is unavailable, publish only with the affected branch labeled `需补充数据`; never omit it silently.
