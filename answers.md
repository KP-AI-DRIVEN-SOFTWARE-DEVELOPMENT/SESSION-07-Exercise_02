# So sánh ba cách giao cùng một tính năng — Bài 10 (`rebook`)

## 1. Bảng chấm 6 tình huống cố định trên cả 3 cách

| Tình huống | Kết quả mong muốn | Cách 1: Một câu | Cách 2: Lời giao dài | Cách 3: Theo spec (`docs/specs/rebook.md`) |
| :--- | :--- | :---: | :---: | :---: |
| **1. Ngày hợp lệ, phòng trống** | `201`, tạo bản ghi mới, giữ nguyên lịch cũ | Đạt (nhưng dễ sửa nhầm lịch cũ) | Đạt | **Đạt** |
| **2. Trùng giờ ở ngày mới** | `409`, không tạo lịch mới | Chưa đạt (thiếu kiểm trùng ngày mới) | Đạt | **Đạt** |
| **3. Lịch gốc đã hủy** | `400`, từ chối đặt lại | Chưa đạt (vẫn cho đặt lại lịch đã hủy) | Chưa đạt (quên ghi điều kiện này) | **Đạt** |
| **4. Ngày đã qua** | `400`, không cho đặt về quá khứ | Chưa đạt | Đạt | **Đạt** |
| **5. Thiếu / sai dạng ngày** | `400`, không tạo lịch mới | Chưa đạt | Đạt | **Đạt** |
| **6. Không tìm thấy lịch gốc** | `404`, không tạo lịch mới | Đạt | Đạt | **Đạt** |

## 2. So sánh thêm

| Tiêu chí | Một câu | Lời giao dài | Theo spec |
| :--- | :--- | :--- | :--- |
| **Thời gian bỏ ra** | Ngắn nhất lúc giao (~1 phút), nhưng tốn nhiều lượt sửa lại (~20 phút) | Trung bình (~10 phút viết prompt) | Nhanh tổng thể (~12 phút gồm hỏi đáp + viết spec + làm) |
| **Thứ agent tự thêm** | Tự sửa `cancelled_at` hoặc tự thêm lặp hàng tuần | Ít tự thêm hơn, nhưng vẫn sót ca biên lịch đã hủy | **Không tự thêm**, bám đúng phạm vi mục "Không làm" |
| **Người khác đọc lại được gì** | Không có tài liệu, phải đọc lịch sử chat cá nhân | Chỉ nằm trong 1 prompt dài khó tra cứu | Có tệp `docs/specs/rebook.md` chuẩn trong Git, cả nhóm dùng lại được |

## 3. Kết luận
- **Chọn Cách 3 (Hỏi đáp → viết spec → làm)** cho mọi tính năng có nhiều quy tắc nghiệp vụ hoặc dễ gây sai dữ liệu (trùng giờ, lịch đã hủy, ngày quá khứ).
- **Chỉ chọn Cách 1 (Một câu)** cho các chỉnh sửa rất nhỏ, dễ nhìn bằng mắt (đổi chữ nhãn, chỉnh khoảng cách CSS).
- **Chọn Cách 2 (Lời giao dài)** khi cần làm thử nhanh (prototype) một lần duy nhất và không cần lưu tài liệu cho đồng đội.
