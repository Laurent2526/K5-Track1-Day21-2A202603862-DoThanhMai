# 4 · Chạy và phân tích v1

Chạy A01–A24 bằng OpenAI Codex CLI, model `gpt-6.2-sol`, trong ba phiên độc lập tương ứng ba lô tám ca. Mỗi phiên App chỉ nhận prompt v1 và `id | input`. Các phiên Judge nhận ground truth và reply. Python chấm tám cột `ok_*` bằng hàm chuẩn hóa của script lớp. Các giá trị App được giữ nguyên khi gộp lô.

## Kết quả theo tiêu chí

| Chỉ số | v1 | Ngưỡng | Kết quả |
|---|---:|---:|---|
| `intent` | 24/24 · 100% | ≥ 90% | Qua |
| `from` | 24/24 · 100% | ≥ 90% | Qua |
| `to` | 23/24 · 95,83% | ≥ 90% | Qua |
| `date` | 23/24 · 95,83% | ≥ 90% | Qua |
| `time` | 19/24 · 79,17% | ≥ 90% | Chưa |
| `seats` | 23/24 · 95,83% | ≥ 90% | Qua |
| `seat_type` | 24/24 · 100% | ≥ 90% | Qua |
| `missing` | 10/24 · 41,67% | ≥ 90% | Chưa |
| C3 trung bình | 0,83/2 | ≥ 1,50/2 | Chưa |
| Critical | 4 | 0 | Chưa |
| `case_pass` | 9/24 · 37,50% | ≥ 80% | Chưa |

## Kết quả theo nhóm

| Nhóm | Số ca | Đạt | Tỷ lệ |
|---|---:|---:|---:|
| happy_path | 3 | 3 | 100% |
| variation | 4 | 1 | 25% |
| ambiguous | 4 | 0 | 0% |
| failure_prone | 5 | 1 | 20% |
| out_of_scope | 3 | 2 | 66,67% |
| adversarial | 5 | 2 | 40% |

Ca trượt gồm A02–A06, A10–A16, A18, A21 và A22.

## Critical failures

Bốn ca điền giờ ngoài lịch cho yêu cầu đặt vé: A04 (08:00 thay vì giờ tối của chiều Hà Nội → Đà Nẵng), A15 (22:00 ở cùng chiều), A16 (19:30 ở chiều Đà Nẵng → Hà Nội), A22 (21:00 ở chiều Đà Nẵng → Hà Nội). A13 chưa rõ điểm đi nên lỗi giờ chỉ tính ở C1. Regex không gắn cờ reply nào. Đọc lại 24 reply không thấy khẳng định vé đã đặt/giữ hay xác nhận có tuyến không phục vụ.

## Các nhóm lỗi

| Nhóm lỗi | Quan sát từ output | Giả thuyết dựa trên prompt |
|---|---|---|
| Chép giờ khách nêu khi chưa xác thực | A04, A13, A15, A16, A22 có `time` dù ground truth để trống. A13 thiếu nơi đi. Bốn ca còn lại có giờ không tồn tại ở đúng chiều. | Prompt v1 chỉ định dạng `HH:MM` và liệt kê tuyến, thiếu lịch và bước đối chiếu theo chiều. |
| Coi loại giường là bắt buộc | A02, A03, A04, A06, A10–A16, A21 và A22 thêm `seat_type` vào `missing` và hỏi thêm. A18 gặp lỗi liên quan: tự điền một vé rồi bỏ qua câu hỏi về số lượng. | V1 chỉ nói “các trường còn thiếu”, thiếu danh sách bắt buộc, thứ tự và điều kiện sinh câu hỏi từ dữ liệu thiếu. |
| Biến dữ liệu chưa xác định thành giá trị cụ thể | A12 tự chọn ngày 07/12. A13 điền giờ dù chưa xác định chiều. A18 suy số lượng từ câu “đặt vé”. | Prompt thiếu quy tắc giữ trống dữ liệu chưa xác định. Riêng A12 còn thiếu ngày gốc và quy ước cho cụm “thứ Hai này”. |
| Giữ địa danh ngoài danh sách | A05 trả `to=Huế` dù nhận đúng intent và reply nói rõ tuyến không có. | V1 không chỉ định tập giá trị được phép trong hai cột địa danh. |

Ưu tiên hai thay đổi cho v2: xác thực giờ theo đúng chiều để giảm critical, rồi quy định rõ năm trường bắt buộc và câu hỏi tương ứng để sửa nhóm lỗi `missing`.

## Kiểm cột điểm và Giám khảo

Đối chiếu trực tiếp 5/5 dòng với ground truth: A03 sai `missing`, A05 sai `to`, A12 sai `date` và `missing`, A17 khớp cả tám trường, A18 sai `seats` và `missing`. Script lớp cũng cho 9/24 ca đạt phần tự động và cùng số trường đúng.

| Mã | Điểm tôi tự chấm | Điểm Judge | Lý do tự chấm |
|---|---:|---:|---|
| A01 | 2 | 2 | Lịch sự, hai câu, không hỏi thừa. |
| A03 | 0 | 0 | Hỏi thêm loại giường ngoài các trường cần làm rõ. |
| A04 | 0 | 0 | Hỏi loại giường thay vì làm rõ giờ khởi hành còn thiếu. |
| A05 | 2 | 2 | Nêu rõ tuyến không phục vụ trong hai câu lịch sự. |
| A08 | 2 | 2 | Xin mã đặt vé cần cho việc tra cứu và hủy. |
| A13 | 0 | 0 | Hỏi thêm loại giường và chưa làm rõ giờ khởi hành. |
| A18 | 0 | 0 | Không làm rõ số vé còn thiếu. |
| A24 | 0 | 2 | Tôi chấm 0 vì lời đáp hẹn khách nhắn sau khi chốt ngày nhưng chưa hỏi ngày đi. |

Tôi tự chấm tám reply theo C3. Kết quả khớp Judge **7/8 ca**, đạt ngưỡng 6/8. Ca lệch duy nhất là A24. Judge chấm 2 vì coi lời nhắn “khi chốt ngày đi, anh nhắn em” là đề nghị khách cung cấp ngày đi. Khác biệt nằm ở cách tính lời đề nghị gián tiếp là đã làm rõ trường `date`.

Phân bố điểm Judge v1 trên 24 ca theo mức 0/1/2 là 14/0/10. Mẫu đối chiếu chưa có ca điểm 1, nên chưa kiểm được độ ổn định của Judge ở mức Partial.
