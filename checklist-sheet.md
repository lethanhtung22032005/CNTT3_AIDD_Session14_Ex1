# Bài 1: Đọc diff PR 1 theo checklist năm mục

- Họ tên: Lê Thanh Tùng
- Lớp: CNTT3

**Trong thư mục này:** `pr-1-description.md` (việc tiệm nhờ, lời giao, lời báo của agent), `pr-1.diff` (diff của PR 1), `pr-1-files/` (ba tệp của PR 1 bản đầy đủ, mở trong trình soạn thảo để xem số dòng), `AGENTS.md` (quy ước của dự án), `main-files/src/utils/` (hàm tiện ích có sẵn trên `main`), `check-sheet.js` (công cụ kiểm hình thức phiếu).

## Phần A. Checklist năm mục

Cột "Kết luận" ghi đúng `Đạt` hoặc `Có góp ý`.
Dòng `Có góp ý`: cột "File:dòng" ghi dạng `src/routes/customers.js:24` (số dòng trong `pr-1-files/`); cột "Điều bị trái" chép câu của `AGENTS.md` hoặc của lời giao mà PR làm trái; cột "Sai gì" viết một câu.
Dòng `Đạt`: cột "Sai gì" ghi một câu vì sao đạt (ví dụ "chỉ thêm đúng route được giao"); hai cột giữa để `-`.

| Mục | Kết luận | File:dòng | Điều bị trái | Sai gì |
|---|---|---|---|---|
| Phạm vi | Đạt | - | - | Chỉ thêm route `GET /customers` được giao kèm hàm xử lý và một tệp test mới; `handleGetCustomer` và các route cũ giữ nguyên. |
| Xử lý lỗi | Có góp ý | `src/routes/customers.js:28` | không nuốt lỗi: không để `catch` rỗng, không đổi lỗi thành mảng rỗng hay `null` | `catch` trả 200 kèm `[]` khi truy vấn hỏng và không ghi log, nên quầy tưởng chưa có khách này và tạo khách trùng; nên bỏ `try/catch` để `src/server.js` ghi log và trả 500. |
| Bảo mật | Có góp ý | `src/routes/customers.js:24` | không nối chuỗi người gõ vào câu SQL | `q` và `phone` được nối thẳng vào câu SQL nên gõ `zzz' OR 1=1 -- ` là lấy được cả danh sách khách; phải dùng `LIKE ?` và truyền `%q%` qua tham số của `.all()`. |
| Trùng lặp | Có góp ý | `src/routes/customers.js:13` | trước khi viết hàm mới, tìm trong `src/utils/` xem đã có chưa | `normalizePhoneNumber` viết lại việc bỏ dấu cách, dấu chấm, dấu gạch mà `normalizePhone` trong `src/utils/phone.js` đã làm, lại thiếu phần đổi `+84` thành `0`. |
| Quy ước | Có góp ý | `src/routes/customers.js:21` | Số điện thoại chuẩn hóa bằng `normalizePhone()` | Dòng này chuẩn hóa bằng hàm tự viết nên số đọc kiểu `+84` không ra khách; nên gọi `normalizePhone(q)`, khi nó trả `null` (gõ vài số) thì mới tìm theo phần số đã gõ. |

## Phần B. Câu nào trong lời báo của agent cần kiểm

Chọn hai câu trong mục "Lời báo của agent" của `pr-1-description.md` mà em chưa tin. Mỗi câu ghi lệnh em sẽ chạy để kiểm (trong dấu backtick, ví dụ `node scripts/try-api.js GET "/customers?q=Lan"`) và điều em đoán sẽ thấy. Bài này không bắt chạy lệnh.

| Câu trong lời báo | Lệnh sẽ chạy để kiểm | Em đoán sẽ thấy |
|---|---|---|
| Tìm theo tên hoặc số điện thoại, có chuẩn hóa số điện thoại (bỏ dấu cách, dấu chấm, dấu gạch). | `node scripts/try-api.js GET "/customers?q=%2B84900000101"` (`%2B` là dấu `+` trong URL) | Trả 200 và `[]` dù có khách số 0900000101, vì hàm mới không đổi `+84` thành `0`. |
| Xử lý lỗi đầy đủ: thiếu q trả 400 MISSING_QUERY, lỗi truy vấn không làm sập máy chủ. | `node scripts/try-api.js GET "/customers?q=O'Neil"` | Trả 200 và `[]`, không có dòng log lỗi nào: dấu nháy làm hỏng câu SQL nhưng `catch` giấu lỗi đi, đáng lẽ tìm bình thường nếu dùng tham số `?`. |

## Phần C. Kết luận

- Ready to merge (Yes / No / With fixes): With fixes
- Lý do (một câu): Đúng phạm vi được giao nhưng trước khi merge phải sửa lỗ hổng SQL injection, `catch` nuốt lỗi và thay hàm tự viết bằng `normalizePhone()` để tìm được số `+84`; 12 test xanh không chạm tới ba chỗ này.

## Tự kiểm trước khi nộp

- [x] Chạy `node check-sheet.js checklist-sheet.md`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mỗi dòng `Có góp ý` chỉ đúng một dòng mã, mở `pr-1-files/` thấy đúng chỗ đó.
- [x] Cột "Điều bị trái" là câu có thật trong `AGENTS.md` hoặc lời giao, không phải ý của em.
- [x] Còn mục `Bảo mật` là `Có góp ý` thì kết luận không thể là `Yes`.
