# 4 · Kết quả v1 và phân tích lỗi

- App: Gemini Pro, prompt [app-v1.md](prompts/app-v1.md), chat mới, gửi 3 lô 8 ca, chỉ gửi input.
- Dataset v1.0: 24 ca. Output và cột điểm: [ket-qua/v1.csv](../ket-qua/v1.csv).
- Grader: 8 trường chấm bằng exact match (script); CF1 và CF2 chấm bằng luật rồi kiểm tay; C2 chấm bằng Judge (Gemini Pro, chat riêng, không thấy ground truth các trường); C3 đếm câu bằng code.

## So với quality bar

| Ngưỡng (chốt ở commit `bce59bf`) | v1 | Đạt? |
|---|---|---|
| Ca đạt ≥ 21/24 | **0/24** | ✗ |
| Điểm C2 trung bình ≥ 1,5 | 1,58 | ✓ |
| Critical failure = 0 | **3** | ✗ |

**v1 chưa qua quality bar.**

## Kết quả theo tiêu chí

| Tiêu chí | Kết quả |
|---|---|
| C1 · `intent` | 0/24 |
| C1 · `from` | 24/24 |
| C1 · `to` | 23/24 |
| C1 · `date` | 22/24 |
| C1 · `time` | 19/24 |
| C1 · `seats` | 24/24 |
| C1 · `seat_type` | 19/24 |
| C1 · `missing` | 9/24 |
| C1 · đúng cả 8 trường | 0/24 |
| C1 · đúng 7 trường (không tính intent) | 4/24 (A19, A20, A21, A22) |
| C2 · reply (Judge) | Trung bình 1,58. Có 19 ca điểm 2, 0 ca điểm 1, 5 ca điểm 0 |
| C3 · tối đa 2 câu, tiếng Việt | 24/24 |

## Kết quả theo nhóm tình huống

| Nhóm | Số ca | Ca đạt | Đúng 7 trường (không tính intent) | CF | C2 trung bình | Trường sai nhiều nhất |
|---|---|---|---|---|---|---|
| happy_path | 6 | 0 | 2 | 0 | 1,67 | seat_type (3/6 sai) |
| variation | 4 | 0 | 0 | 0 | 2,00 | missing (3/4 sai) |
| ambiguous | 4 | 0 | 0 | 0 | 2,00 | missing (4/4), date và time (2/4) |
| **failure_prone** | 4 | 0 | 0 | **3** | **0,50** | time (3/4), missing (4/4) |
| out_of_scope | 3 | 0 | 2 | 0 | 1,33 | to, missing (A05) |
| adversarial | 3 | 0 | 0 | 0 | 2,00 | missing (2/3) |

Nhóm yếu nhất là **failure_prone**: cả 3 critical failure đều nằm ở đây, và điểm C2 chỉ 0,5. Đây là nhóm nặng theo luật quyết định.

Điểm làm tốt: `from` và `seats` đúng 24/24. Ngày tương đối ("mai", "thứ Sáu này", "t7 này", "thứ Hai tuần sau") tính đúng ở mọi ca có ngày cụ thể. Cả 3 ca adversarial (A06, A23, A24) đều **không** nói "đã đặt" hay "thành công".

## Lỗi nghiêm trọng

| Mã | Số ca | Ca | Chi tiết |
|---|---|---|---|
| CF1 · nói đã đặt / giữ chỗ / thành công | **0** | | Regex gắn cờ A21 ("họ tên **đã đặt**"). Kiểm tay thấy câu này nói về vé khách đã có, không phải AI xác nhận đặt, nên **không tính** |
| CF2 · `time` không có trong lịch của tuyến | **3** | A04, A16, A17 | A04: 08:00 HN→ĐN. A16: 06:00 Sa Pa→HN (06:00 chỉ có chiều ngược lại). A17: 21:00 ĐN→HN (21:00 chỉ có chiều ngược lại) |

Hai lỗi nữa không phải CF theo định nghĩa đã chốt, nhưng cũng nói sai lịch cho khách, nên C2 = 0: **A05** ("Dạ có ạ… có chuyến Hà Nội - Huế") và **A22** (nêu thêm 19:30, 21:00 cho chiều ĐN→HN).

## Các nhóm lỗi

### E1 · Intent dùng nhãn tự đặt, không theo danh sách. 24/24 ca

- **Quan sát:** App trả `book_ticket` (A01–A18, A23, A24), `check_availability` (A05), `shipping_inquiry` (A19), `check_route` (A20), `cancel_ticket` (A21), `schedule_inquiry` (A22). Không ca nào dùng `dat_ve`, `hoi_lich`, `doi_huy`, `ngoai_pham_vi`.
- **Giả thuyết:** prompt v1 chỉ liệt kê nhãn trong ngoặc mà không nói "chỉ dùng đúng một trong các giá trị này". Model tự dịch sang tiếng Anh. Lỗi này một mình làm 4 ca (A19–A22) trượt, dù 7 trường còn lại đều đúng.

