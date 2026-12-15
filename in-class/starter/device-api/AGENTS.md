## Lệnh
- Chạy API: `npm start`
- Chạy bộ test tự động: `npm test`
- Chạy kiểm tra đầy đủ (test và kiểm tên): `npm run check`
- Kiểm tra trạng thái thay đổi git: `git status --short`

## Cấu trúc thư mục
- `src/server.js`: điểm khởi chạy HTTP server và bảng `routes` định tuyến chính
- `src/routes/`: chứa các tệp xử lý route theo quy ước (như `src/routes/devices.js`)
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị qua `readDevices`, `writeDevices`
- `src/lib/text.js`: chứa các hàm xử lý chuỗi dùng chung `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: chứa các hàm phản hồi HTTP `reply`, `replyError`, `readBody`
- `scripts/check_names.js`: script kiểm tra quy ước đặt tên tệp, route và hàm xử lý
- `data/devices.json`: tệp JSON lưu trữ dữ liệu thiết bị gốc
- `test/`: chứa các tệp kiểm thử tự động (như `test/devices.test.js`, `test/text.test.js`)

## Quy ước code
- Tên tệp trong `src/` và `test/` phải viết chữ thường, nối bằng dấu gạch dưới (ví dụ: `device_store.js`, `check_list.test.js`).
- Đường dẫn route dùng chữ thường, nối bằng dấu gạch ngang (ví dụ: `/devices/:code/borrow`, `/devices/check-list`).
- Hàm xử lý route đặt tên bắt đầu bằng `on` kèm việc (ví dụ: `onListDevices`), đặt trong `src/routes/` và khai báo trong bảng `routes` của `src/server.js`.
- Tái sử dụng `normalizeCode`, `compareCode`, `sameName` từ `src/lib/text.js` để chuẩn hóa mã, xếp mã hoặc so tên người thay vì viết hàm mới.
- Trả phản hồi bằng `reply` (`{ "ok": true, "data": ... }`) và trả lỗi bằng `replyError` (`{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`.

## Không được làm
- Không sửa tay hoặc để code ghi vào `data/devices.json`: đây là dữ liệu gốc dùng chung (test dùng bản sao tạm).
- Không sửa `scripts/check_names.js` để cho qua lỗi: sai tên thì sửa lại mã nguồn cho đúng quy ước.
- Không cài thêm gói npm (`npm install`) ngoài thư viện chuẩn của Node.
- Không tự viết lại các hàm đã có trong `src/lib/text.js` (như `normalizeCode`, `compareCode`) hay đặt tên tệp, route theo dạng camelCase (như `deviceStore.js`).
- Không tự ý chạy `git commit` hoặc sửa các tệp ngoài phạm vi yêu cầu: giữ diff sạch để kiểm tra trước khi commit.
