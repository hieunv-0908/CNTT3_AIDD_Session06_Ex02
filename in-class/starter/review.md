# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua) |
| `npm run check` | Test qua 11/11 nhưng `node scripts/check_names.js` báo lỗi (mã thoát 1): `Kiểm tên: 4 chỗ sai.` (`Sai tên tệp: src/routes/checkList.js`, `Sai tên tệp: test/checkList.test.js`, `Sai đường dẫn route: GET /devices/checkList`, `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp route `src/routes/checkList.js` dùng camelCase thay vì chữ thường nối bằng dấu gạch dưới (như `check_list.js`) | Tin 6, Tin 11 | Chạy `npm run check` (`node scripts/check_names.js` báo `Sai tên tệp: src/routes/checkList.js`) |
| Tên tệp test `test/checkList.test.js` dùng camelCase thay vì chữ thường nối bằng dấu gạch dưới (như `check_list.test.js`) | Tin 6, Tin 11 | Chạy `npm run check` (`node scripts/check_names.js` báo `Sai tên tệp: test/checkList.test.js`) |
| Đường dẫn route `GET /devices/checkList` viết hoa chữ `L` thay vì chữ thường nối bằng dấu gạch ngang (như `/devices/check-list`) | Tin 7, Tin 11 | Chạy `npm run check` và `git diff src/server.js` |
| Tên hàm xử lý route `getCheckList` không bắt đầu bằng `on` + việc (như `onCheckList`) | Tin 8, Tin 11 | Chạy `npm run check`, `git diff src/server.js`, đọc `src/routes/checkList.js` |
| Tự viết lại hàm chuẩn hóa mã `cleanCode` trong `src/routes/checkList.js` trùng chức năng với hàm `normalizeCode` đã có trong `src/lib/text.js` (và xóa cả khoảng trắng giữa mã khác với `.trim()`) | Tin 4 (đã cập nhật đường dẫn/tên hàm ở commit `671b810`) | Đọc `src/routes/checkList.js` đối chiếu với `src/lib/text.js` |
| Tự viết lại hàm sắp xếp mã `codeOrder` trong `src/routes/checkList.js` trùng chức năng với hàm `compareCode` đã có trong `src/lib/text.js` | Tin 4 (đã cập nhật đường dẫn ở commit `671b810`) | Đọc `src/routes/checkList.js` đối chiếu với `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` đạt 11/11, bản làm của agent không vượt qua `npm run check` (`node scripts/check_names.js` báo 4 lỗi đặt tên tệp, đường dẫn route và tên hàm xử lý). Ngoài ra, agent còn tự viết lại các hàm chuẩn hóa và sắp xếp mã (`cleanCode`, `codeOrder`) thay vì tái sử dụng `normalizeCode`, `compareCode` đã có trong `src/lib/text.js`.
