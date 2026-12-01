# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | Chuỗi thời điểm | Số nguyên giờ từ 0 đến 23 | Xóa khoảng trắng rồi trả `None` nếu sai định dạng hoặc giờ/phút ngoài khoảng |
| `count_by_hour(times)` | Danh sách chuỗi thời điểm | Bộ `(list 24 số đếm, số dòng lỗi)` | Bỏ qua chuỗi lỗi và tăng số dòng lỗi |
| `peak_hour_message(times)` | Danh sách chuỗi thời điểm | Chuỗi thông báo giờ có nhiều đơn nhất | Bằng nhau chọn giờ sớm hơn; không có đơn hợp lệ thì báo chưa có đơn |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Mỗi đơn chỉ cần đóng góp vào đúng một trong 24 giờ. Sau khi đếm, các ô giữ đủ thông tin để tìm giờ cao điểm; không cần giữ từng đơn.

| Giờ | Số đơn |
|---|---|
| 09 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

## 3. Các bước kiểm tra trong parse_hour

1. Xóa khoảng trắng hai đầu.
2. Kiểm tra chuỗi có đúng 5 ký tự và ký tự thứ ba là `:`.
3. Kiểm tra bốn vị trí còn lại đều là chữ số `0` đến `9`.
4. Chuyển phần giờ và phút sang số nguyên.
5. Kiểm tra giờ không quá 23, phút không quá 59; sai thì trả `None`, đúng thì trả giờ.

Kiểm tra độ dài và dấu phân cách trước để xác nhận đúng cấu trúc, tránh đọc sai vị trí hoặc chuyển chuỗi không đúng dạng bằng `int()`.

## 4. Mã giả của peak_hour_message

- Gọi `count_by_hour(times)` để lấy 24 số đếm và số dòng lỗi.
- Nếu số đếm lớn nhất bằng 0, trả thông báo chưa có đơn hợp lệ.
- Đặt `peak_hour = 0`; duyệt các giờ từ 1 đến 23.
- Chỉ đổi `peak_hour` khi số đếm hiện tại **lớn hơn** số đếm của giờ đang chọn. Dùng `>` (không dùng `>=`) nên khi bằng nhau giữ giờ sớm hơn.
- Trả thông báo với giờ được định dạng hai chữ số, số đơn và số dòng lỗi.

## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` | O(n) | O(1) — 24 ô cố định |
| `peak_hour_message` | O(n) | O(1) — 24 ô cố định |

So với cách lưu tất cả các giờ rồi sắp xếp:

Đếm 24 ô mất O(n) thời gian và O(1) bộ nhớ phụ; lưu rồi sắp xếp mất O(n log n) thời gian và O(n) bộ nhớ.

## 6. Thêm khung giờ vắng nhất

Duyệt 24 ô đếm, chỉ xét giờ có ít nhất một đơn và chọn ô có số đếm nhỏ nhất. Thời gian duyệt vẫn O(1) vì luôn có 24 ô; tổng thời gian xử lý danh sách vẫn O(n), bộ nhớ phụ vẫn O(1).
