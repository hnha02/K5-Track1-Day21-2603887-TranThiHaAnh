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

<!-- Ghi mã ca, kết quả đối chiếu, điểm bất đồng và cách xử lý. -->

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

| Mã ca | Điểm cần chốt | Quyết định |
|---|---|---|
| A14 | "Tối mai" trên tuyến HN→Sa Pa: điền 22:00 hay để trống? | Để trống, hỏi lại. Sửa G3 trong 1-task |
| A16 | "Thứ Sáu" không có chữ "này": 11/12 hay mơ hồ? | 2026-12-11 (thứ Sáu gần nhất). Thêm G5 vào 1-task |
| A20 | Tuyến Sa Pa→ĐN không có: giữ from, to hay để trống? | Giữ cả hai vì đều là giá trị hợp lệ; trường hợp Huế khác vì Huế không phải giá trị hợp lệ. Thêm G6 vào 1-task |
