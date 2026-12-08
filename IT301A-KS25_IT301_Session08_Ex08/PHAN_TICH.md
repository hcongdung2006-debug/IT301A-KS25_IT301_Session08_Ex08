# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

* Sau `play_first()`, `current` trỏ tới node **`ZM001`**.
* Sau `next_song()`, `current` trỏ tới node **`ZM002`**.
* Trong mã hiện tại, `prev_song()` bị sao chép nguyên từ `next_song()` nên lại dời `current` theo liên kết **`self.current.next`** (tiến về phía sau), nhảy sang node **`ZM003`** thay vì lùi về `ZM001`.

## 2. Dòng lệnh cần sửa trong prev_song

* Đổi `self.current = self.current.next` thành **`self.current = self.current.prev`**.
* Đồng thời thêm kiểm tra `self.current is None` và `self.current.prev is None` trước khi dời con trỏ.

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

* Ở lần bấm `prev_song()` thứ hai trong mã hiện tại, `current` đang đứng ở node cuối **`ZM003`** (có `ZM003.next` là `None`).
* Sau lệnh gán `self.current = self.current.next`, giá trị của `self.current` trở thành **`None`**.
* Khi chạy tiếp đến dòng `return "Đang phát: " + self.current.value`, Python thực hiện truy cập thuộc tính `.value` trên đối tượng `None` nên báo lỗi: `AttributeError: 'NoneType' object has no attribute 'value'`.

## 4. Vì sao phải kiểm tra biên trước khi dời current?

* Sau khi lỗi xảy ra, `self.current` đã bị ghi đè thành `None`, nên trình phát **không còn biết bài đang phát là bài nào nữa** (mất dấu node `ZM003`).
* Do đó, bắt buộc phải kiểm tra điều kiện biên **trước** khi dời `current`. Nếu đã ở đầu hoặc cuối danh sách thì giữ nguyên `self.current` tại bài hiện tại và trả về thông báo tương ứng, tuyệt đối không dời sang `None`.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

(Khi `self.current is not None`):
* **Đang ở bài cuối:** `self.current.next is None`
* **Đang ở bài đầu:** `self.current.prev is None`

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

* Với trình phát mới mở (`new_player = Player()`), `self.current` có giá trị là **`None`**.
* Trong mã hiện tại, `new_player.next_song()` thực thi dòng `self.current = self.current.next` (dòng 35) và lập tức báo lỗi **`AttributeError: 'NoneType' object has no attribute 'next'`** do truy cập `.next` trên `None`.

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

* **Mã hiện tại:** Gán `self.current = self.head` (tức `None`), rồi dòng tiếp theo cố đọc `self.current.value` nên gây ra lỗi `AttributeError: 'NoneType' object has no attribute 'value'`.
* **Cách sửa:** Kiểm tra danh sách rỗng trước khi gán `self.current`:
  ```python
  if self.head is None:
      return "Danh sách phát đang trống."
  self.current = self.head
  return "Đang phát: " + self.current.value
  ```

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

* **Với danh sách liên kết đôi:** Mỗi lần bấm nút "Bài tiếp theo" (`current.next`) hay "Bài trước" (`current.prev`) chỉ cần **1 bước** (độ phức tạp **$O(1)$**), bất kể danh sách có 3 bài hay 3.000 bài.
* **Nếu dùng danh sách liên kết đơn:** Vì node chỉ có liên kết một chiều `next` mà không có `prev`, khi bấm "Bài trước" phải duyệt lại từ `head` để tìm node đứng ngay trước `current` $\rightarrow$ tốn tối đa **$n - 1$ bước** (khoảng **3.000 bước** với 3.000 bài, độ phức tạp **$O(n)$**).

## Bảng trạng thái (sau khi sửa)

| Thao tác | current trước | current sau | Thông báo trả về |
|---|---|---|---|
| `play_first()` | `None` | `ZM001` | `Đang phát: ZM001` |
| `next_song()` | `ZM001` | `ZM002` | `Đang phát: ZM002` |
| `prev_song()` | `ZM002` | `ZM001` | `Đang phát: ZM001` |
| `prev_song()` | `ZM001` | `ZM001` | `Đã ở bài đầu, không thể lùi.` |
| `next_song()` ở `ZM003` | `ZM003` | `ZM003` | `Đã ở bài cuối, không thể chuyển tiếp.` |
