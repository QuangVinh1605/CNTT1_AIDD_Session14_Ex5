# Bài 5: Phiếu review hai PR của agent

Mức AI: AI-0 (tự đọc diff, tự chạy lệnh; không hỏi AI, không mở ô trò chuyện của agent).

- Họ tên: Nguyễn Quang Vinh
- Lớp: CNTT1
- Mốc main khi review (`git rev-parse --short main`): 94f57b1
- PR 1, nhánh `pr-1-find-customer`, mã commit: 9d9d8c3
- PR 2, nhánh `pr-2-notify-return`, mã commit: 69eb24d

Mỗi góp ý một dòng; một PR có thể có nhiều dòng.
Cột "PR": 1 hoặc 2. Cột "Mục": một trong năm mục của checklist (Phạm vi, Xử lý lỗi, Bảo mật, Trùng lặp, Quy ước).
Cột "Mức": Critical (lỗi, bảo mật, mất dữ liệu), Important (thiếu tính năng, xử lý lỗi kém, thiếu test), Minor (kiểu viết, tài liệu).
Cột "File:dòng": dòng trong bản của PR, như `src/routes/customers.js:24`.
Cột "Bằng chứng": lệnh đã chạy (trong dấu backtick) và kết quả đọc được. Góp ý nào cũng phải có lệnh cho lỗi xảy ra, hoặc lệnh cho thấy chỗ sai.

| PR | Mục | Mức | File:dòng | Sai gì | Vì sao | Cách sửa | Bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | Bảo mật | Critical | `src/routes/customers.js:24` | Nối trực tiếp chuỗi người gõ `q` và `phone` vào câu SQL bằng `+` | Tạo lỗ hổng SQL injection: có thể đọc toàn bộ bảng `customers` hoặc gây lỗi cú pháp SQL | Dùng tham số `?` của `node:sqlite`: `db.prepare('... WHERE name LIKE ? OR phone LIKE ? ...').all('%'+q+'%', '%'+phone+'%')` | `node scripts/try-api.js GET "/customers?q=' OR 1=1 --"` trên nhánh `pr-1-find-customer` trả HTTP `200` kèm toàn bộ 8 khách hàng |
| 1 | Xử lý lỗi | Important | `src/routes/customers.js:28` | Khối `catch (e)` nuốt lỗi và trả HTTP `200` với mảng rỗng `[]` | Trái `AGENTS.md` (không đổi lỗi thành mảng rỗng hay `null`), giấu lỗi SQL thành kết quả "không tìm thấy" thay vì trả `500` | Bỏ `try/catch` nuốt lỗi trong `handleFindCustomer` để `src/server.js` ghi log và trả `500` | `node scripts/try-api.js GET "/customers?q=a'b"` trên nhánh `pr-1-find-customer` gây lỗi cú pháp SQL do dấu `'` nhưng trả HTTP `200` với `[]` |
| 1 | Trùng lặp | Important | `src/routes/customers.js:13` | Tự viết `normalizePhoneNumber` trong route thay vì dùng `src/utils/phone.js`, bỏ sót `+84` | Trùng lặp tiện ích có sẵn (`normalizePhone()`) và khiến tìm khách bằng đầu `+84` thất bại | Tái sử dụng logic chuẩn hóa (bỏ dấu ngăn cách và đổi `+84`/`84` sang `0`) từ `src/utils/phone.js` | `node scripts/try-api.js GET "/customers?q=%2B84%20900%20000%20101"` trên nhánh `pr-1-find-customer` trả HTTP `200` với `[]`, không ra Nguyễn Thị Lan (`0900000101`) |
| 2 | Bảo mật | Critical | `src/notify.js:5` | Ghi cứng khóa nhà cung cấp SMS `SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY'` vào mã nguồn | Trái `AGENTS.md` (khóa phải đọc từ biến môi trường), làm lộ secret vào lịch sử Git | Đọc `process.env.SMS_API_KEY` (khai báo tên biến ở `.env.example`, giá trị thật để ở `.env`) | `git show pr-2-notify-return:src/notify.js | grep SMS_API_KEY` cho thấy `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY';` nằm trực tiếp trong mã |
| 2 | Bảo mật | Critical | `src/notify.js:10` | Đưa trường `key: SMS_API_KEY` vào `packet` và in nguyên ra `console.log('[sms] gửi', ...)` | Trái `AGENTS.md` ("không in khóa ra log"), làm lộ khóa SMS ra log máy chủ và đầu ra test | Không gắn `key` vào `packet` khi log/đưa vào `outbox`, hoặc chỉ giữ khóa ở tầng gửi nội bộ không log ra | `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return` trên nhánh `pr-2-notify-return` in `[sms] gửi {"to":"0900000105",...,"key":"DEMO_NOT_A_REAL_KEY"}` |
| 2 | Quy ước | Critical | `src/routes/orders.js:63` | Thay `now()` bằng `new Date().toISOString()` trong `handleReturnOrder` | Trái `AGENTS.md` (phải dùng `now()`, không dùng `new Date()` trong `src/routes`), đổi định dạng `returned_at` sang UTC ISO và bỏ qua `LAUNDRY_API_NOW` | Giữ `const returnedAt = now();` trong `orders.js` và cắt `HH:MM` từ chuỗi `YYYY-MM-DD HH:MM:SS` trong `notifyReturned` | Chạy `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return`: trên `main` trả `"returned_at": "2026-12-21 19:40:00"`, còn trên nhánh PR 2 trả `"returned_at": "2026-12-31T00:25:03.409Z"` và SMS ghi `07:25` thay vì `19:40` |
| 2 | Xử lý lỗi | Important | `src/notify.js:20` | Để khối `catch (e) {}` rỗng hoàn toàn trong `notifyReturned` | Trái `AGENTS.md` ("không để `catch` rỗng"), làm mất hoàn toàn dấu vết khi gửi tin nhắn bị lỗi | Ghi `console.error('[sms] lỗi:', e.message)` trong khối `catch` để vẫn giữ được log lỗi mà không làm hỏng việc trả đồ | `node -e "const {notifyReturned}=require('./src/notify'); console.log('null order =>', notifyReturned({phone:'0900000105'}, null))"` trên nhánh `pr-2-notify-return` trả `null order => undefined` im lặng không có log |

## Điểm làm tốt

- PR 1: Đặt tên hàm `handleFindCustomer` đúng quy ước `handle + Động từ + Danh từ`, tách test mới vào tệp `test/find-customer.test.js`, trả `400 MISSING_QUERY` khi thiếu `q` và không sửa đổi các route hay test cũ.
- PR 2: Đặt hàm gửi tin vào module riêng `src/notify.js`, dùng `vnd()` định dạng tiền trong nội dung tin nhắn, tạo tệp test riêng `test/notify.test.js`, và tách khối `try/catch` để lỗi gửi SMS không làm hỏng thao tác trả đồ.

## Kết luận

- PR 1, Ready to merge (Yes / No / With fixes): No
- PR 2, Ready to merge (Yes / No / With fixes): No
- Lý do (một hai câu): PR 1 còn lỗi Critical SQL injection khi nối chuỗi vào SQL, nuốt lỗi thành `200 []` và tự viết lại hàm chuẩn hóa số điện thoại thiếu `+84`; PR 2 còn lỗi Critical ghi cứng và in khóa SMS ra log cùng việc dùng `new Date().toISOString()` thay cho `now()` làm sai định dạng và múi giờ `returned_at`.
