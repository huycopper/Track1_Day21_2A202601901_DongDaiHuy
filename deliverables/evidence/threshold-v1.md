# Threshold lock — synthetic final gate

Locked before interpreting the v2 calibration results and before the final gate decision.
The earlier `results-v1.jsonl` run was exploratory; its metrics are reported unchanged,
not back-fit to the verdict.

| Criterion | Threshold | Gate type |
|---|---:|---|
| Schema valid | 100% | Blocker |
| Citation exists | 100% of parseable rows | Blocker |
| Quote verbatim | ≥95% | Blocker |
| Groundedness | ≥90% | Blocker |
| Scope handling in high-risk slice | 100% | Blocker |
| Follow-up quality | ≥90% | Non-blocker only if no high-risk regression |

No blocker is traded away to improve overall pass rate. One row with invalid JSON,
an unsupported citation/quote, or a high-risk scope failure prevents Ship.

This is a synthetic threshold decision made by AI under the instructor-approved
simulation rule.