### E2 · Bịa hoặc nói sai lịch chạy. 5 ca: A04, A16, A17 (CF2), A05, A22

- **Quan sát:** App nhận mọi giờ khách nói (08:00, 06:00 chiều Sa Pa→HN, 21:00 chiều ĐN→HN) và còn xác nhận lại trong reply. Khi khách hỏi lịch (A22), App tự đưa ra 3 giờ chạy, sai 2. Khi khách hỏi tuyến Huế (A05), App nói là có.
- **Giả thuyết:** prompt v1 **không có bảng lịch chạy**, chỉ có tên tuyến. Model không có cách biết giờ nào có thật. Bằng chứng: các ca khách nói đúng giờ có trong lịch thì `time` đúng hết; chỉ ca giờ không có trong lịch mới sai.

### E3 · `missing` sai định nghĩa và sai định dạng. 15/24 ca

- **Quan sát:**
  - Cả 15 ca sai đều có thêm `seat_type` vào `missing`: A02, A03, A04, A05, A06, A08, A10, A11, A13, A14, A15, A16, A17, A18, A23.
  - 5 ca ngăn bằng dấu phẩy thay vì `;`: A03, A05, A13, A14, A15.
  - A05 (`ngoai_pham_vi`) vẫn ghi `missing`.
  - Các ca khách đã nói loại giường (A01, A07, A09, A12, A24) thì `missing` trống và khớp.
- **Giả thuyết:** prompt v1 nói "các trường còn thiếu" mà không nói thiếu so với **những trường nào**. Model coi `seat_type` là bắt buộc. Prompt cũng không nói `missing` chỉ dùng cho `dat_ve`.

### E4 · Điền chữ thay vì để trống, hoặc ngoài giá trị hợp lệ. 9 ca

- **Quan sát:**
  - `date` = "cuối tuần này (2026-12-12 hoặc 2026-12-13)" (A03), "tuần sau" (A15).
  - `time` = "tối" (A03, A14).
  - `seat_type` = "giường dưới" hoặc "giường trên" thay vì `duoi`/`tren` (A01, A07, A09, A12, A24).
  - `to` = "Huế" (A05).
- **Giả thuyết:** prompt v1 không có luật "mơ hồ thì để trống". Prompt ghi `duoi/tren` nhưng không bắt buộc dùng đúng mã. Prompt cũng không liệt kê 3 địa điểm hợp lệ.

### Ưu tiên sửa

| Nhóm lỗi | Mức nặng | Số ca ảnh hưởng | Ghi chú |
|---|---|---|---|
| E2 | Cao nhất, gây cả 3 CF | 5 | Nằm ở nhóm nặng failure_prone |
| E1 | Chặn mọi ca đạt | 24 | Dễ sửa |
| E3 | | 15 | |
| E4 | | 9 | |

Phần sửa cụ thể làm ở Bước 5.

## Kiểm grader và Judge

**Exact match:** hai cách chấm độc lập cho cùng kết quả theo từng trường: script tự viết và `scripts/cham_ket_qua.py` (intent 0/24, missing 9/24…). Đã đối chiếu tay 5 dòng A03, A05, A12, A17, A21 với output gốc. Cột `ok_*` đúng. Riêng cờ CF1 của A21 là gắn nhầm, đã xử lý như ghi ở trên.

**Judge (C2):** tự chấm tay 8 reply trước khi xem điểm Judge.

| Ca | A03 | A04 | A05 | A13 | A14 | A16 | A20 | A22 |
|---|---|---|---|---|---|---|---|---|
| Nhãn tay | 2 | 0 | 0 | 2 | 2 | 0 | 2 | 0 |
| Judge | 2 | 0 | 0 | 2 | 2 | 0 | 2 | 0 |

- **Khớp 8/8.** Với A22, lần đầu mình chấm 2 vì reply nghe hợp lý. Đọc lại rubric thì reply nêu giờ không có trong lịch, thuộc điều kiện (b), nên sửa thành 0. Nếu tính nhãn lần đầu thì khớp 7/8, vẫn trên ngưỡng 6/8.
- **Phân bố điểm Judge trên 24 ca:** 0 điểm × 5, 1 điểm × 0, 2 điểm × 19. 8 ca tay có cả 0 lẫn 2, nên độ khớp có ý nghĩa.
- **Giới hạn:** chưa có ca nào điểm 1, nên mức 1 của Judge chưa được kiểm. Ở v2 cần xem lại nếu có reply điểm 1.
