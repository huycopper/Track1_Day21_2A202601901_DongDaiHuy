# Evidence — Eval Pack v1

Thư mục này chứa input, output và quyết định cần đối chiếu với
`deliverables/REPORT.md`. Đây là bản evidence sạch để nộp; các scratch files và
batch judge trung gian được giữ ở clone làm việc gốc, không đưa vào repository này.

## Evidence bắt buộc theo hướng dẫn

| File | Vai trò |
|---|---|
| `dataset-v1.jsonl` | Dataset nhóm chốt, đầu vào của tutor |
| `results-v1.jsonl` | Output tutor thật, gồm output JSON, retrieval, tokens và cost |
| `labels.csv` | Canonical synthetic human baseline được phép mô phỏng |
| `judge-prompt-v1.md` | Prompt judge vòng 1 |
| `judge-prompt-v2.md` | Prompt judge vòng 2 sau calibration |
| `verdicts-v1.jsonl` | Output judge vòng 1 |
| `verdicts-v2.jsonl` | Output judge vòng 2 |
| `braintrust-link.md` | Backend/project dùng để log trace |

## Evidence bổ sung được REPORT tham chiếu

- `input-grid-v1.md` — dimensions và combinations Phase 1.
- `disagreement-v1.md` — các case bất đồng trước khi chốt synthetic gold.
- `gold-labels-v1.csv` — bản synthetic gold có rationale.
- `human-labels-dong-dai-huy-v1.csv`, `human-labels-yen-v1.csv` — raw labels ban đầu.
- `scorecard-v1.md` — pass/fail theo slice.
- `threshold-v1.md` — threshold đã khóa trước final gate.

Không chứa API key, `.env`, tutor source hoặc scratch output; các file đó nằm trong
clone làm việc gốc và không thuộc cấu trúc repository nộp.
