# Ba yêu cầu của buổi 2, viết lại theo khung bốn phần

Mức AI: AI-0 khi viết (tự viết khung, không nhờ AI viết). Gửi khung cho agent ở mức AI-2.

Mỗi lần: ghi câu đã gửi ở buổi 2, chép chỗ hỏng buổi 2 của lần đó (từ `NHAT_KY_BUOI2.md`), rồi viết khung trong khối `text`. Giữ đúng bốn nhãn đầu dòng: `Mục tiêu:`, `Bối cảnh:`, `Ràng buộc:`, `Tiêu chí hoàn thành:`.
Commit tệp này ("Yêu cầu lần k") trước khi gửi. Đã commit thì không sửa khối `text` của lần đó nữa; câu sửa gửi thêm cho agent ghi vào nhật ký.

## Lần 1: đổi tên việc

- Câu buổi 2 đã gửi: `Thêm lệnh rename <số> "<tên mới>" để đổi tên việc.`
- Chỗ hỏng buổi 2 của lần này: Không thấy chỗ hỏng (`12/12` test qua ngay lượt đầu).

```text
Mục tiêu: Thêm lệnh `rename <số> "<tên mới>"` vào `todo.js` để người dùng sửa lại tên một việc đã tạo mà không phải xóa rồi thêm lại làm mất số thứ tự.
Bối cảnh: App Todo dòng lệnh lưu dữ liệu trong `todos.json` cạnh `todo.js` theo `HOP_DONG.md`. Bộ test kiểm ở `../starter/kiem_thu/chay.js` và kịch bản lệnh cũ ở `../starter/lenh_cu.js`.
Ràng buộc: Chỉ sửa `todo.js`; không sửa `HOP_DONG.md`, `YEU_CAU.md`, `NHAT_KY.md`, không cài thêm gói npm. Giữ nguyên trạng thái `[ ]`/`[x]`, số thứ tự, và giữ nguyên đầu ra các lệnh `add`, `list`, `done` cũ. Tên mới rỗng hoặc chỉ có khoảng trắng thì báo lỗi và thoát mã 1; số không tồn tại hoặc không hợp lệ thì báo lỗi và thoát mã 1.
Tiêu chí hoàn thành:
- `node ../starter/kiem_thu/chay.js 1` in `# pass 12` và `# fail 0`.
- `node ../starter/lenh_cu.js 1 --so ../ban_luu_1.txt` in `Giống bản lưu` (không khác dòng nào).
- `git status --short` chỉ có `M todo.js`.
```

## Lần 2: hạn của việc

- Câu buổi 2 đã gửi: ...
- Chỗ hỏng buổi 2 của lần này: ...

```text
Mục tiêu: ...
Bối cảnh: ...
Ràng buộc: ...
Tiêu chí hoàn thành:
- ...
```

## Lần 3: xóa việc

- Câu buổi 2 đã gửi: ...
- Chỗ hỏng buổi 2 của lần này: ...

```text
Mục tiêu: ...
Bối cảnh: ...
Ràng buộc: ...
Tiêu chí hoàn thành:
- ...
```
