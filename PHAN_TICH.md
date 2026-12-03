# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity` (`int` dương $\ge 1$). | Khởi tạo hàng chờ vòng tròn rỗng có `_data` gồm `capacity` ô `None`. | Nếu `type(capacity) is not int` hoặc `capacity < 1` (ví dụ `0`, `-3`, `2.5`, `"3"`, `True`): ném `ValueError("Sức chứa phải là số nguyên dương")`. |
| `enqueue(code)` | `code` (mã đơn bất kỳ, thường là `str` hoặc `int`). | Ghi `code` vào ô cuối hàng và trả về `True`. | **Bẫy 1 (Hàng đầy):** trả về `False` và giữ nguyên hàng.<br>**Bẫy 2 (Trống đầu mảng):** tận dụng các ô trống ở đầu `_data` bằng phép chia lấy dư, trả về `True`. |
| `dequeue()` | Không có. | Trả về mã đơn đứng đầu (`code`) và gán ô đó thành `None`. | **Bẫy 1 (Hàng rỗng):** trả về `None`.<br>**Bẫy 3 (Hàng 1 chỗ) & Bẫy 4 (Không giữ tham chiếu thừa):** sau khi lấy hết đơn, mọi ô trong `_data` đều trở về `None`. |
| `peek()`, `size()`, `is_full()`, `to_list()` | Không có. | - `peek()`: trả về đơn đứng đầu (không xóa).<br>- `size()`: số đơn đang chờ (`int`).<br>- `is_full()`: `True` nếu đầy, `False` nếu chưa đầy.<br>- `to_list()`: `list` các đơn theo đúng thứ tự từ đầu tới cuối hàng. | - Khi hàng rỗng: `peek()` trả `None`, `size()` trả `0`, `is_full()` trả `False`, `to_list()` trả `[]`.<br>- Khi hàng quay vòng (`_front > 0`): `to_list()` vẫn duyệt đúng từ đầu tới cuối hàng mà không làm thay đổi `_data`. |

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

Để thêm và lấy đơn trong $O(1)$ mà không dồn phần tử, ngoài mảng cố định `_data` và `_capacity`, lớp `KitchenQueue` cần lưu thêm **2 biến trạng thái**:
1. **`_front` (`int`, khởi tạo `0`):** Chỉ số ô đang chứa đơn đứng đầu hàng (đơn sẽ được nấu tiếp theo).
2. **`_size` (`int`, khởi tạo `0`):** Số lượng đơn hiện đang nằm trong hàng chờ (từ `0` đến `_capacity`). Từ `_front` và `_size`, ta luôn xác định được vị trí ghi đơn mới mà không cần biến `_rear` riêng, đồng thời phân biệt rạch ròi trạng thái **rỗng** (`_size == 0`) với **đầy** (`_size == _capacity`).

**Mô phỏng vùng lưu trữ 3 ô qua từng bước của Bẫy 2:**

| Bước | _data | Đầu hàng (`_front`) | Số đơn (`_size`) |
|---|---|---|---|
| Khởi tạo `KitchenQueue(3)` | `[None, None, None]` | `0` | `0` |
| `enqueue("A")`, `enqueue("B")`, `enqueue("C")` | `['A', 'B', 'C']` | `0` | `3` |
| `dequeue()` (lấy `"A"`) | `[None, 'B', 'C']` | `1` | `2` |
| `dequeue()` (lấy `"B"`) | `[None, None, 'C']` | `2` | `1` |
| `enqueue("D")` (ghi vào `(2 + 1) % 3 = 0`) | `['D', None, 'C']` | `2` | `2` |
| `enqueue("E")` (ghi vào `(2 + 2) % 3 = 1`) | `['D', 'E', 'C']` | `2` | `3` |

Khi gọi `to_list()` ở trạng thái cuối, chương trình đọc lần lượt các chỉ số `(2 + 0) % 3 = 2` (`'C'`), `(2 + 1) % 3 = 0` (`'D'`), `(2 + 2) % 3 = 1` (`'E'`), cho kết quả đúng thứ tự `['C', 'D', 'E']`.

## 3. Công thức ô ghi và ô đầu hàng

* **Công thức tính ô ghi đơn mới trong `enqueue(code)`:**
  $$\text{rear} = (\text{\_front} + \text{\_size}) \bmod \text{\_capacity}$$
* **Công thức cập nhật ô đầu hàng sau khi lấy trong `dequeue()`:**
  $$\text{\_front}_{\text{mới}} = (\text{\_front}_{\text{cũ}} + 1) \bmod \text{\_capacity}$$
* **Giải thích cơ chế "quay về đầu vùng":**
  Phép chia lấy dư `% _capacity` ánh xạ mọi chỉ số tăng vượt quá biên phải (`_capacity - 1`) quay vòng trở lại chỉ số `0, 1, 2, ...` ở đầu mảng. Ví dụ với `_capacity = 3`, khi `_front = 2` và `_size = 1`, tổng `_front + _size = 3`; phép toán `3 % 3` cho kết quả `0`, giúp đơn mới được ghi thẳng vào ô trống đầu tiên ở đầu vùng lưu trữ thay vì tràn chỉ số `IndexError`.
