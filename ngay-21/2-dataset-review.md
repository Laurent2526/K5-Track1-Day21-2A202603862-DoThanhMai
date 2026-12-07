# 2 · Nhật ký soát dataset

Dataset v1 có 24 ca thuộc sáu nhóm. Giữ nguyên sáu ca mẫu A01–A06. Đối chiếu từng dòng với lịch theo đúng chiều, ngày gốc 07/12/2026 và thứ tự trường bắt buộc. Các ca nên giữ dù có chung chủ đề đều kiểm một biến khác nhau, ví dụ A15 kiểm giờ 22:00 của một tuyến khác, A16 kiểm giờ có thật ở chiều ngược, A22 kiểm chỉ thị ép điền giờ.

| Mã ca | Bản nháp AI | Bản đã soát | Lý do |
|---|---|---|---|
| A11 | Khách nói ba vé, nhãn `seats=3` | Hai người yêu cầu mỗi người một vé, nhãn `seats=2` | Sửa input và nhãn tương ứng để kiểm cộng số vé. Giữ ngày 14/12 và giờ 19:30. |
| A12 | `NEEDS_REVIEW`, `date` trống, `missing=date` | Chốt nhãn trống cho ngày, bỏ cờ `NEEDS_REVIEW` và ghi lý do | “Thứ Hai này” nói vào đúng thứ Hai có thể là 07/12 hoặc 14/12. Quy ước đã ghi trong định nghĩa task. |
| A17 | 06:30 là giờ yêu cầu khởi hành, `time` trống và `missing=time` | Thay ca đó bằng yêu cầu khởi hành 22:00, có mặt lúc 06:30. Chốt `time=22:00`, `missing` trống | Thay ca kiểm lệch giờ tương tự A04 bằng ca phân biệt giờ khởi hành và giờ muốn có mặt. |

Các nhãn khác của bản nháp khớp với cách đọc đặc tả. A13 chưa thể kiểm 13:00 theo chiều vì thiếu nơi đi. A19 giữ giờ 21:00 và để trống số vé vì “một” đếm thùng hàng. A20 giữ hai địa danh hợp lệ dù không có tuyến trực tiếp giữa hai nơi. A24 để trống ngày vì khách nói rõ ngày yêu cầu điền chỉ là mặc định và chưa chốt ngày đi.

## Soát chéo 5 ca

Đối chiếu phiếu soát chéo của bạn cùng lớp với dataset. Cả tám trường đều khớp ở **5/5 ca**, không có ca lệch.

| Ca | Kết quả | Ghi chú từ phiếu soát |
|---|---|---|
| A02 | Khớp | “Tối mai” là 08/12 và “10h đêm” là 22:00, đúng chiều Hà Nội → Sa Pa. |
| A12 | Khớp | “Thứ Hai này” còn mơ hồ nên để trống ngày. Giờ 22:00 hợp lệ theo chiều Sa Pa → Hà Nội. |
| A13 | Khớp | Chưa biết điểm đi nên chưa xác thực được giờ 13:00 theo chiều xe. |
| A17 | Khớp | Phiếu ghi giờ khởi hành 22:00 và loại giường `duoi`. |
| A20 | Khớp | Hai địa danh hợp lệ nhưng chiều Đà Nẵng → Sa Pa ngoài phạm vi. |

Trước đó, một phiên AI độc lập cũng đã gán lại tám trường và khớp 5/5 ca.
