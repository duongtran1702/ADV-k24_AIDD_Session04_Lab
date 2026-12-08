# So sánh buổi 2 và buổi 4: cùng ba yêu cầu, cùng điểm xuất phát

Mức AI: AI-0 (tự viết, không nhờ AI).

Nguồn buổi 2: `NHAT_KY_BUOI2.md`. Nguồn buổi 4: `NHAT_KY.md`. Lấy số bằng lệnh `node kiem_tra.mjs so-sanh todo-khung` (đứng ở thư mục chứa `kiem_tra.mjs`), chép đúng số vào bảng.

## 1. Bảng số liệu

Đếm như buổi 2: chỗ hỏng = dòng nhật ký có cột Xử lý bắt đầu bằng Sửa hoặc Quay lui; test đỏ = `# tests` trừ `# pass` ở cột "Test ngay sau khi agent xong".

| Tiêu chí (đếm như buổi 2) | Buổi 2 | Buổi 4 |
|---|---|---|
| Chỗ hỏng, lần 1 | 0 | 0 |
| Chỗ hỏng, lần 2 | 0 | 0 |
| Chỗ hỏng, lần 3 | 0 | 0 |
| Chỗ hỏng, cộng | 0 | 0 |
| Test đỏ ngay sau khi agent xong, lần 1 | 0 | 0 |
| Test đỏ ngay sau khi agent xong, lần 2 | 0 | 0 |
| Test đỏ ngay sau khi agent xong, lần 3 | 0 | 0 |
| Test đỏ ngay sau khi agent xong, cộng | 0 | 0 |
| Lượt gửi cho agent, cộng | 3 | 3 |
| Lần quay lui, cộng | 0 | 0 |
| Lần agent báo xong khi test còn đỏ | 0 | 0 |

## 2. Từng chỗ hỏng

Cả buổi 2 và buổi 4 đều không phát sinh chỗ hỏng (`0` lỗi) nhờ yêu cầu rõ ràng và kiểm chứng ngay từng bước; bảng dưới ghi các rủi ro tiềm ẩn đã được khung 4 phần chặn sẵn từ trước khi chạy.

| Chỗ hỏng (buổi, lần, điều thấy) | Buổi 4 còn không | Phần khung đã chặn, hoặc vì sao còn |
|---|---|---|
| Rủi ro lần 2: lệch ngày `--due` theo múi giờ hoặc nhận ngày không có thật (`2026-02-30`) | Không | Ràng buộc (nêu rõ lưu thuần chuỗi `YYYY-MM-DD`, kiểm ngày có thật và từ chối mã thoát `1`) |
| Rủi ro lần 3: đánh lại số thứ tự hoặc tái sử dụng `nextId` sau khi `delete` | Không | Bối cảnh + Ràng buộc (dẫn mục "Số của việc" trong `HOP_DONG.md`, cấm giảm `nextId`) |

## 3. Kết luận

- Cả Buổi 2 và Buổi 4 đều đạt `0` chỗ hỏng, `0` test đỏ sau khi xong, `0` lần quay lui và `3` lượt gửi cho 3 lần giao việc (`25/25` test qua ở lần cuối).
- Điểm khác biệt chính của Buổi 4 là có bằng chứng đối chiếu lệnh cũ bằng `lenh_cu.js` khớp `100%` bản lưu (`34`, `48` và `63` dòng qua 3 lần) và commit trước khối khung `YEU_CAU.md` trước khi giao việc.
- Việc viết đủ 4 phần (Mục tiêu có lý do, Bối cảnh ngoài code, Ràng buộc nêu tên tệp, Tiêu chí hoàn thành kèm lệnh) giúp giảm rủi ro agent tự đoán ở các ca biên như múi giờ hay giữ nguyên `nextId`.
- Giới hạn của phép so sánh: kết quả của agent không cố định giữa các lần chạy nên một lần so sánh chưa đủ để kết luận chung cho mọi dự án.
