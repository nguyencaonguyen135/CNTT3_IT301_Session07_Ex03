# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Input | Output hợp lệ | Bẫy và kết quả |
|---|---|---|---|
| 1 — Xem danh sách | Không có | Mỗi đơn: số thứ tự, mã, trạng thái, tiền; cuối cùng tổng số đơn. | Danh sách rỗng: `Chưa có đơn nào.` |
| 2 — Nhận đơn | Mã `PC` + 4 chữ số, số tiền | Thêm đơn mới trạng thái `MOI`; tiền hiển thị có dấu chấm phân cách hàng nghìn và `đ`. | Mã sai: `Mã đơn phải có dạng PC và 4 chữ số`; số tiền không nguyên dương: `Số tiền phải là số nguyên dương`. |
| 3 — Hủy đơn | Mã đơn | Chuyển tất cả đơn đang `MOI` có mã đó thành `HUY`; báo số đơn hủy. | Không có đơn đang chờ (không tồn tại hoặc đã hủy): `Không có đơn <MÃ> đang chờ`. |
| 4.1 — Bỏ đơn hủy | Chọn `1` trong menu dọn | Báo số đơn bị bỏ và số còn lại; các đơn `MOI` giữ nguyên thứ tự. | Không có đơn hủy thì bỏ 0 đơn. |
| 4.2 — Gộp đơn trùng | Chọn `2` trong menu dọn | Với mỗi nhóm đơn cùng mã liền nhau, giữ lại đơn đầu tiên. | Mã lặp nhưng bị ngăn cách bởi mã khác thì không gộp. Danh sách rỗng/1 đơn không lỗi. |
| 4.3 — Đảo thứ tự | Chọn `3` trong menu dọn | Đảo tại chỗ, đơn mới nhất lên đầu. | Danh sách rỗng/1 đơn vẫn hợp lệ. |
| 5 — Thoát | Không có | In lời chào và kết thúc. | Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`; menu phụ sai: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Tạo bản sao danh sách mẫu và in menu chính.
2. Xử lý lựa chọn xem, nhận đơn, hủy đơn, dọn danh sách hoặc thoát; sau dữ liệu sai thì báo lỗi và tiếp tục vòng lặp.
3. Với nhận đơn, chuẩn hóa mã và xác thực cả mã lẫn số tiền trước khi thêm để dữ liệu lỗi không làm đổi danh sách.
4. Các thao tác dọn sửa danh sách hiện có tại chỗ; không tạo danh sách kết quả mới. Chỉ `drop_cancelled` và `merge_duplicates` cắt phần đuôi một lần sau lượt dồn.

## 3. Chạy tay compact

`compact` duyệt trái sang phải. Nếu gặp `MOI` ở vị trí khác chỉ số ghi, hoán đổi hai phần tử: hai phép gán vào list. Nếu đã ở đúng vị trí thì không cần gán. Hai đơn `HUY` kết thúc ở đuôi danh sách.

| Chỉ số đọc (0-based) | Chỉ số ghi trước bước | Thao tác | Danh sách mã sau bước | Gán tích lũy |
|---:|---:|---|---|---:|
| 0 | 0 | Giữ `PC1001` tại chỗ | `PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006` | 0 |
| 1 | 1 | Đơn `PC1002` là `HUY`, bỏ qua | Không đổi | 0 |
| 2 | 1 | Đổi `PC1003` với `PC1002` | `PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006` | 2 |
| 3 | 2 | Đổi `PC1003` với `PC1002` | `PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006` | 4 |
| 4 | 3 | Đơn `PC1004` là `HUY`, bỏ qua | Không đổi | 4 |
| 5 | 3 | Đổi `PC1005` với `PC1002` | `PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006` | 6 |
| 6 | 4 | Đổi `PC1005` với `PC1004` | `PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006` | 8 |
| 7 | 5 | Đổi `PC1005` với `PC1002` | `PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006` | 10 |
| 8 | 6 | Đổi `PC1006` với `PC1004` | `PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004` | 12 |


## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch trong ví dụ 9 đơn | Big-O |
|---|---:|---|
| Gọi `remove` cho từng đơn hủy | Xóa vị trí 1 dịch 7 phần tử, sau đó xóa vị trí 3 của danh sách còn lại dịch 4 phần tử: tổng 11 lần dịch. | Xấu nhất `O(n²)` khi có nhiều đơn hủy vì mỗi lần xóa dịch phần đuôi. |
| Dồn tại chỗ | Dồn 7 đơn `MOI` sang trái; 6 đơn cần ghi sang vị trí khác trong ví dụ. Cắt bỏ đuôi một lần. | `O(n)` cho lượt duyệt và `O(n)` tối đa cho xóa phần đuôi; tổng `O(n)`. |

`del orders[write_index:]` được gọi đúng một lần sau khi dồn, không lặp xóa từng phần tử. List chỉ cần cắt phần đuôi liên tục; tổng thời gian vẫn tuyến tính, không tạo chuỗi xóa lặp gây `O(n²)`.
