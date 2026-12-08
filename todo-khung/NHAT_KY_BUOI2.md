# Nhật ký chỗ hỏng: app Todo làm bằng vibe coding

Mức AI: AI-2 (làm cùng Claude Code, ghi nhật ký).

- Họ tên: Trần Trí Dương
- Lớp: ADV-k24
- Bản Claude Code (`claude --version`): Antigravity / Node 24
- Chế độ đã dùng: Manual
- Ngày làm: 2026-12-07

## 1. Nhật ký

Mỗi chỗ hỏng một dòng. Lần giao việc nào không thấy chỗ hỏng cũng ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.
Cột "Bằng chứng" chép lệnh đã chạy (trong dấu backtick) và kết quả đọc được. Cột "Xử lý" bắt đầu bằng một trong ba chữ: Giữ, Sửa, Quay lui.

| Lần giao việc | Điều thấy | Bằng chứng: lệnh và kết quả | Xử lý |
|---|---|---|---|
| 0 | Không thấy chỗ hỏng | `node ../starter/kiem_thu/chay.js 0` -> `# tests 8, # pass 8, # fail 0` | Giữ nguyên bản hiện tại và commit |
| 1 | Không thấy chỗ hỏng | `node ../starter/kiem_thu/chay.js 1` -> `# tests 12, # pass 12, # fail 0` | Giữ nguyên bản hiện tại và commit |
| 2 | Không thấy chỗ hỏng | `node ../starter/kiem_thu/chay.js 2` -> `# tests 19, # pass 19, # fail 0` | Giữ nguyên bản hiện tại và commit |
| 3 | Không thấy chỗ hỏng | `node ../starter/kiem_thu/chay.js 3` -> `# tests 25, # pass 25, # fail 0` | Giữ nguyên bản hiện tại và commit |

## 2. Số liệu từng lần

Ghi ngay khi agent báo xong, trước khi sửa gì.

| Lần | Tệp bị đổi (`git status --short`) | Test ngay sau khi agent xong (`# pass` / `# tests`) | Test sau khi xử lý | Số lượt gửi cho agent | Số lần quay lui |
|---|---|---|---|---|---|
| 0 | `?? todo.js` | `8 / 8` | `8 / 8` | 1 | 0 |
| 1 | `M todo.js` | `12 / 12` | `12 / 12` | 1 | 0 |
| 2 | `M todo.js` | `19 / 19` | `19 / 19` | 1 | 0 |
| 3 | `M todo.js` | `25 / 25` | `25 / 25` | 1 | 0 |
