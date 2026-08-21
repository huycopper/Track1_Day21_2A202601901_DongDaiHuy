# AI Support Log — Đồng Đại Huy

AI được sử dụng trong các phạm vi giáo viên cho phép và mọi quyết định quan trọng
được ghi lại trong `deliverables/REPORT.md`.

| Phase | AI hỗ trợ | Cách kiểm chứng/quyết định của tôi |
|---|---|---|
| Phase 1 — Input Grid | Brainstorm intent, risk, context quality; paraphrase combinations đã khóa | Đối chiếu từng dimension với expected behavior và review dataset 24 rows |
| Phase 1 — Review | Kiểm tra JSONL, duplicate scenario và slice coverage | Xác nhận 24/24 rows parse được, scenario id duy nhất và giữ archive bản cũ |
| Phase 2 — Baseline | Mô phỏng evaluator theo quyền giáo viên cho phép | Đọc lại toàn bộ output, áp dụng rubric blocker và lưu `gold-labels-v1.csv` |
| Phase 3 — Rubric & routing | Soạn nháp tiêu chí và routing map | Giữ code cho schema/citation/quote; giữ human review cho scope/high-risk |
| Phase 4 — Calibration | Soạn judge prompt, chạy hai vòng và phân tích confusion matrix | Lưu prompt/verdict từng vòng; chuyển judge sang LLM assist vì fail recall thấp |
| Phase 5–6 | Tổng hợp scorecard, threshold và report | Khóa threshold trước final gate và quyết định HOLD dựa trên slice breakdown |

## AI bị bác bỏ hoặc cần sửa

- Loại các câu paraphrase trùng ý hoặc không tạo failure mode mới.
- Không dùng judge chưa calibrate làm nhãn vàng.
- Không dùng overall pass rate để che lỗi quote/citation và các critical slice.
- Không coi synthetic labels là human agreement thật; điều này được ghi rõ trong report.

## Artifact liên quan

- Báo cáo: `deliverables/REPORT.md`
- Gold labels: `deliverables/evidence/gold-labels-v1.csv`
- Judge prompts/verdicts: `deliverables/evidence/judge-prompt-v*.md`, `verdicts-v*.jsonl`
