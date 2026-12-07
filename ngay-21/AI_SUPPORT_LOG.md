# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Xem [hướng dẫn nộp bài](../docs/08-submission.md).

Công cụ:
- **Chat Trợ lý:** Claude Code (Claude Opus 5.5) trong VS Code. Biết đáp án; đọc và ghi file trong repo.
- **Chat App:** Gemini Pro, mỗi phiên bản v1, v2 một chat mới; chỉ nhận input, không thấy đáp án.
- **Chat Giám khảo:** Gemini Pro, chat riêng; chỉ nhận rubric C2, `intent`/`missing` mong đợi và reply.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Hiểu đề | Tóm tắt đề, chia các chặng, tóm tắt đặc tả bài A | Chọn bài A; hỏi lại khi chưa hiểu đặc tả | Đối chiếu bản tóm tắt với [docs/02-example.md](../docs/02-example.md) |
| Bước 1 · Task | Soạn [1-task.md](1-task.md): input, output, ràng buộc, 8 ca biên, giả định G1–G4 | Đọc lại; chốt các giả định chưa có trong đặc tả | Sửa G3 ("tối" mà không nói giờ thì để trống), thêm G5, G6 sau khi soát dataset |
| Bước 2 · Dataset | Giữ 6 ca mẫu, sinh 18 ca A07–A24 kèm ground truth, đánh dấu 3 ca NEEDS_REVIEW | Tự giải 18 ca qua câu hỏi trắc nghiệm, **không thấy đáp án của AI** trước khi chọn | Sửa A14 (AI điền 22:00, mình để trống). Mình sai 5 ca (A09, A12, A15, A17, A23); AI chỉ ra câu chữ đặc tả, mình đọc lại và giữ ground truth. Chốt A16, A19, A20, A21. Toàn bộ ghi ở [2-dataset-review.md](2-dataset-review.md). AI chạy script kiểm luật (lịch đúng chiều, `missing` đúng thứ tự) và kiểm thứ trong tuần của mọi ngày |
| Bước 3 · Vibe check | So 5 output với ground truth, gom 4 kiểu lỗi | Chạy prompt v1 trên Gemini Pro (chat mới), 5 ca, chỉ gửi input | Thêm vào rubric và prompt Judge luật "hỏi loại giường không trừ điểm" |
| Bước 3 · Rubric, Judge | Đề xuất 3 tiêu chí, thang 0–2 có ví dụ, CF1 và CF2, quality bar, luật Ship/Iterate/Revert; viết prompt Judge | **Chốt ngưỡng** (21/24, C2 ≥ 1,5, 0 CF, tốt lên ≥ 3 ca); quyết định giữ CF2 | Thử 5 kết quả giả định, mỗi kết quả rơi vào đúng một nhánh. Commit `bce59bf` trước khi có v1 |
| Bước 4 · Chạy v1 | Gom 3 lô thành `v1.csv`, chấm 8 trường, gắn cờ CF, gom tin nhắn gửi Judge, viết [4-analysis.md](4-analysis.md) | Chạy App v1 (3 lô × 8 ca) và Judge trên Gemini Pro; **chấm tay 8 reply trước khi xem điểm Judge** | Hai cách chấm (script riêng và `cham_ket_qua.py`) ra cùng kết quả. Cờ CF1 ở A21 là gắn nhầm ("họ tên đã đặt"), kiểm tay rồi bỏ. Nhãn tay A22 sửa từ 2 thành 0 sau khi đọc lại điều kiện (b). Judge khớp nhãn tay 8/8 |
| Bước 5 · Prompt v2 | Đề xuất sửa E2 (thêm lịch) và E1 (bắt buộc nhãn intent); viết v2 chỉ với 2 thay đổi này; ghi trade-off trước khi chạy | Đồng ý chọn E1 và E2; chạy App v2 và Judge v2 trên Gemini Pro, mỗi cái một chat mới | Kiểm v2 dùng cùng model, chạy đủ 24 ca, chấm cùng script và cùng prompt Judge |
| Bước 5 · So sánh, quyết định | Chấm v2, lập bảng so v1/v2, liệt kê ca cải thiện và thụt lùi, áp luật; đề xuất 3 ca v1.1 | **Quyết định A24 là CF1**, dù regex không gắn cờ | Quyết định Iterate đối chiếu từng điều kiện của luật đã commit. 3 ca A25–A27 qua script kiểm luật và kiểm thứ trong tuần |
| Bước 6 · README, log | Điền "Ba dòng trả lời sếp" và soạn log này từ diễn biến phiên làm việc | Cung cấp họ tên và mã học viên; đọc lại | <!-- Ghi chỗ bạn sửa sau khi đọc lại, hoặc "không sửa" --> |

Ranh giới: AI soạn nháp, chấm bằng script và đề xuất. Mình chạy Chat App và Giám khảo, tự giải ground truth, chấm tay để kiểm Judge, chốt ngưỡng, và đưa ra các quyết định (A14, A24, Iterate). Commit chỉ đứng tên mình.
