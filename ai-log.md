# Nhật ký giao việc (S07 Bài 07)

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đọc `ex07/docs/request.md`, hỏi từng câu một để làm rõ nghiệp vụ hạn mức giờ đặt phòng theo tuần (tuần tính từ thứ mấy, lịch đã hủy, đổi giờ làm dài thêm, người đã vượt hạn mức từ trước). Chưa viết code. | Agent đặt lần lượt 6 câu hỏi kèm lời khuyên cho từng câu. | Kiểm tra đủ 4 tình huống bắt buộc và có 6 câu hỏi rõ ràng. |
| 2 | Viết `ex07/docs/specs/weekly-quota.md` đủ 5 phần dựa trên các câu đã chốt, không viết code. | Tạo file `weekly-quota.md` đủ 5 phần: Vấn đề, Phạm vi, Hành vi, Trường hợp biên, Tiêu chí nghiệm thu. | Đối chiếu từng câu đã chốt trong bảng hỏi đáp với nội dung spec, kiểm tra không có file code nào bị sửa. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Hạn mức giờ/tuần | 10 giờ/tuần (khác lời khuyên 8 giờ) | Phù hợp hơn với nhu cầu họp dài của nhóm. |
| Có làm màn hình quản trị đổi hạn mức không | Chưa biết, cần hỏi chị Linh | Chưa có yêu cầu từ chị Linh, tạm khóa phạm vi ở 10 giờ/tuần. |
| Tuần tính từ thứ mấy / Lịch đã hủy / Đổi giờ dài thêm / Vượt từ trước | Thứ Hai–Chủ Nhật / Không tính lịch đã hủy / Kiểm tra lại tổng giờ / Giữ lịch cũ, chặn đặt thêm | Đảm bảo công bằng, không lách luật và không làm mất lịch đã đặt trước. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Không có chỗ lệch sau khi đối chiếu spec với 6 câu đã chốt.
- Phát hiện bằng cách nào: Đối chiếu từng dòng bảng hỏi đáp và tính tay 2 tiêu chí với dữ liệu mẫu của Nam trong tuần 14/12.
- Đã xử lý và kiểm lại ra sao: Cả 2 tiêu chí tính tay đều khớp với logic trong `weekly-quota.md`.
