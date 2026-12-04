# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 6 + 3 - 1 // 3 | 2 |
| 7 | 7 + 3 - 1 // 3 | 3 |
| 0 | 0 + 3 - 1 // 3 | 0 |

Công thức làm tròn lên: 
Ta có: số trang đúng = (số đơn + size - 1)/size

## 2. start của trang 1 và công thức đúng
Với page = 1 ta có start = 1 * 3 = 3  
lúc này newest_first[3 : 6] = ['DH004', 'DH003', 'DH002'] do trước đơ newest_first đã được sắp xếp ngược lại nên với page này đang là dữ liệu chưa phải mới nhất mà đó là của page 2

Công thức đúng: start = (page - 1)*size
## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra
Với page = 0 , size = 3 => Theo công thức ban đầu ta có 
start = page * size = 0 * 3 = 0
=> newest_first[0:3] là từ DH007 - DH005

Điều kiện cần kiêm tra là số lượng size hoặc list 

## 4. Bộ nhớ phụ của orders[::-1]
Với [::-1] thì tạo ra một bản danh sách được đảo ngược so với danh sách ban đầu 
Với danh sách ban đầu là 50.000 phần tử thì khi đảo ngược lại sẽ có ra 50.000 phần từ => Bộ nhớ phụ của get_page là O(50.000) => O(n) còn phải phụ thuộc vào lượng phần tử ban đầu

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2
Vị trí đơn mới nhất của trang page = tổng số dữ liệu - 1 - start
Với danh sách ban đầu có 7 phần tử ta có
= 7 - 1 - 3 = 3

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n + size) | O(n) |
| Sau khi sửa | O(size) | O(size) |