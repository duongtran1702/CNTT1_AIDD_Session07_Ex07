# Spec: Hạn mức giờ đặt phòng theo tuần

## Vấn đề
Trên `starter-booking-app`, một số người đặt và giữ phòng quá nhiều giờ trong tuần, khiến người khác không còn phòng để sử dụng. Chị Linh yêu cầu: mỗi người một tuần chỉ được đặt một số giờ nhất định.

## Phạm vi
- **Làm:**
  - Giới hạn tổng số giờ đặt phòng hợp lệ của mỗi người trong một tuần là **10 giờ/tuần** (chỉ tính các lịch có trạng thái đang hoạt động/chưa hủy).
  - Kiểm tra hạn mức ở **máy chủ** khi tạo mới hoặc chỉnh sửa lịch đặt phòng; trả về thông báo lỗi nêu rõ số giờ còn lại trong tuần nếu vượt hạn mức.
- **Không làm:**
  - Không làm màn hình quản trị để đổi con số hạn mức (chưa biết, cần hỏi chị Linh nếu sau này cần cấu hình động).
  - Không tự động hủy các lịch đã đặt từ trước khi áp dụng quy tắc này.

## Hành vi
- Một tuần được tính từ **Thứ Hai (00:00)** đến hết **Chủ Nhật (23:59)**.
- Khi người dùng tạo lịch mới hoặc đổi giờ lịch cũ, máy chủ tính tổng số giờ các lịch **chưa hủy** của người đó trong tuần chứa ngày đặt (không tính lịch đang sửa nếu là thao tác cập nhật, rồi cộng thời lượng mới).
- Nếu tổng số giờ sau khi thêm/sửa **≤ 10 giờ**: cho phép lưu.
- Nếu tổng số giờ **> 10 giờ**: máy chủ từ chối, không lưu, và báo rõ người dùng chỉ còn `X` giờ trong tuần đó.

## Trường hợp biên
- **Tuần tính từ thứ mấy:** Tính từ **Thứ Hai đến Chủ Nhật** theo lịch chuẩn (ví dụ: tuần 14/12 là từ Thứ Hai 14/12 đến Chủ Nhật 20/12).
- **Lịch đã hủy:** **Không tính** vào tổng giờ đã dùng trong tuần; hủy lịch sẽ trả lại số giờ đó vào hạn mức tuần.
- **Đổi giờ làm dài thêm:** Máy chủ phải kiểm tra lại tổng giờ của tuần đó (`tổng giờ các lịch khác + thời lượng mới`). Nếu vượt 10 giờ thì từ chối; nếu rút ngắn giờ thì luôn cho phép.
- **Người đã vượt hạn mức từ trước:** Giữ nguyên các lịch đã đặt từ trước (không tự hủy), nhưng **chặn không cho đặt thêm** hoặc **đổi giờ làm dài thêm** trong tuần đã vượt cho đến khi tổng giờ giảm xuống dưới hạn mức (ví dụ do hủy bớt).
- **Đạt đúng 10 giờ (biên trên):** Tổng giờ bằng đúng `10.0` giờ vẫn **được phép** đặt.

## Tiêu chí nghiệm thu
1. **Đặt mới trong hạn mức:** Trong tuần 14/12 (14/12–20/12), Nam đang có **7 giờ** lịch chưa hủy. Nam đặt thêm lịch **3 giờ** (tổng = 10 giờ) → máy chủ chấp nhận và lưu thành công.
2. **Đặt mới vượt hạn mức:** Trong tuần 14/12, Nam đang có **7 giờ** lịch chưa hủy. Nam đặt thêm lịch **4 giờ** (tổng = 11 giờ > 10 giờ) → máy chủ từ chối, không lưu, và báo lỗi còn **3 giờ** trong tuần.
3. **Lịch đã hủy:** Nam có 7 giờ đang hoạt động và 4 giờ đã hủy trong tuần 14/12 → tổng giờ tính hạn mức vẫn là **7 giờ**, Nam vẫn đặt thêm được tối đa **3 giờ**.
4. **Đổi giờ làm dài thêm:** Nam có 7 giờ đang hoạt động (gồm 1 lịch 2 giờ). Nam sửa lịch 2 giờ đó thành 6 giờ (tổng mới = 7 - 2 + 6 = 11 giờ > 10 giờ) → máy chủ từ chối.
5. **Người đã vượt hạn mức từ trước:** Nam đang có sẵn 12 giờ từ trước trong tuần → các lịch cũ vẫn giữ nguyên, nhưng đặt thêm 1 giờ mới bị từ chối.
