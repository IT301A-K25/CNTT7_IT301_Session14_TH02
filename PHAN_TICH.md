# Phân tích và thiết kế: bán hàng Phúc Long

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem thực đơn | Lựa chọn `"1"` (`str`) | Danh sách các món theo thứ tự thực đơn: `<MÃ> \| <Tên> \| <Giá>đ` | Không có bẫy riêng |
| 2. Bán món | `code_text` (`str`), `qty_text` (`str`) | `Đã bán <Tên món>. Trong ca: <Tổng số ly> ly` | - Mã chữ thường / có khoảng trắng (`" td02 "`): chuẩn hóa thành `"TD02"`, xử lý bình thường.<br>- Mã không tồn tại (`"XX99"`): `Lỗi: Không có món XX99`.<br>- Số ly sai (`0`, `21`, `-1`, `2.5`, rỗng, chữ): `Lỗi: Số ly phải từ 1 đến 20`, không đổi `sales`. |
| 3. Thống kê ca | Lựa chọn `"3"` (`str`) | Mỗi món đã bán một dòng `<Tên>: <Số ly> ly, <Thành tiền>đ` (theo thứ tự thực đơn), cuối cùng là `Tổng doanh thu: <Tổng>đ` | - Ca chưa bán món nào (`sales` rỗng): chỉ in `Tổng doanh thu: 0đ`. |
| 4. Món bán chạy nhất | Lựa chọn `"4"` (`str`) | `Bán chạy nhất: <Tên món 1>, <Tên món 2>, ... (<Số ly> ly)` | - Ca chưa bán món nào: `Lỗi: Ca này chưa bán món nào`.<br>- Nhiều món bằng nhau: liệt kê tất cả theo thứ tự thực đơn. |
| 5. Thoát | Lựa chọn `"5"` (`str`) | `Đã chốt ca. Tạm biệt!` và kết thúc chương trình | Nhập lựa chọn ngoài `1`–`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại menu. |

## 2. Luồng chương trình

1. Khởi tạo `menu = make_menu()` (dict `mã -> (tên, giá)`) và `sales = {}` (dict `mã -> tổng số ly`).
2. Lặp vô hạn:
   - In menu chính (`show_menu()`).
   - Đọc lựa chọn `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"`: duyệt `menu` và in từng món.
   - Nếu `choice == "2"`: đọc `code_text`, `qty_text`; gọi `sell(menu, sales, code_text, qty_text)`. Nếu thành công in kết quả; nếu bắt `ValueError`, in `Lỗi: <thông báo>`.
   - Nếu `choice == "3"`: gọi `shift_report(menu, sales)` và in từng dòng.
   - Nếu `choice == "4"`: gọi `best_sellers(menu, sales)`. Nếu thành công in các món bán chạy nhất; nếu bắt `ValueError`, in `Lỗi: <thông báo>`.
   - Nếu `choice == "5"`: in `Đã chốt ca. Tạm biệt!` và thoát vòng lặp (`break`).
   - Trường hợp khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Dict sales sau từng lần bán

Theo kịch bản màn hình mẫu (và kiểm tra):

| Lần bán | `sales` sau lần bán |
|---|---|
| Ban đầu (chưa bán) | `{}` |
| Bán `td02`, số ly `3` | `{"TD02": 3}` |
| Bán `XX99`, số ly `1` (lỗi: không có món) | `{"TD02": 3}` (không đổi) |
| Bán `CF03`, số ly `25` (lỗi: số ly > 20) | `{"TD02": 3}` (không đổi) |
| Bán `CF03`, số ly `3` | `{"TD02": 3, "CF03": 3}` |
| Bán `TD02`, số ly `1` | `{"TD02": 4, "CF03": 3}` |

## 4. So sánh list các lần bán và dict đếm

Giả sử thực đơn có $M$ món (hằng số nhỏ, $M = 5$) và trong ca có $N$ lần bán ($N$ có thể lên tới $100.000$):

- **Cách cũ (lưu mỗi lần bán vào `list`, cuối ca đếm lại bằng vòng lặp lồng nhau):**
  - Mỗi lần bán: $O(1)$ (chỉ `append` vào `list`), nhưng tốn bộ nhớ $O(N)$ và không chuẩn hóa mã món ngay.
  - Thống kê cuối ca: Với mỗi món trong thực đơn ($M$ món), duyệt toàn bộ danh sách $N$ lần bán để đếm $\rightarrow$ $O(M \cdot N)$ (hoặc nếu dùng vòng lặp lồng nhau trên `list` độ dài $N$ thì lên tới $O(N^2)$). Khi $N = 100.000$, rất chậm.
- **Cách mới (đếm ngay bằng `dict` `sales`):**
  - Mỗi lần bán (`sell`): tra cứu `code in menu` và cập nhật `sales[code]` mất $O(1)$ trung bình, không duyệt `menu` hay danh sách bán. Với $100.000$ lần bán, tổng thời gian là $O(N)$, chạy dưới 2 giây.
  - Thống kê cuối ca (`shift_report`, `best_sellers`): chỉ duyệt qua $M$ món trong `menu` và tra cứu `sales` trong $O(1)$ $\rightarrow$ độ phức tạp $O(M)$, hoàn toàn độc lập với số lần bán $N$.
