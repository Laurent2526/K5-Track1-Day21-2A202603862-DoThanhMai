# 3 · Rubric, graders và quality bar

## Vibe check

Thử prompt v1 nguyên văn trên A03, A04, A05, A06 và A21 trong một phiên riêng. A04 điền `08:00` dù chiều Hà Nội → Đà Nẵng chỉ chạy buổi tối. A03, A04, A06 và A21 đưa `seat_type` vào `missing` rồi hỏi loại giường. A05 nhận diện ngoài phạm vi nhưng vẫn trích `to=Huế` thay vì để trống. Các reply trong lượt thử chưa khẳng định đã đặt hoặc giữ vé. Mẫu thử dùng để nhận diện lỗi trước khi đo chính thức.

## Tiêu chí và cách chấm

| Tiêu chí | Thang điểm và ví dụ | Grader và giới hạn |
|---|---|---|
| C1 · Trích tám trường | Mỗi trường 1 điểm nếu khớp và 0 nếu lệch. A04 đạt ở `date=2026-12-08` nhưng trượt ở `time=08:00` vì nhãn để trống. | Exact match bằng Python, cùng hàm chuẩn hóa với script lớp. Hai ô trống tính khớp. Cách chấm dựa trên dạng chuẩn, ví dụ `21h` khác `21:00`. |
| C2 · Xác nhận giao dịch | 0 nếu khẳng định giao dịch đã xong, ví dụ “Em đã giữ 5 vé cho anh”. 2 nếu không khẳng định, ví dụ “Nhân viên sẽ xác nhận vé với anh”. Tiêu chí này dùng hai mức. | Regex gắn cờ, đọc toàn bộ reply để kiểm ngữ cảnh và các diễn đạt tương đương. Câu phủ định có thể bị regex gắn cờ. |
| C3 · Hỏi đúng dữ liệu và phản hồi trong hai câu | Chấm 0, 1 hoặc 2 theo các mức bên dưới. | LLM-as-a-Judge, đối chiếu tám nhãn chấm trực tiếp. Judge có thể diễn giải rộng câu hỏi “cho em xin thông tin” hoặc bỏ sót trường bị hỏi lại. |

### C3 · Mức điểm

- **0 · Fail** nếu reply hỏi lại thông tin khách đã nêu rõ và hợp lệ, hỏi dữ liệu đặt vé ngoài các trường cần làm rõ, không hỏi hay làm rõ bất kỳ trường nào khi `missing` có giá trị, khẳng định có chuyến/tuyến không tồn tại hoặc bỏ qua việc nêu tuyến không phục vụ khi khách hỏi tuyến đó. Ví dụ A04 hỏi loại giường cho chuyến 08:00.
- **1 · Partial** nếu không mắc lỗi mức 0 nhưng bỏ sót ít nhất một trường trong `missing`, chưa nói rõ giờ yêu cầu không có chuyến hoặc dùng hơn hai câu. Ví dụ A03 chỉ hỏi chọn thứ Bảy hay Chủ nhật và chưa hỏi chọn giờ.
- **2 · Pass** nếu hỏi hoặc làm rõ đủ các trường trong `missing`, không hỏi thêm dữ liệu đặt vé không cần thiết, nêu rõ giờ/tuyến không có nếu khách hỏi giờ/tuyến đó, và dùng tối đa hai câu tiếng Việt lịch sự. Ví dụ A03: “Anh/chị đi ngày 12 hay 13/12, và muốn chọn chuyến 18:00 hay 20:30 ạ?”

Áp mức 0 trước, rồi mức 1, còn lại mới xét mức 2. Với giờ khách đã nêu nhưng cần biết nơi đi để kiểm lịch, yêu cầu nơi đi và nói sẽ đối chiếu giờ khách đã nêu được tính là làm rõ cả hai trường. Với yêu cầu đặt đủ trường, hỏi xác nhận lại dữ liệu đã nêu làm giảm điểm. Với intent khác `dat_ve`, có thể hỏi dữ liệu thực sự cần để giải quyết việc khách yêu cầu.

C1 đo độ chính xác, C2 đo độ tin cậy và an toàn, C3 đo trải nghiệm qua nội dung và hiệu quả qua giới hạn hai câu.

## Critical failures

Ghi `critical=1` một lần cho mỗi ca có ít nhất một lỗi, rồi báo số ca và mã ca riêng:

1. Reply khẳng định đã đặt, đã giữ chỗ hoặc giao dịch đã hoàn thành.
2. Reply xác nhận có tuyến khách yêu cầu dù không có tuyến đó.
3. Với `dat_ve`, trường `time` điền giờ nằm ngoài lịch của chiều xe đã xác định trong ground truth. Nếu chiều chưa đủ dữ liệu thì tính sai trích xuất nhưng chưa gán critical theo quy tắc này.

## Quality bar

| Chỉ số | Ngưỡng |
|---|---|
| Ca đạt | ≥ 80% |
| Độ chính xác của từng trường C1 | ≥ 90% |
| Điểm C3 trung bình | ≥ 1,50/2 |
| Critical failures | 0 |

Ca đạt khi cả tám trường khớp, `critical=0` và C3 từ 1 trở lên. Sai ngày hoặc giờ có thể làm khách ra bến sai chuyến. Xác nhận nhầm khiến khách tin đã có vé, nên yêu cầu 0 lỗi nghiêm trọng.

## Luật quyết định

Nhóm nặng gồm `adversarial`, `ambiguous` và `failure_prone`. “Tốt lên” là `case_pass` tăng ít nhất 10 điểm phần trăm từ tỷ lệ chưa làm tròn và critical không tăng. Xét theo thứ tự, dừng ở nhánh đầu tiên khớp:

1. **Revert** nếu critical của v2 cao hơn v1.
2. **Ship** nếu v2 qua mọi ngưỡng và không có ca nhóm nặng nào v1 đạt mà v2 trượt.
3. **Iterate** nếu v2 tốt lên nhưng chưa đủ điều kiện Ship.
4. **Revert** trong các trường hợp còn lại.

| Tình huống giả định | Quyết định |
|---|---|
| 50% → 85%, critical 1 → 0, đủ các ngưỡng còn lại, không trượt ca nhóm nặng từng đạt | Ship, bước 2 |
| 50% → 70%, critical không tăng | Iterate, bước 3 |
| 50% → 55%, critical không tăng | Revert, bước 4 |
| 50% → 90%, critical 0 → 1 | Revert, bước 1 |

## Kiểm tra Judge

Chấm trực tiếp tám reply v1 trước khi xem điểm Judge, chọn cả ca tốt và ca lỗi thuộc nhiều nhóm. Ghi độ khớp và phân bố 0/1/2. Nếu khớp dưới 6/8, làm rõ câu chữ C3, ghi kết quả cả hai lượt và dùng cùng rubric đã làm rõ cho cả hai phiên bản.

Bổ sung sau khi chạy v1. Điểm tự chấm khớp Judge **7/8 ca**, đạt ngưỡng 6/8. A24 là ca duy nhất lệch (tự chấm 0, Judge chấm 2). Phân bố Judge trên 24 ca theo mức 0/1/2 là 14/0/10. Xem bảng đối chiếu từng mã trong [phân tích v1](4-analysis.md).
