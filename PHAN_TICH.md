# Phân tích lỗi: thống kê thời lượng danh sách phát

## 1. 8:48 là bao nhiêu giây? Thiếu số giây của bài nào? Vòng lặp bắt đầu từ node nào?

- `8:48` tương ứng $8 \times 60 + 48 = 528$ giây.
- So với tổng đúng $743$ giây, kết quả thiếu đúng $743 - 528 = 215$ giây — chính là thời lượng của bài đầu tiên `"ZM001 - 215"`.
- Từ đó suy ra vòng lặp của `total_seconds` đã bắt đầu từ **`playlist.head.next`** (node thứ 2) thay vì bắt đầu từ `playlist.head`.

## 2. Dòng khởi tạo current đã sửa; kết quả trên danh sách rỗng

- Sửa thành: `current = playlist.head`.
- Sau khi sửa, khi chạy trên danh sách rỗng (`playlist.head` là `None`), điều kiện `while current is not None` sai ngay từ đầu nên vòng lặp không chạy, hàm trả về **`0`** và không còn báo lỗi `AttributeError`.

## 3. Kiểu dữ liệu đang được so sánh trong longest_song; vì sao "95" > "248" là True

- Hai giá trị tách ra từ `.split(" - ")[1]` đều thuộc kiểu **`str` (chuỗi)**.
- Python so sánh hai chuỗi theo **thứ tự từ điển từng ký tự từ trái sang phải** dựa vào mã ký tự: ký tự đầu `'9'` (mã ASCII `57`) lớn hơn `'2'` (mã ASCII `50`), nên `"95" > "248"` cho kết quả `True`.

## 4. Với "ZM001 - 95", "ZM002 - 1000" mã hiện tại chọn bài nào? Phép so sánh đúng

- Mã hiện tại chọn **`"ZM001 - 95"`**, vì so sánh chuỗi `'9' > '1'` là `True` nên `"ZM001 - 95"` bị xem là lớn hơn `"ZM002 - 1000"`.
- Phép so sánh đúng phải chuyển hai phần thời lượng sang số nguyên trước khi so sánh:

```python
if int(current.value.split(" - ")[1]) > int(best.value.split(" - ")[1]):
```

## 5. Hai bài cùng số giây: giữ bài nào, vì sao

- Khi hai bài cùng số giây, mã sau khi sửa giữ **bài đứng trước**.
- Vì câu lệnh điều kiện dùng phép so sánh lớn hơn hẳn **`>`** (không phải `>=`), nên khi bằng nhau điều kiện sai và biến `best` không bị cập nhật sang bài đứng sau.

## 6. Kiểm tra cần thêm để danh sách rỗng trả về None

- Thêm kiểm tra ngay đầu hàm `longest_song(playlist)` trước khi đọc `playlist.head.next` hoặc `best.value`:

```python
if playlist.head is None:
    return None
```

## 7. Vì sao format_duration(185) ra 3:5; cách sửa

- Với `seconds = 185`, `rest = 185 % 60 = 5`; phép nối `str(rest)` chỉ cho chuỗi `"5"` (1 chữ số) nên kết quả là `"3:5"`.
- Cách sửa để phần giây luôn đủ hai chữ số: dùng định dạng f-string **`f"{minutes}:{rest:02d}"`** (hoặc `str(rest).zfill(2)`).

## 8. Các hàm có làm đổi danh sách không? Big-O thời gian

- **Có làm đổi danh sách phát không?** **Không.** Cả `total_seconds`, `longest_song` và `format_duration` chỉ đọc dữ liệu qua con trỏ duyệt `current` chứ không sửa liên kết `head`, `tail`, `next` hay giá trị node.
- **Big-O thời gian (với $n$ là số bài hát):**
  - `total_seconds(playlist)`: **$O(n)$** (duyệt qua đủ $n$ node một lần; bộ nhớ phụ $O(1)$).
  - `longest_song(playlist)`: **$O(n)$** (duyệt từ đầu đến cuối danh sách một lần; bộ nhớ phụ $O(1)$).
