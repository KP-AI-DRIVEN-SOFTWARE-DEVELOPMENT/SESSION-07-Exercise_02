# Nhật ký giao việc (Bài 10)

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (Một câu) | "Thêm nút Đặt lại lịch cũ cho ngày khác." | Chỉ dựng luồng cơ bản, thiếu kiểm tra trùng giờ, ngày quá khứ và lịch đã hủy. | Chấm theo 6 tình huống cố định trong `answers.md`. |
| 2 (Lời giao dài) | "Thêm nút Đặt lại cho phép chọn ngày mới YYYY-MM-DD, kiểm tra trùng giờ trả 409, không cho chọn ngày đã qua, giữ nguyên lịch cũ, thiếu lịch trả 404." | Đạt 5/6 tình huống nhưng vẫn sót ca biên lịch gốc đã hủy. | Chấm theo 6 tình huống cố định trong `answers.md`. |
| 3 (Theo spec) | "Hỏi đáp làm rõ các ca biên, viết `docs/specs/rebook.md` rồi thực hiện đúng spec." | Đạt đủ 6/6 tình huống, có tài liệu `docs/specs/rebook.md` lưu trong repo. | Chấm theo 6 tình huống cố định trong `answers.md`. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Đặt lại lịch đã hủy | Từ chối (`400`) | Tránh khôi phục nhầm lịch đã bị hủy |
| Ngày mới trùng giờ | Trả `409`, giữ nguyên lịch cũ | Đúng quy tắc không chồng lịch của phòng họp |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Ở cách 1 (một câu), agent tự đoán cách kiểm tra và bỏ sót 4/6 tình huống biên.
- Phát hiện bằng cách nào: So sánh kết quả với danh sách 6 tình huống cố định đã chốt trước khi giao.
- Đã xử lý và kiểm lại ra sao: Ghi rõ vào `docs/specs/rebook.md` để cả nhóm và các hội thoại sau dùng chung.
