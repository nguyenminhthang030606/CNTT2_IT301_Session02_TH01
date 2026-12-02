# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input  Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không có | In từng đơn: STT. mã | người nhận | quận | tiềnđ. Cuối cùng in Tổng: số đơn đơn, thu hộ tổng tiền | Danh sách rỗng: in Tổng: 0 đơn, thu hộ 0đ |
| 2 | Mã (str), người nhận (str), quận (str), tiền thu hộ (int >= 0) | Chuẩn hóa mã , thêm cuối list và in: Đã thêm đơn mã. Hiện có n đơn. | Mã trống trùng , người nhận quận trống, tiền âm số thựcchữ: báo ValueError, in thông báo, giữ nguyên list |
| 3 | Mã đơn (str) | Chuẩn hóa mã, in: Tìm thấy: thông tin đơn . | Gõ chữ thườngdư dấu cách vẫn tìm ra. Không có: in Không tìm thấy đơn mã  |
| 4 | Tên quận (str) | Đếm không phân biệt hoa thường, in: Quận tên có k đơn. | Không có đơn nào: in Quận tên có 0 đơn. |
| Menu | Chọn (str: "1"–"5") | Chạy chức năng 1–4 rồi lặp lại. Chọn 5: in Đã lưu ca làm việc. Tạm biệt và thoát | Nhập sai (abc, 7, 2.5, trống): in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và hỏi lại |

## 2. Luồng chương trình

1. Gọi make_orders() để khởi tạo bản sao danh sách 5 đơn mẫu.
2. Lặp vô hạn (while True):
    In menu và nhận lựa chọn từ người dùng 
   Chọn 1: Duyệt list, in từng đơn kèm STT, tính và in tổng số đơn + tổng thu hộ.
   Chọn 2: Nhập 4 thông tin - gọi add_order() trong try...except ValueError. Hợp lệ thì in xác nhận; lỗi thì in thông báo
   Chọn 3: Nhập mã - tìm tuyến tính - in đơn tìm thấy hoặc báo không thấy, kèm số lần so sánh.
   Chọn 4: Nhập quận - đếm số đơn khớp tên quận  - in kết quả.
   Chọn 5: In lời chào tạm biệt và break để thoát.
   Khác: In thông báo không hợp lệ và quay lại đầu vòng lặp.

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu (Tốt nhất) | 1 | 1 |
| Mã ở cuối (Xấu nhất) | 5 | n |
| Mã không có (Xấu nhất) | 5 | n |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem danh sách & tổng thu hộ | O(n) | Duyệt qua toàn bộ n đơn để in và cộng dồn tiền. |
| 2. Thêm đơn mới | O(n) | append tốn O(1) nhưng phải duyệt tối đa n đơn để kiểm tra trùng mã. |
| 3. Tra cứu đơn theo mã | O(n) | Tìm kiếm tuyến tính, trường hợp xấu nhất duyệt hết n đơn. |
| 4. Đếm đơn theo quận | O(n) | Duyệt qua tất cả n đơn để so sánh tên quận và đếm. |