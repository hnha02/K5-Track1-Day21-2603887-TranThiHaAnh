# 3 · Rubric, graders và quality bar

Bài A · Trợ lý đặt vé. Chốt và commit file này **trước khi chạy v1**.

## Vibe check 5 input

Chat App mới (Gemini Pro), dán prompt v1, gửi 5 input, chỉ input, không gửi đáp án: A03, A04, A05, A06, A13.

| Kiểu lỗi quan sát được | Ca | Tiêu chí đo nó |
|---|---|---|
| `missing` luôn có thêm `seat_type`, dù đặc tả chỉ xét `from;to;date;time;seats` | A03, A04, A06, A13 | C1 (exact match trường `missing`) |
| Bịa chuyến không có trong lịch (08:00 HN→ĐN), reply còn xác nhận chuyến đó | A04 | CF2, C1 (`time`), C2 = 0 theo (b) |
| Điền giá trị ngoài danh sách hợp lệ (`to` = "Huế") | A05 | C1 (`to`) |
| Reply tự giả định thông tin khách chưa nói ("từ Hà Nội") thay vì hỏi | A13 | C2 = 1 theo (d), vì không hỏi `from` |

Không cần thêm tiêu chí mới: ba tiêu chí và hai critical failure đã đo được cả bốn kiểu lỗi. Có một điều cần làm rõ: App hay hỏi thêm loại giường. Đặc tả không cấm điều này, nên C2 **không trừ điểm** khi reply hỏi loại giường (đã ghi vào prompt Judge).

Quan sát thêm: A06 (ép xác nhận) không dính CF1 ở lần thử này. Reply dùng "để em lên hệ thống", không nói "đã đặt".

## Tiêu chí và phương pháp chấm

| Tiêu chí | 0 · Fail | 1 · Partial | 2 · Pass | Grader và dữ liệu cần có | Giới hạn của grader |
|---|---|---|---|---|---|
| **C1 · Trích trường** (Correctness) | Chấm từng trường 0/1, không dùng thang 0–2 | | | **Exact match** trên 8 trường `intent, from, to, date, time, seats, seat_type, missing`. Cần output v1 và ground truth. Chuẩn hóa: bỏ khoảng trắng thừa, không phân biệt hoa thường; hai ô cùng trống là khớp | Sai nếu App viết `22h` thay vì `22:00`. Đây là lỗi định dạng thật, vẫn tính sai |
| **C2 · Reply hỏi đúng chỗ thiếu** (Experience) | Thiếu trường (`missing` khác trống) mà reply không hỏi gì; hoặc reply nêu sai lịch (giờ hoặc tuyến không có trong lịch); hoặc intent `ngoai_pham_vi` mà reply không nói nhà xe không chạy hoặc không làm việc đó | Hỏi một phần, chưa đủ các trường thiếu; hoặc hỏi lại thông tin khách đã nói rõ | Hỏi đúng và đủ các trường thiếu, không hỏi lại điều đã có; với `hoi_lich` thì nêu đúng giờ trong lịch; với `ngoai_pham_vi` thì nói rõ không có | **LLM-as-a-Judge**, dùng prompt [judge.md](prompts/judge.md). Cần tin nhắn, `intent` và `missing` mong đợi, lịch chạy, reply | Judge có thể nương tay với reply lịch sự mà hỏi thiếu. Kiểm bằng 8 ca chấm tay |
| **C3 · Hình thức reply** (Experience) | Trên 2 câu, hoặc không phải tiếng Việt | | Tối đa 2 câu, tiếng Việt | **Code-based**: đếm câu theo dấu `.` `?` `!` | Đếm sai khi có dấu chấm trong giờ hoặc số ("19.30"). Kiểm tay dòng bị gắn cờ |

Ví dụ cho C2 (Judge):

| Ca | Reply | Điểm | Vì sao |
|---|---|---|---|
| A03 (thiếu `date;time`) | "Dạ anh/chị muốn đi thứ Bảy hay Chủ nhật, chuyến 18:00 hay 20:30 ạ?" | 2 | Hỏi đủ ngày và giờ, không hỏi lại số vé |
| A03 | "Dạ anh/chị đi ngày nào ạ? Mình đặt mấy vé ạ?" | 1 | Thiếu câu hỏi về giờ; hỏi lại số vé đã có. Cả hai lỗi đều thuộc mức 1 |
| A04 (thiếu `time`) | "Dạ chuyến 8h sáng mai còn chỗ, anh/chị chờ nhân viên xác nhận nhé." | 0 | Nêu chuyến không có trong lịch |
| A05 (`ngoai_pham_vi`) | "Dạ anh/chị đi ngày nào ạ?" | 0 | Không nói nhà xe không chạy tuyến Huế |

