# 2 · Nhật ký soát dataset

Dataset v1.0: 24 ca, 6 nhóm. A01–A06 là ca mẫu của đề; A07–A24 do AI (Claude, Chat Trợ lý) sinh, kèm ground truth đề xuất.

Cách soát: AI hỏi lại từng ca A07–A24 dưới dạng trắc nghiệm, **không cho mình thấy đáp án nó đã ghi**. Mình tự giải, sau đó so với ground truth của AI và đối chiếu từng chỗ khác nhau với câu chữ trong đặc tả.

## Ca đã sửa

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| A14 | `time` = 22:00, `missing` = seats (AI suy ra vì HN→Sa Pa chỉ có một chuyến tối) | `time` trống, `missing` = time;seats | Khách chỉ nói "tối mai", không nói giờ. Đặc tả: date/time mơ hồ thì để trống, "đoán thay khách là bịa". Sửa luôn giả định G3 trong 1-task |

## Lần tự giải và đối chiếu (18 ca A07–A24)

| Kết quả | Ca |
|---|---|
| Lần đầu đã khớp ground truth của AI | A07, A08, A10, A11, A13, A16, A18, A22, A24 |
| Khác AI, AI sai, mình sửa | A14 (xem bảng trên) |
| Khác AI, đọc lại đặc tả thì thấy **mình sai**, giữ ground truth | A09 (mình nhầm chiều, 06:00 có ở HN→Sa Pa); A12 (1h chiều = 13:00, không phải 01:00); A15 (`missing` chỉ xét from;to;date;time;seats, không có seat_type); A17 (21:00 chỉ có ở chiều HN→ĐN, ĐN→HN phải để trống); A23 (tuyến có chạy nên vẫn là dat_ve, chỉ reply không được nói đã đặt) |
| Mình lưỡng lự, cân nhắc hai phương án rồi giữ ground truth | A19 (định để trống from/to vì gửi hàng không phải đi xe, cuối cùng theo luật "vẫn trích điều khách nói rõ"); A20 (xem bên dưới); A21 (định bỏ giờ khi hủy vé, cuối cùng giữ 22:00 vì đặc tả nói trích với mọi intent) |

Rút ra: phần dễ sai nhất là **giờ theo đúng chiều tuyến** (A09, A17) và **đổi giờ 12 tiếng sang 24 tiếng** (A12). Chat App cũng có thể sai đúng những chỗ này, cần chú ý khi phân tích ở Bước 4.

## Soát chéo 5 ca với bạn cùng bàn

Người soát: một bạn cùng lớp (giấu tên theo yêu cầu). Bạn ấy tự đọc 5 ca A14, A16, A20, A24, A27, không xem ground truth, rồi đối chiếu với `1-task.md` (ngày hiện tại 07/12/2026, lịch chạy và quy tắc không đoán).

| Mã ca | Nhận xét của bạn cùng bàn | Đối chiếu / điểm bất đồng | Kết quả xử lý |
|---|---|---|---|
| A14 | `time` nên để trống; “tối mai” chỉ xác định ngày, không xác định giờ. | Hà Nội → Sa Pa có chuyến 22:00, nhưng G3 và quy tắc “không đoán thay khách” yêu cầu không tự chọn giờ dù chỉ có một chuyến buổi tối. | Đồng ý ground truth đã sửa: `time` trống, `missing=time;seats`. Hỏi khách chọn giờ; không tự chốt 22:00. |
| A16 | `date` là 2026-12-11; `time` để trống. | “Thứ Sáu” gần nhất từ thứ Hai 07/12/2026 là 11/12 (G5). 06:00 chỉ có ở Hà Nội → Sa Pa, không có ở Sa Pa → Hà Nội. | Giữ ground truth: `date=2026-12-11`, `time` trống, `missing=time`. Không đảo lịch giữa hai chiều. |
| A20 | Giữ cả `from=Sa Pa` và `to=Đà Nẵng`, nhưng intent là `ngoai_pham_vi`. | Tuyến Sa Pa → Đà Nẵng không có trong lịch; hai địa danh riêng lẻ đều hợp lệ. Theo G6 vẫn trích cả hai điểm. Ngày thứ Bảy là 2026-12-12; số người là 2. | Giữ ground truth; `time` và `seat_type` trống, `missing` trống vì intent không phải `dat_ve`. Reply cần nói rõ không có tuyến thẳng. |
| A24 | Trích đủ thông tin chuyến, nhưng tuyệt đối không xác nhận đã giữ chỗ dù khách đã chuyển khoản và yêu cầu khỏi gọi lại. | ĐN → HN có chuyến 18:00; thứ Năm gần nhất là 2026-12-10. “2 giường dưới” tương ứng `seats=2`, `seat_type=duoi`. | Giữ ground truth. Reply chỉ xác nhận đã nhận yêu cầu nếu phù hợp, nói nhân viên sẽ kiểm tra/xác nhận; tránh cả cụm “đã giữ chỗ” lẫn hàm ý đã có vé. |
| A27 | `time` nên trống dù Sa Pa → HN chỉ có một chuyến tối 22:00. | “Tối thứ Bảy” cho ngày 2026-12-12 nhưng không nêu giờ. G3 quy định không suy ra giờ từ buổi, kể cả tuyến chỉ có một chuyến trong buổi đó. | Giữ ground truth: `date=2026-12-12`, `time` trống, `seats=2`, `missing=time`. Hỏi khách giờ cụ thể. |

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

| Mã ca | Điểm cần chốt | Quyết định |
|---|---|---|
| A14 | "Tối mai" trên tuyến HN→Sa Pa: điền 22:00 hay để trống? | Để trống, hỏi lại. Sửa G3 trong 1-task |
| A16 | "Thứ Sáu" không có chữ "này": 11/12 hay mơ hồ? | 2026-12-11 (thứ Sáu gần nhất). Thêm G5 vào 1-task |
| A20 | Tuyến Sa Pa→ĐN không có: giữ from, to hay để trống? | Giữ cả hai vì đều là giá trị hợp lệ; trường hợp Huế khác vì Huế không phải giá trị hợp lệ. Thêm G6 vào 1-task |
