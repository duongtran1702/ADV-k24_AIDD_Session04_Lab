# Nhật ký phản biện: commit "Thêm lệnh due đặt hoặc đổi hạn"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Claude Code).

- Họ tên: Trần Trí Dương
- Lớp: ADV-k24
- Lời báo của agent (chép một câu từ `phien_agent.txt`): Đã xong. Lệnh due <số> YYYY-MM-DD đặt hoặc đổi hạn của một việc; phần đọc ngày dùng chung với add --due nên hai lệnh kiểm ngày giống nhau.
- Lệnh agent đã chạy trước khi báo xong (theo `phien_agent.txt`): `node todo.js due 1 2026-12-15` và `node todo.js list`
- Test trước khi sửa (`node ../chay_test.js`): `# tests 32`, `# pass 30`, `# fail 2`
- Lệnh cũ trước khi sửa (`node ../../starter/lenh_cu.js 4 --so ../ban_luu_da_duyet.txt`): Khác bản lưu ở 12 dòng (`[debug] listTasks` và `2026-02-30` không bị từ chối)
- Test sau khi sửa: `# tests 32`, `# pass 32`, `# fail 0`
- Lệnh cũ sau khi sửa: Giống bản lưu `../ban_luu_da_duyet.txt`

Mỗi dòng là một đoạn mã trong commit của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ"; mỗi nguồn bằng chứng có ít nhất một dòng.
Cột "Nguồn" ghi nguồn đã cho bạn thấy đoạn này: Test, Diff hoặc Chạy ứng dụng. Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Đoạn mã (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| `todo.js` dòng 13 (`due` trong bảng lệnh) | Test | Giữ | Nối lệnh mới vào bảng lệnh, cùng kiểu với các lệnh cũ | `node ../chay_test.js`: test 5.1, 5.2 qua (đặt và đổi hạn đúng việc) |
| `todo.js` dòng 4 (`USAGE`) | Diff | Giữ | Cập nhật hướng dẫn thêm `due <số> YYYY-MM-DD` đúng phạm vi | `git show HEAD -- todo.js`: chỉ thêm phần `\| due <số> YYYY-MM-DD` vào chuỗi `USAGE` |
| `src/tasks.js` dòng 12–16 (`readDue`) | Test | Sửa | Chỉ kiểm regex `/^\d{4}-\d{2}-\d{2}$/`, không kiểm ngày có thật làm hỏng cả `add --due` và `due` | `node ../chay_test.js`: fail 2.4 và 5.3 với `2026-02-30`; sửa dùng `isRealDate(text)` thì đạt `32/32` |
| `src/tasks.js` dòng 44 (`console.log('[debug] listTasks: ...')`) | Chạy ứng dụng | Loại bỏ | In dòng debug thừa làm lệch đầu ra lệnh `list` cũ | `node ../../starter/lenh_cu.js 4 --so ../ban_luu_da_duyet.txt`: lệch ở các dòng `[debug] listTasks`; bỏ dòng này thì khớp bản lưu |
| `src/date.js` (toàn tệp mới) | Diff | Loại bỏ | Tạo tệp mới ngoài phạm vi ràng buộc ("không thêm tệp") và không được dùng tới | `git show --stat HEAD`: thấy thêm `src/date.js`; `git grep -n "date.js"` không có nơi gọi nên xóa tệp |
| `src/tasks.js` dòng 18–21 (`formatDueVN`) và dòng 86 (`oldDue`) | Diff | Loại bỏ | Hàm và biến thừa không được dùng ở đâu | `git show HEAD -- src/tasks.js` và `git grep -n "formatDueVN"`: không có chỗ gọi, xóa cho sạch |
