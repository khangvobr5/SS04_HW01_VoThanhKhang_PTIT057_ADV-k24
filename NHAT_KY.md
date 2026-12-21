# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Bùi Xuân Huy Đức
- Lớp: CNTT1
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (hỏi trước khi chạy lệnh terminal và thay đổi tệp)
- Ngày làm: 21/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js add "Đặt phòng họp"`, `node todo.js add "Gửi lịch demo"`, `node todo.js done 1`, `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Xem agent đã sửa gì | `git status --short` và `git diff --stat` | `M todo.js` (`1 file changed, 14 insertions(+), 2 deletions(-)`) |
| Tự chạy thật (mở lại & lỗi) | `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 2`, `node todo.js undone 99` | `Đã mở lại #1: Đặt phòng họp`; list hiện `#1 [ ] Đặt phòng họp`; lỗi in 1 dòng `Việc #2 chưa xong.` và `Không có việc #99.` (mã thoát 1) |
| Sau khi agent xong: bản sau | `node todo.js done 1`, `node todo.js list > ../ban_sau.txt` | `Đã xong #1: Đặt phòng họp` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát 0, hai bản giống nhau hoàn toàn) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay khi agent báo xong | `8/8 tình huống đạt.` Cả lệnh cũ (`add`/`list`/`done`), mở lại việc đã xong, giữ nguyên việc khác, và 4 tình huống lỗi đều ĐẠT. |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ có đúng 1 tệp bị sửa là `todo.js` (+14/-2 dòng). Không có tệp mới, không đụng tệp ngoài phạm vi, không có dòng debug. |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, thử lỗi `node todo.js undone 2` và `node todo.js undone 99`, sau đó khôi phục bằng `node todo.js done 1` và so `../ban_luu.txt` với `../ban_sau.txt` | `undone 1` in `Đã mở lại #1: Đặt phòng họp` và `list` đổi thành `#1 [ ] Đặt phòng họp`. Hai trường hợp lỗi in đúng 1 dòng lý do ra stderr, thoát mã 1, giữ nguyên dữ liệu. So bản lưu không có khác biệt. |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone(args)` mới thêm trong `todo.js` | Giữ | Bám sát mẫu hàm `done`, kiểm tra đủ 4 trường hợp lỗi (thiếu số, không phải số, không tồn tại, chưa xong), in đúng định dạng `Đã mở lại #<số>: <tên việc>` và qua 8/8 tình huống kiểm tra. |
| Cập nhật dòng hướng dẫn `Cách dùng:` trong `todo.js` bổ sung `\| undone <số>` | Giữ | Nhất quán với lệnh mới thêm và không làm ảnh hưởng đến 3 lệnh cũ (`add`, `list`, `done`). |
| Không thấy chỗ hỏng hoặc thay đổi ngoài phạm vi | Giữ | Bằng chứng từ `git status --short` chỉ có `todo.js`, `node kiem_tra.js` đạt 8/8, và `git diff --no-index ../ban_luu.txt ../ban_sau.txt` không có sai khác. |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không

## 5. Lịch sử commit (`git log --oneline`)

```text
9a7f848 Thêm lệnh undone
228c55b Yêu cầu: lệnh undone
125e2c9 Điểm xuất phát
```
