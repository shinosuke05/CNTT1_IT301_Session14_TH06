# Phân tích và thiết kế: giỏ hàng Hasaki

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem giỏ | Không có | SRM0101 x2, TONER22 x1 (hoặc danh sách hiện tại của giỏ) | Giỏ trống: Giỏ hàng đang trống. |
| 2. Thêm sản phẩm (add_item) | text: str ("SKU xSỐ") | Giỏ có <SKU> x<SỐ_MỚI>. (giữ vị trí cũ nếu trùng, không phân biệt hoa/thường) | - Sai dạng (thiếu x, SKU < 4 hoặc > 10 ký tự, có ký tự lạ, số lượng 0/51/thập phân/rỗng): Lỗi: Dòng sản phẩm sai dạng: <dòng><br>- Tổng vượt 50: Lỗi: Mỗi sản phẩm tối đa 50 cái: <SKU> |
| 3. Bỏ sản phẩm (remove_item) | sku_text: str | Đã bỏ <SỐ_LƯỢNG> sản phẩm. | - Không có trong giỏ: Lỗi: Giỏ không có <SKU> |
| 4. Dán nhiều dòng (merge_lines) | pasted: str (các dòng cách nhau ;) | Đã gộp <SỐ_DÒNG> dòng. Giỏ có <SỐ_SP> sản phẩm. | - Có bất kỳ dòng nào sai dạng hoặc vượt 50 (kể cả sau khi cộng dồn): báo đúng lỗi dòng đó và giỏ không thay đổi |
| 5. Đo bộ nhớ (memory_report) | Không có (SIZES = (1000, 10000, 100000)) | Bảng n \| list (byte) \| set (byte) \| dict (byte) | Không có |
| 6. Thoát | choice == "6" | Đã lưu giỏ hàng. Tạm biệt! | Nhập menu chính khác 1–6: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6. |

## 2. Luồng chương trình
1. Khởi tạo giỏ hàng ban đầu cart = {"SRM0101": 2, "TONER22": 1}.
2. Lặp vô hạn: gọi show_menu(), đọc lựa chọn choice.
3. Rẽ nhánh theo choice:
   - "1": duyệt cart.items() in các cặp SKU xSỐ cách nhau bởi , .
   - "2": đọc chuỗi sản phẩm, gọi add_item(cart, text) trong try/except ValueError.
   - "3": đọc mã SKU cần bỏ, gọi remove_item(cart, sku_text) trong try/except ValueError.
   - "4": đọc chuỗi nhiều dòng, gọi merge_lines(cart, pasted) trong try/except ValueError (hàm kiểm tra toàn bộ cú pháp và giới hạn 50 trước khi cập nhật cart).
   - "5": gọi memory_report(SIZES) và in bảng so sánh sys.getsizeof.
   - "6": in thông báo lưu giỏ hàng và break thoát.
   - Khác: in thông báo lựa chọn không hợp lệ.

## 3. Số đo bộ nhớ trên máy của bạn

| n | list (byte) | set (byte) | dict (byte) |
|---|---|---|---|
| 1000 | 8856 | 32984 | 26032 |
| 10000 | 85176 | 524504 | 207616 |
| 100000 | 800984 | 4194520 | 3844864 |

## 4. Dict so với list các cặp
- dict vừa gộp trùng $O(1)$ vừa giữ thứ tự thêm: Từ Python 3.7 trở đi, dict lưu trữ theo cấu trúc bảng băm kết hợp mảng chỉ mục đặc, nên vừa đảm bảo giữ nguyên thứ tự chèn khóa lần đầu, vừa cho phép tra cứu/cập nhật khóa (khi cộng dồn số lượng) trong thời gian trung bình $O(1)$.
- So với list các cặp [SKU, số lượng]: Mỗi lần thêm sản phẩm mới phải duyệt tuần tự tối đa $n$ phần tử để tìm xem SKU đã tồn tại chưa → chi phí mỗi lần thêm là $O(n)$. Với giỏ sỉ $m$ dòng trên $n$ sản phẩm, tổng chi phí là $O(m \times n)$ (rất chậm), trong khi dùng dict chỉ tốn $O(m)$ trung bình.

## 5. Đánh đổi bộ nhớ và tốc độ
Việc đổi bộ nhớ lấy tốc độ trong bài toán này là hoàn toàn đáng:
- Ngay cả ở mức rất lớn n = 100.000 sản phẩm khác nhau, dict chỉ tốn thêm khoảng ~3 MB so với list (~3,84 MB so với ~0,80 MB) — con số cực kỳ nhỏ so với dung lượng RAM hiện đại (vài GB).
- Đổi lại, 100.000 lần thêm sản phẩm hoàn thành trong chưa đầy 2 giây thay vì tốn hàng chục giây hoặc phút nếu dùng list.