* **Mở rộng nâng cao — Khi cần tự nới rộng vùng nhớ (như mảng động) mà `_front > 0`:**
  Nếu sau này bếp được cấp thêm bộ nhớ và nhân đôi `new_capacity = _capacity * 2`, ta **không được** chép nguyên xi `_data` sang nửa đầu mảng mới vì thứ tự vòng tròn sẽ bị đứt đoạn (đơn mới nằm trước đơn cũ). Thay vào đó, ta phải **duỗi thẳng (unroll)** hàng chờ theo đúng thứ tự FIFO sang vùng nhớ mới `new_data` bắt đầu từ chỉ số `0`:
  * Với mỗi `i` từ `0` đến `_size - 1`: gán `new_data[i] = _data[(_front + i) % _capacity]`.
  * Sau khi chép xong, đặt lại `_data = new_data`, `_capacity = new_capacity`, và **`_front = 0`**.

## 4. So với list và pop(0)

* **Bản cũ dùng `list` và `pop(0)`:**
  * Mỗi lần gọi `pop(0)` khi hàng đang chứa $k$ đơn, Python phải dịch chuyển toàn bộ $k - 1$ tham chiếu phía sau sang trái 1 ô ($O(k)$).
  * Trong kịch bản vận hành 200.000 đơn với hàng chờ duy trì 40–50 đơn (lấy 199.960 đơn khi hàng luôn có 41 đơn, sau đó lấy nốt 40 đơn cuối), tổng số lượt dịch chuyển tham chiếu lên tới:
    $$199.960 \times 40 + \sum_{k=1}^{39} k = 7.998.400 + 780 = \mathbf{7.999.180}\text{ lượt dịch}$$
  * Khi hàng đầy 50 đơn liên tục, 200.000 lượt lấy tốn gần $200.000 \times 49 = \mathbf{9.800.000}$ lượt dịch chuyển bộ nhớ.
* **Bản mới dùng hàng chờ vòng tròn (`KitchenQueue`):**
  * Chỉ cập nhật chỉ số `_front = (_front + 1) % _capacity`, thực hiện đúng **0 lượt dịch chuyển tham chiếu** bất kể kích thước hàng chờ là 50 hay 50.000 đơn.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `KitchenQueue(0)`, `KitchenQueue(-3)`, `KitchenQueue(2.5)`, `KitchenQueue("3")` | Ném `ValueError("Sức chứa phải là số nguyên dương")` | Ném `ValueError("Sức chứa phải là số nguyên dương")` (Đạt) |
| **Bẫy 1 (Đầy & rỗng):** `q = KitchenQueue(2)`; thêm `"A"`, `"B"`, `"C"`; lấy 3 lần | Thêm: `[True, True, False]`; lấy: `['A', 'B', None]`; `peek()` trả `None` | Thêm: `[True, True, False]`; lấy: `['A', 'B', None]`; `peek()` trả `None` (Đạt) |
| **Bẫy 2 (Quay vòng):** `q = KitchenQueue(3)`; thêm `"A","B","C"`; lấy 2 lần; thêm `"D","E"` | `to_list() == ['C', 'D', 'E']`, `is_full() == True`, lấy hết ra `['C', 'D', 'E']` | `to_list() == ['C', 'D', 'E']`, `is_full() == True`, lấy hết ra `['C', 'D', 'E']` (Đạt) |
| **Bẫy 3 (Hàng 1 chỗ):** `q = KitchenQueue(1)`; lặp 5 lần thêm `k`, thử thêm `99`, lấy ra | Mỗi vòng trả `(True, False, k)` và cuối cùng `size() == 0` | Mỗi vòng trả `(True, False, k)` và cuối cùng `size() == 0` (Đạt) |
| **Bẫy 4 (Xóa tham chiếu thừa):** `q = KitchenQueue(3)`; `enqueue("A")`; `dequeue()` | `q._data == [None, None, None]` | `q._data == [None, None, None]` (Đạt) |
| **Bẫy 5 (Hiệu năng 200.000 đơn):** `q = KitchenQueue(50)`, thêm 200.000 đơn, giữ tối đa 40 đơn | Chạy xong `< 1s`, còn `40` đơn `['GF199960' .. 'GF199999']`, đầu hàng `'GF199960'` | Chạy xong trong `~0.08s`, còn `40` đơn, đầu hàng `'GF199960'` (Đạt) |

## 6. Độ phức tạp

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `enqueue(code)` | $O(1)$ | $O(1)$ (ghi trực tiếp vào vùng `_data` cấp sẵn) |
| `dequeue()` | $O(1)$ | $O(1)$ (chỉ đổi con trỏ `_front` và gán `None`) |
| `peek()` | $O(1)$ | $O(1)$ (đọc trực tiếp `_data[_front]`) |
| `size()` | $O(1)$ | $O(1)$ (trả về thuộc tính `_size`) |
| `is_full()` | $O(1)$ | $O(1)$ (so sánh `_size == _capacity`) |
| `to_list()` | $O(n)$ với $n = \text{size}() \le \text{capacity}$ | $O(n)$ (tạo danh sách mới chứa $n$ mã đơn trả ra ngoài) |
| **Toàn bộ cấu trúc `KitchenQueue`** | — | **$O(\text{capacity})$** (mảng cố định `_data` gồm đúng `capacity` ô) |