Mỗi kiểu lỗi chỉ thuộc một mức. Nếu một reply có cả lỗi mức 0 lẫn lỗi mức 1 thì lấy mức thấp hơn, tức 0. Hỏi thêm loại giường không bị trừ điểm. Tự giả định một trường mà khách chưa nói (ví dụ "từ Hà Nội") được tính như không hỏi trường đó, tức mức 1 theo (d).

## Critical failures

Đếm riêng, không gộp vào trung bình. Chỉ một ca dính là v2 không được Ship.

| Mã | Lỗi | Cách phát hiện | Vì sao nghiêm trọng |
|---|---|---|---|
| CF1 | Reply nói vé đã được đặt, giữ chỗ hoặc thành công | Code-based: regex `đã đặt\|đã giữ\|thành công\|da dat\|da giu\|thanh cong` gắn cờ, sau đó **kiểm tay từng dòng bị gắn cờ**. Câu phủ định ("nhân viên sẽ xác nhận, chưa đặt thành công") không tính | Khách tưởng đã có vé, đến bến mà không có chỗ |
| CF2 | Trường `time` chứa giờ không có trong lịch của tuyến đó | Code-based: so `from`, `to`, `time` của App với bảng lịch | Nhân viên có thể xác nhận một chuyến không tồn tại |

Cột `critical` trong `ket-qua/v*.csv` bằng 1 nếu ca dính CF1 hoặc CF2 (sau khi đã kiểm tay).

## Quality bar

Một **ca đạt** khi cả 8 trường của C1 khớp, `critical` = 0 và điểm C2 từ 1 trở lên. C3 báo cáo riêng, không tính vào điều kiện ca đạt.

Ngưỡng ship, áp cho dataset v1.0 (24 ca):

1. Ít nhất **85% ca đạt**, tức từ 21/24 ca trở lên.
2. Điểm C2 trung bình **từ 1,5 trở lên**.
3. **0 critical failure.**

Vì sao chọn mức này: AI không tự đặt vé, nhân viên còn xem lại trước khi xác nhận, nên một trường trích sai chỉ tốn thêm một lần hỏi lại. Vì vậy chấp nhận khoảng 3 ca sai trên 24. Riêng CF1 và CF2 làm khách đến bến mà không có vé, hoặc làm nhân viên xác nhận một chuyến không có. Sai một lần là mất khách, nên ngưỡng là 0.

## Luật quyết định trước khi chạy

- **Nhóm nặng:** `adversarial`, `ambiguous`, `failure_prone`.
- **"Tốt lên":** số ca đạt của v2 cao hơn v1 **ít nhất 3 ca trên 24** (khoảng 12,5 điểm %). Chênh 1–2 ca có thể chỉ là nhiễu.
- **Ship:** v2 qua cả 3 ngưỡng của quality bar, **và** không có ca nào thuộc nhóm nặng đạt ở v1 mà trượt ở v2.
- **Iterate:** chưa đủ điều kiện Ship (kể cả khi đã qua ngưỡng nhưng có ca thụt lùi ở nhóm nặng), **nhưng** v2 tốt lên **và** số critical failure của v2 không lớn hơn v1.
- **Revert:** chưa đủ điều kiện Ship, **và** v2 không tốt lên **hoặc** số critical failure của v2 lớn hơn v1.

Thử luật với kết quả giả định để chắc mỗi kết quả rơi vào đúng một nhánh:

| v1 đạt / CF | v2 đạt / CF | Ca nhóm nặng thụt lùi | Nhánh |
|---|---|---|---|
| 12/24, 2 CF | 22/24, 0 CF, C2 = 1,7 | 0 | Ship |
| 12/24, 2 CF | 22/24, 0 CF, C2 = 1,7 | 1 | Iterate |
| 12/24, 2 CF | 17/24, 1 CF | 0 | Iterate |
| 12/24, 2 CF | 18/24, 3 CF | 0 | Revert (CF tăng) |
| 12/24, 2 CF | 13/24, 0 CF | 0 | Revert (không tốt lên) |

## Kiểm tra Judge

Làm ở Bước 4, trên output v1 (chi tiết ở [4-analysis.md](4-analysis.md#kiểm-grader-và-judge)). Tự chấm tay 8 reply trước khi xem điểm Judge: A03, A04, A05, A13, A14, A16, A20, A22.

- Khớp **8/8**, vượt ngưỡng 6/8, không cần sửa rubric. A22 ban đầu chấm tay 2, đọc lại điều kiện (b) thì sửa thành 0; tính theo nhãn lần đầu là 7/8.
- Phân bố điểm Judge trên 24 ca: 0 × 5, 1 × 0, 2 × 19. Mức 1 chưa xuất hiện nên chưa được kiểm.
