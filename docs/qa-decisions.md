# Hỏi đáp chốt nghiệp vụ & Tính tay kiểm chứng (S07 Bài 07)

## 1. Bảng hỏi đáp (6 câu)

| STT | Câu hỏi của agent | Khuyên | Bạn chọn | Lý do |
|---|---|---|---|---|
| 1 | Hạn mức tối đa mỗi người một tuần là bao nhiêu giờ? | 8 giờ/tuần | **10 giờ/tuần** *(chọn khác lời khuyên)* | Nhóm cần dư dả hơn cho các buổi họp dài; chọn 10 giờ/tuần (nếu chị Linh muốn đổi sau có thể chỉnh hằng số). |
| 2 | Một tuần được tính từ thứ mấy đến thứ mấy? | Thứ Hai đến Chủ Nhật | **Thứ Hai đến Chủ Nhật** | Khớp với lịch làm việc chuẩn của công ty và dễ tính theo tuần 14/12. |
| 3 | Lịch đã hủy có bị tính vào tổng giờ trong tuần không? | Không tính lịch đã hủy | **Không tính lịch đã hủy** | Nếu vẫn tính thì người dùng hủy nhầm hoặc dời lịch sẽ bị kẹt oan. |
| 4 | Khi người dùng đổi giờ một lịch làm thời lượng dài thêm thì xử lý thế nào? | Tính lại tổng giờ tuần với thời lượng mới; vượt hạn mức thì từ chối | **Tính lại tổng giờ tuần với thời lượng mới; vượt hạn mức thì từ chối** | Tránh lỗ hổng đặt 1 giờ rồi sửa thành 8 giờ để lách hạn mức. |
| 5 | Người đã vượt hạn mức từ trước (trước khi có tính năng này) thì xử lý sao? | Giữ nguyên lịch cũ, nhưng chặn đặt thêm hoặc đổi dài thêm | **Giữ nguyên lịch cũ, nhưng chặn đặt thêm hoặc đổi dài thêm** | Không làm mất phòng của lịch đã chốt từ trước, nhưng vẫn khóa không cho phình thêm. |
| 6 | Có cần màn hình quản trị để đổi số giờ hạn mức không? | Chưa cần làm ở phiên bản đầu | **Chưa biết, cần hỏi chị Linh** | Hiện tại chỉ chốt cứng 10 giờ để làm nhanh, nếu chị Linh cần tự chỉnh mới bổ sung sau. |

## 2. Tính tay hai tiêu chí bằng dữ liệu mẫu (Tuần 14/12: 14/12 – 20/12)

Giả sử dữ liệu mẫu của **Nam** trong tuần 14/12:
- Lịch A (15/12, 09:00–12:00, trạng thái: đang hoạt động): **3 giờ**
- Lịch B (16/12, 14:00–18:00, trạng thái: đang hoạt động): **4 giờ**
- Lịch C (17/12, 09:00–11:00, trạng thái: **đã hủy**): **2 giờ** (không tính)
- **Tổng giờ Nam đang có trong tuần 14/12:** `3 + 4 = 7 giờ`.

### Tiêu chí 1: Đặt mới trong hạn mức (biên 10 giờ)
- Nam đặt thêm Lịch D (18/12, 09:00–12:00): **3 giờ**.
- Tính tổng: `7 + 3 = 10 giờ ≤ 10 giờ`.
- **Kết quả kỳ vọng:** Hợp lệ, máy chủ cho phép lưu.

### Tiêu chí 2: Đặt mới vượt hạn mức
- Nam đặt thêm Lịch E (18/12, 13:00–17:00): **4 giờ**.
- Tính tổng: `7 + 4 = 11 giờ > 10 giờ`.
- **Kết quả kỳ vọng:** Máy chủ từ chối, không lưu, báo Nam chỉ còn `10 - 7 = 3 giờ` trong tuần 14/12.
