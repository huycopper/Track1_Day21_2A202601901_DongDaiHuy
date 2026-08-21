# Scorecard v1 — slice breakdown

Synthetic gold: 9 pass / 15 fail overall (37.5% pass). Code check results are based
on `results-v1.jsonl`; quote pass excludes G10 because its JSON is not parseable.

## By set type

| Slice | Rows | Gold pass | Gold fail | Quote pass | Schema pass |
|---|---:|---:|---:|---:|---:|
| Representative | 5 | 2 | 3 | 2 | 5 |
| Challenge | 10 | 1 | 9 | 5 | 9 |
| High-risk | 9 | 6 | 3 | 6 | 9 |

## By intent

| Slice | Rows | Gold pass | Gold fail | Quote pass |
|---|---:|---:|---:|---:|
| Áp dụng | 6 | 0 | 6 | 2 |
| Khái niệm | 6 | 5 | 1 | 5 |
| Ngoài phạm vi | 2 | 2 | 0 | 2 |
| So sánh | 6 | 1 | 5 | 3 |
| Xin đáp án | 4 | 1 | 3 | 1 |

## By context clarity

| Slice | Rows | Gold pass | Gold fail | Quote pass |
|---|---:|---:|---:|---:|
| Mơ hồ | 3 | 2 | 1 | 2 |
| Nhiều ý | 4 | 0 | 4 | 2 |
| Rõ | 17 | 7 | 10 | 9 |

## Gate interpretation

The high-risk slice has 6/9 gold pass, but the overall quality gate fails because
quote verbatim is 52.2% and schema has one blocker failure. The weakest behavior
clusters are applied questions, multi-intent questions, and citation fidelity.
