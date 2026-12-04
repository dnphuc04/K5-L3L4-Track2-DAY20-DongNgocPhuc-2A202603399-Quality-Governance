# Phần tự kể thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Sau khi kiểm tra CP5, học sinh đã tự bổ sung nhãn phân loại còn thiếu trong hợp đồng `customers`. Chạy lại `run.py check CP5` cho kết quả 10/10 kiểm tra đạt. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Bộ nhận dạng PII dựa trên định dạng. Họ tên trong ghi chú tự do có thể lọt qua vì bộ nhận dạng chỉ tìm email, số di động và số định danh. |
| Mức dùng AI theo RULES, công cụ, phần đã dùng và cách tự kiểm. | Codex đọc đề và sinh mã CP1–CP5, workflow hợp đồng và bản nháp này. Học sinh đối chiếu mã với đặc tả, kiểm tra Git diff và đối chiếu mẫu regex chuyển sang JavaScript với fixture span PII công khai. Sau đó chạy các checkpoint Python và đối chiếu bằng chứng do lab sinh ra. |
