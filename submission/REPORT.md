# Báo cáo công bố orders

Trả lời năm câu R7 bằng kết quả của chính lần chạy đã nộp. Mỗi câu 3–6 câu văn, toàn báo cáo tối đa 2 trang. Nêu số đo hoặc ID, đường dẫn và cơ chế tạo kết quả.

Giữ các tiêu đề và viết câu trả lời ngay dưới dòng nguồn số liệu.

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trong dữ liệu tích hợp, Q01 ghi 32 khóa `order_id/source_seq` sai và Q02 ghi 8 đơn lệch tại cutoff, cả hai đều `HOLD`. Q03 ghi 9 lần nhận thiếu mã khách hàng và Q04 ghi 27 lần nhận không hợp lệ, cả hai đều `QUARANTINE`. Q05 ghi 162 khóa trùng và phát `WARN`, còn Q06 có 60/4.252 lần nhận ngoài giới hạn nhưng đạt ngưỡng 95% nên action là `PASS` (`results/integration.json`, khóa `quality`). Đổi action khi Q05 thất bại thành `HOLD` sẽ chặn công bố cả lô, kể cả khi Silver có thể gộp các lần nhận lặp giống nhau. Gold so số dòng và tổng tiền theo cutoff, ngày UTC, vùng và tiền tệ vì các chênh lệch trái dấu có thể triệt tiêu trong tổng toàn bảng. Với O-1042, Silver có 240.000 VND và ứng viên Gold có 480.000 VND, chênh 240.000 VND (`results/gate.json`, `hold.order_diffs`).

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

`results/quarantine.jsonl` ghi lỗi Q01 `ACCURACY_MISMATCH` tại `order_events.jsonl#L817`, ứng với O-00141 và `source_seq=2`. Sự kiện có `status=paid` và số tiền nguyên không âm 261.500 VND nên qua Q04, nhưng ledger ghi 261.000 VND cho cùng khóa, lệch 500 VND. Q04 kiểm giá trị có hợp lệ trong miền cho phép, còn Q01 kiểm giá trị đó có khớp nguồn đối chứng. Trong hệ thật, cần sổ giao dịch thanh toán hoặc dữ liệu đối soát đã xác thực, nối theo khóa giao dịch tương ứng.

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

JUnit ghi `BREAKING_REQUIRES_MAJOR / SKIPPED` vì ca minor xóa cột `status` mà consumer đang đọc. Ca major chưa duyệt ghi `MISSING_CONSUMER_APPROVAL / SKIPPED`, còn ca đã duyệt ghi `MIGRATION_VERIFIED / PASS` sau khi chạy fixture. Với bản hiện tại `1.4.0`, việc bỏ `status` cần major `2.0.0`, còn hai cột được giữ song song đến hết đợt chuyển đổi đã thống nhất, khi cả ba consumer xác nhận đã dùng `order_status` và fixture migration chạy đạt. RACI theo `contracts/ownership.yaml` là `orders_owner` (A), `orders_steward` và `platform_custodian` (R), `privacy_officer` cùng ba consumer khai báo trong tệp (C). Ownership yêu cầu phê duyệt từ `revenue_dashboard`, `cancel_training_set` và `orders_agent`; bằng chứng CI nằm trong `results/ci/results.xml` và `results/ci/summary.json`.

## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Run `normalize_orders` có ID `7924f02e-8cad-5692-bb04-7b3993fccb16` ở cả `START` và `COMPLETE` trong `results/lineage/deck/events.jsonl`. Đường truy vết là `source.orders/status` → `bronze.order_events/after.status` → `silver.orders/status` → `serving.orders_agent/order_status`. Ở độ phủ 2/3, tác động từ Bronze đến view đã xác nhận, còn tác động từ nguồn chỉ là `POSSIBLE_IMPACT`. Cần sự kiện lineage có ánh xạ cột từ `source.orders/status` sang `bronze.order_events/after.status`; bản `full/impact.json` có đủ 3/3 và xác nhận tác động từ nguồn.

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

`req-01` được `ALLOW_REGION`, thực hiện một truy vấn và trả một dòng NORTH với email được che và điện thoại trong ghi chú được thay bằng `[PHONE]`; `req-03` bị `REGION_DENIED`, trả 0 dòng và chạy 0 truy vấn (`results/audit.jsonl`, `results/access.json`). `results/pii.json` ghi `errors: []` trên bộ mẫu đã kiểm, còn nhãn hợp đồng hỗ trợ hạn chế cột nhạy cảm ngay cả khi detector bỏ sót. Theo `docs/LEGAL_NOTES.md`, Luật 91 Điều 2 khoản 1 và 11, cùng Nghị định 356 Điều 3 khoản 1, 7 và 11, là căn cứ để xem xét họ tên, điện thoại, số định danh, email và khả năng liên kết `customer_id` với cá nhân. View giảm phạm vi theo vùng và che bớt giá trị, nhưng mã đơn và email đã che vẫn có thể hỗ trợ liên kết với nguồn khác. Luật 91 Điều 3 khoản 4 và Điều 14 khoản 1, 3 được ghi chú lab dùng để xem xét thời gian lưu phù hợp với mục đích và việc xóa an toàn. Theo mốc vận hành đề xuất trong tài liệu lab, giữ dữ liệu quarantine tối đa 30 ngày để đối soát và phát lại, xóa an toàn sớm hơn khi mục đích đã hoàn thành, và ghi lý do cùng người phê duyệt nếu phải giữ lâu hơn.
