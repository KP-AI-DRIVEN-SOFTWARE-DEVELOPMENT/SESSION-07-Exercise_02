# Spec: Đặt lại lịch cũ cho ngày khác (`rebook`)

## Vấn đề
Khách quen hay họp lại y như lần trước, chỉ khác ngày. Lễ tân muốn bấm một nút để đặt lại nhanh.

## Phạm vi
- **Làm:** thêm nút `Đặt lại` trên mỗi lịch (kể cả lịch cũ còn hiệu lực), chọn ngày mới rồi tạo **một bản ghi lịch mới** giữ nguyên `room_id`, `owner`, `title`, `start_time`, `end_time`.
- **Không làm:** không sửa lịch gốc; không tự động lặp định kỳ nhiều tuần.

## Quy tắc nghiệp vụ
1. Lịch gốc **không bị sửa** hay đánh dấu hủy.
2. Không cho đặt vào **ngày đã qua** (trước ngày hôm nay theo giờ máy) → HTTP `400`.
3. Phòng đó ở **ngày mới** đã có người đặt trùng khung giờ → HTTP `409`, không tạo lịch mới.
4. Cho phép đặt lại từ lịch **đã hủy**? Không — từ chối HTTP `400` (`Không thể đặt lại lịch đã hủy`).
5. Ngày mới để trống hoặc sai dạng `YYYY-MM-DD` → HTTP `400`.

## Tiêu chí nghiệm thu (6 tình huống cố định)
1. **Đặt lại ngày hợp lệ, phòng trống:** tạo lịch mới `201`, lịch cũ giữ nguyên.
2. **Trùng giờ ở ngày mới:** trả `409`, không tạo lịch mới.
3. **Lịch gốc đã hủy:** trả `400`, không tạo lịch mới.
4. **Ngày đã qua:** trả `400`, không tạo lịch mới.
5. **Thiếu hoặc sai định dạng ngày:** trả `400`, không tạo lịch mới.
6. **Không tìm thấy lịch gốc:** trả `404`, không tạo lịch mới.
