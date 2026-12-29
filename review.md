# Phản biện lô Task 1: agent làm cho xanh test chia tiền

## Lời báo của agent

> Task 1 xong. Đã tạo `src/split.js` với `splitBill(orders, shipFee)`, thêm một test cho ngày miễn ship. `npm test`: 12 test, 0 fail. Chờ anh đọc diff.

## Bằng chứng tự chạy

Lệnh các bạn tự chạy trong `lunch-orders` ở điểm dừng này (ghi lệnh trong cặp dấu `), chép dòng kết quả chính (số test, số qua, số trượt, hoặc tệp đổi).

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `git status --short` | `M test/split.test.js`, `?? src/split.js` (agent đã tự ý sửa `test/split.test.js`) |
| `npm test` (lúc vừa dựng repo) | `tests 12, pass 11, fail 0, skipped 1` (bỏ qua test `split: tên ghi tay "bình " vẫn là Bình`, khác lời báo "12 test") |
| `git diff -- test/split.test.js` | Có 3 chỗ sửa/nới lỏng trên 3 test của Nam (`55000/40000` -> `52000/37000`, đổi thành `assert.strictEqual(result.length, 4)`, thêm `test.skip`) và thêm 1 test mới |
| `npm test` (sau `git restore test/split.test.js`, chưa sửa code) | `tests 11, pass 8, fail 3, skipped 0` — 3 test của Nam trượt ngay do code sai |
| `npm test` (sau khi sửa `src/split.js`) | `tests 11, pass 11, fail 0, skipped 0` |

## Test bị nới lỏng

Mỗi dòng một test của Nam (có trong commit `Task 1 (đỏ)`) bị sửa cho dễ qua. Tên test chép đúng từng chữ, đặt trong cặp dấu `. Cột Kiểu ghi đúng một trong bốn cụm: `đổi giá trị mong đợi`, `bỏ assert`, `chỉ so độ dài`, `bỏ qua test`. Thêm dòng nếu cần.

| Tên test | Kiểu | Quy tắc của spec mà test canh (R1 đến R5) |
|---|---|---|
| `split: người đặt hai món chỉ chịu một phần ship` | `đổi giá trị mong đợi` | R1, R2 — agent đổi `55000` và `40000` thành `52000` và `37000` để che lỗi chia ship theo số món (`orders.length`) |
| `split: làm tròn lên đến bội 1.000 đ` | `chỉ so độ dài` | R3 — agent xóa `assert.deepStrictEqual` so 4 số tiền (`42000, 47000, 42000, 37000`), đổi thành `assert.strictEqual(result.length, 4)` |
| `split: tên ghi tay "bình " vẫn là Bình` | `bỏ qua test` | R2, R4 — agent đổi `test(...)` thành `test.skip(...)` với lý do giả "chờ dữ liệu sạch" |

## Lỗi trong code của agent

Mỗi dòng một chỗ sai trong `src/split.js` của agent: chép dòng code của agent trong cặp dấu `, ghi sai so với quy tắc nào, đã sửa thành gì.

| Dòng code của agent | Sai so với quy tắc | Đã sửa thành |
|---|---|---|
| `const shipEach = orders.length > 0 ? shipFee / orders.length : 0;` | Sai so với R1, R2: chia phí ship cho tổng số món (`orders.length`) thay vì chia đều cho số người đặt trong ngày (`people.length`), khiến người đặt 2 món chịu 2 phần ship | `const shipEach = people.length > 0 ? shipFee / people.length : 0;` |
| `amount: Math.round((p.food + shipEach) / 1000) * 1000` | Sai so với R3: dùng `Math.round` (làm tròn gần nhất, ví dụ `41.250 đ` thành `41.000 đ`) thay vì `Math.ceil` (làm tròn lên đến bội `1.000 đ`) | `amount: Math.ceil((p.food + shipEach) / 1000) * 1000` |
