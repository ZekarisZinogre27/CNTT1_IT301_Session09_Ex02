# Phân tích lỗi: kiểm tra dấu ngoặc trong mẫu tin nhắn

## 1. matches của mã hiện tại; viết lại

Chỉ kiểm tra "một dấu mở, một dấu đóng", không kiểm tra cùng loại, nên `(` ghép `]` vẫn đúng.

return (open_ch, close_ch) in (("(", ")"), ("[", "]"), ("{", "}"))

## 2. Chạy tay mẫu thiếu dấu đóng

| Ký tự | Ngăn xếp sau ký tự |
|---|---|
| `(` | `(` |
| `{` | `( {` |
| `}` | `(` |

## 3. Chạy tay mẫu đóng thừa; cách sửa

Mẫu: `Hoàn tiền) cho đơn {ma_don}`. Gặp `)` khi ngăn xếp rỗng, `pop()` báo `IndexError`.
 
Sửa: trước khi pop, thêm if not stack: return False.

## 4. Ba kiểu sai và ba dòng xử lý

| Kiểu sai | Dòng xử lý |
|---|---|
| Lệch cặp | if not matches(top, ch): return False |
| Đóng thừa | if not stack: return False |
| Mở thừa | return not stack |

## 5. Số lần push, pop; Big-O

Mẫu hợp lệ có k cặp ngoặc: k lần push, k lần pop. Thời gian O(n), bộ nhớ O(n), với n là độ dài mẫu.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chào {ten}, đơn [{ma_don}] đã giao (dự kiến {ngay}). | True | True |
| Mã {ma_giam] giảm 10% | False | False |
| Đơn (dự kiến {ngay} | False | False |
| Hoàn tiền) cho đơn {ma_don} | False | False |
| Không có ngoặc | True | True |
