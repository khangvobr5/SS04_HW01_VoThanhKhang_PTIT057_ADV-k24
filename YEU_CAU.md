# Yêu cầu cho lệnh `undone`

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong, đưa việc đó trở lại trạng thái chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chạy chính là `todo.js` nằm ở thư mục gốc của dự án, hiện đã có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong tệp `todos.json` cùng thư mục với `todo.js`. Khi chạy `list`, mỗi việc in theo mẫu `#<số> [ ] <tên việc>` (chưa xong) hoặc `#<số> [x] <tên việc>` (đã xong).

Ràng buộc: Chỉ sửa `todo.js`, không sửa hoặc tạo thêm tệp nào khác. Không cài gói npm, chỉ dùng mô-đun có sẵn của Node. Không đổi tên hay đổi cách lưu dữ liệu của `todos.json`. Chỉ đổi đúng việc được chỉ định, giữ nguyên các việc khác. Khi không làm được, in đúng một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên dữ liệu. Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp" đã xong: `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp`, thoát mã 0, và `node todo.js list` in `#1 [ ] Đặt phòng họp`.
- Có hai việc #1 "A" và #2 "B" đều đã xong: `node todo.js undone 2` rồi `node todo.js list` in `#1 [x] A` và `#2 [ ] B` (việc #1 giữ nguyên).
- Thiếu số hoặc không phải số: `node todo.js undone` và `node todo.js undone abc` in đúng một dòng lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Số không có trong danh sách: `node todo.js undone 99` in đúng một dòng lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Việc chưa xong: với việc #2 đang ở trạng thái `[ ]`, `node todo.js undone 2` in đúng một dòng lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Ba lệnh cũ giữ nguyên: `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list` in lần lượt `Đã thêm #1: Đặt phòng họp`, `Đã xong #1: Đặt phòng họp`, `#1 [x] Đặt phòng họp`.
```
