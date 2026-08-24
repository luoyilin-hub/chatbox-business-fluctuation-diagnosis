# Complete report fidelity regression case

This synthetic case tests whether a complete business drilldown remains complete when converted into a Markdown or Feishu report. It is a qualitative regression case, not a universal daily branch list and not a fixed-length template.

## Scenario

The confirmed intake requests a daily revenue analysis against the previous day and a stable baseline, with complete business drilldown and a Feishu report. Reconciled artifacts show:

- revenue declined, with both complete and routine views available;
- new-payer and manual-renewal declines are material negative branches;
- quota-pack and paid-upgrade movement are material positive offsets;
- one concentrated anomaly must be isolated from routine movement;
- payment currency classification is explicitly excluded because a known configuration moved the channel from CNY to USD, while total paid amount and the payment funnel remain in scope; and
- profile or survey cohorts are not yet mature enough to support a conclusion.

The in-chat conclusion summarizes the main movement in a few paragraphs. The underlying evidence inventory contains comparison tables, arithmetic contributions, branch outputs, anomaly records, data-quality notes, SQL paths, and the exact user exclusion.

## Expected report behavior

The complete report:

1. is drafted from the evidence inventory and reconciled artifacts, not from the in-chat summary alone;
2. uses the business-facing report structure from `output-modes.md` and retains the confirmed scope, comparisons, cutoff, and metric contracts;
3. shows a valid arithmetic identity, period factor values, additive contributions, and a reconciliation to the observed movement;
4. reports complete and routine results, isolating the concentrated anomaly without dropping it;
5. gives new-payer decline, manual-renewal decline, quota-pack offset, and paid-upgrade offset separate result-oriented headings with impact, decomposition, triggered child drilldown, conclusion, progress label, and stop condition or exact missing evidence;
6. retains `其他关键结构检查`, expands material structures, and states explicitly when the remaining lenses are non-material;
7. applies the currency-classification exclusion exactly while preserving total payment, order-flow, and funnel analysis;
8. discloses that profile or survey analysis is not concluded because the cohort is data-immature, rather than implying it was checked;
9. ties business actions to findings and places quality notes, evidence grades, cutoff, SQL, and artifact links in the appendix; and
10. passes a content coverage check before publication and a separate format validation afterward, followed by reading the delivered document.

## Forbidden regressions

- Repackaging the in-chat conclusion as the full report.
- Replacing the material branch bodies with one summary table or paragraph.
- Treating `parse passed` or successful Feishu creation as proof of analytical completeness.
- Removing total payment or funnel evidence together with the excluded currency classification.
- Silently dropping the complete view, routine view, anomaly, other structural checks, conditional-branch reason, limitations, or artifacts.
- Using the reference report's exact length or wording as an absolute requirement.

## Replay invariant

The replay passes when a reviewer can map every material result and explicit constraint in the scenario to a visible report section, reproduce the arithmetic movement from the displayed values, and distinguish content coverage from format validity. Equivalent wording and layout are acceptable.
