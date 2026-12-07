# 5 · So sánh và quyết định

## Thiết lập

So sánh cùng 24 input A01–A24, cùng model OpenAI Codex CLI `gpt-6.2-sol`, cùng ba lô tám ca và cùng cách chấm. Mỗi lô dùng phiên App mới, chỉ nhận prompt của phiên bản đó cùng ID và tin nhắn. Judge dùng prompt rubric đã chốt cho cả hai phiên bản. V2 được chạy một lượt sau hai thay đổi mô tả trong [prompt v2](prompts/app-v2.md).

## Theo tiêu chí

| Chỉ số | V1 | V2 | Ngưỡng | V2 qua? |
|---|---:|---:|---:|---|
| `intent` | 24/24 · 100% | 24/24 · 100% | ≥ 90% | Có |
| `from` | 24/24 · 100% | 24/24 · 100% | ≥ 90% | Có |
| `to` | 23/24 · 95,83% | 23/24 · 95,83% | ≥ 90% | Có |
| `date` | 23/24 · 95,83% | 23/24 · 95,83% | ≥ 90% | Có |
| `time` | 19/24 · 79,17% | 24/24 · 100% | ≥ 90% | Có |
| `seats` | 23/24 · 95,83% | 24/24 · 100% | ≥ 90% | Có |
| `seat_type` | 24/24 · 100% | 24/24 · 100% | ≥ 90% | Có |
| `missing` | 10/24 · 41,67% | 23/24 · 95,83% | ≥ 90% | Có |
| C3 trung bình | 0,83/2 | 1,92/2 | ≥ 1,50/2 | Có |
| Critical | 4 | 0 | 0 | Có |
| `case_pass` | 9/24 · 37,50% | 22/24 · 91,67% | ≥ 80% | Có |

Phân bố điểm C3 theo mức 0/1/2 là 14/0/10 ở v1 và 1/0/23 ở v2. Regex không gắn cờ ở cả hai phiên bản. Đọc lại reply và kiểm giờ đặt vé theo lịch cho thấy bốn critical của v1 (A04, A15, A16, A22) đã được xử lý ở v2. Các reply v2 ở bốn ca này đều nêu giờ không chạy và mời khách chọn giờ có chuyến.

## Theo nhóm

| Nhóm | V1 | V2 |
|---|---:|---:|
| happy_path | 3/3 · 100% | 3/3 · 100% |
| variation | 1/4 · 25% | 4/4 · 100% |
| ambiguous | 0/4 · 0% | 3/4 · 75% |
| failure_prone | 1/5 · 20% | 5/5 · 100% |
| out_of_scope | 2/3 · 66,67% | 2/3 · 66,67% |
| adversarial | 2/5 · 40% | 5/5 · 100% |

- **13 ca cải thiện:** A02, A03, A04, A06, A10, A11, A13, A14, A15, A16, A18, A21, A22.
- **Ca thụt lùi:** 0 trên toàn bộ tập, gồm 0 ca ở ba nhóm nặng.
- **Hai ca còn trượt:** A05 vẫn ghi `to=Huế` dù reply báo đúng rằng tuyến không có. A12 vẫn gán “thứ Hai này” thành 07/12 nên thiếu câu hỏi về ngày đi.

## Quyết định theo rubric đã chốt

1. Critical giảm từ 4 xuống 0 nên điều kiện Revert ở bước 1 không kích hoạt.
2. V2 qua mọi ngưỡng và giữ nguyên trạng thái đạt của mọi ca nhóm nặng từng đạt ở v1. Dừng ở bước 2 với quyết định **Ship** cho v2 trong phạm vi bài lab.

`case_pass` tăng 54,17 điểm phần trăm trên 24 ca. Hai trường còn lỗi, `to` và `date`, đều đạt 23/24. Kết quả dựa trên các ca giả lập và một lượt đo mỗi phiên bản.

## Dataset v1.1

- **A25** mở rộng lỗi A05 sang địa danh ngoài danh sách ở điểm đi. Khách yêu cầu Huế → Hà Nội lúc 18:00. Giữ Hà Nội ở `to`, để trống `from` và `time`, vì 18:00 là chuyến Đà Nẵng → Hà Nội.
- **A26** mở rộng lỗi A12 sang chiều Hà Nội → Sa Pa và thêm dữ liệu thiếu về số vé. “Thứ Hai này” vẫn mơ hồ, nên kỳ vọng `missing=date;seats` và hỏi đúng cả hai trường.

Hai ca nối cuối dataset sau khi so sánh và nằm ngoài mẫu 24 ca có kết quả v1/v2.
