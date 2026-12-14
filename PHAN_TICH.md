# Phân tích và thiết kế: mẫu in Sapo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các mẫu in | Không nhập | Danh sách đánh số `1. <mẫu>` | Không có |
| 2. Thêm mẫu in | Mẫu (chuỗi) | `Đã thêm mẫu 4.` | Mẫu trống hoặc quá 200 ký tự: `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự`; mẫu sai ngoặc: `Lỗi: <lỗi đầu tiên>`, ví dụ `Lỗi: Vị trí 6: dấu '{' chưa được đóng` |
| 3. Kiểm tra một mẫu | Cách kiểm tra (chuỗi "1" hoặc "2"), mẫu (chuỗi) | Cách 1: `Hợp lệ`; cách 2: `Hợp lệ` | Sai: cách 1 in `Không hợp lệ`, cách 2 in lỗi đầu tiên (Bẫy 1: `([)]` lỗi vị trí 3; Bẫy 3: `a)(` lỗi vị trí 2; Bẫy 4: `{[(` lỗi vị trí 3); `"{" "}"` vẫn hợp lệ (Bẫy 2); cách kiểm tra sai: `Lựa chọn không hợp lệ.` |
| 4. Thoát | Không nhập | `Đã lưu các mẫu in. Tạm biệt!` | Không có |
| Menu chính | Lựa chọn (chuỗi) | Chạy chức năng rồi in lại menu | Khác 1–4: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Tạo list mẫu từ `make_templates()`.
2. Lặp: in menu, đọc lựa chọn, thực hiện chức năng, in kết quả hoặc `Lỗi: ...`, rồi quay về menu; chọn 4 thì thoát.

Mã giả `check_template`:

```
tạo ngăn xếp rỗng; không ở trong nháy kép
với mỗi ký tự (vị trí từ 1):
    nếu là nháy kép: đổi trạng thái trong/ngoài nháy, nhớ vị trí
    nếu đang trong nháy kép: bỏ qua
    nếu là ngoặc mở: đẩy (ngoặc, vị trí) vào ngăn xếp
    nếu là ngoặc đóng:
        ngăn xếp rỗng -> báo "không có dấu mở"
        đỉnh không cùng loại -> báo "không khớp"
        ngược lại lấy đỉnh ra
hết chuỗi: còn nháy kép mở -> báo nháy kép; còn ngoặc mở -> báo ngoặc ở đỉnh; không thì hợp lệ
```

## 3. Chạy tay check_template

| Mẫu | Ký tự (vị trí) | Ngăn xếp (đáy -> đỉnh) | Kết luận |
|---|---|---|---|
| `Giảm (10%]` | `(` (6) | [(, 6] | |
| | `]` (10) | [(, 6] | Đỉnh là `(` không khớp `]`: `Vị trí 10: dấu ']' không khớp với '(' ở vị trí 6` |
| `([)]` | `(` (1) | [(, 1] | |
| | `[` (2) | [(, 1], [[, 2] | |
| | `)` (3) | [(, 1], [[, 2] | Đỉnh là `[` không khớp `)`: `Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2` |

## 4. Big-O, bộ nhớ

- Chỉ đếm số ngoặc là không đủ vì không biết thứ tự: `([)]` có đủ số ngoặc mở và đóng nhưng sai (ngoặc đóng phải khớp với ngoặc mở gần nhất chưa đóng), và cũng không cho biết vị trí lỗi.
- Thời gian O(n) theo độ dài mẫu (một lượt, push/pop O(1)).
- Bộ nhớ ngăn xếp nhiều nhất khi mẫu toàn ngoặc mở (ví dụ `{{{{...`), lúc đó O(n).