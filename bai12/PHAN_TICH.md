# Phân tích và thiết kế: hàng chờ giao theo giờ hẹn

## 1. Input / Output

| **Hàm** | **Đầu vào (kiểu dữ liệu)** | **Trả về khi hợp lệ** | **Trả về trong các bẫy** |
|---|---|---|---|
| `add(queue, time, code)` | `queue`: list tuple `(str, str)`; `time`: str; `code`: str | Chèn đơn đúng vị trí, trả về chỉ số `int` vừa chèn. | Nếu đơn đã tồn tại đúng cả giờ và mã, không chèn và trả về `"Đơn đã có trong hàng chờ: GH203"`. |
| `cancel(queue, time, code)` | `queue`: list tuple `(str, str)`; `time`: str; `code`: str | Xóa đúng đơn `(time, code)` và trả về `True`. | Nếu không tìm thấy đúng tuple, queue rỗng, hủy lần hai hoặc sai giờ thì trả về `False`. |
| `pop_due(queue, now)` | `queue`: list tuple `(str, str)`; `now`: str | Lấy và trả về list mã đơn có giờ hẹn nhỏ hơn `now`, đồng thời xóa chúng khỏi queue. | Nếu `now` sớm hơn mọi đơn thì trả `[]`; nếu đúng giờ hẹn thì giữ lại đơn đó; nếu muộn hơn mọi đơn thì lấy hết. |

**Quy ước:** Hàng chờ luôn được sắp xếp tăng dần theo tuple `(giờ hẹn, mã đơn)`. Các chuỗi giờ có định dạng `HH:MM`.

## 2. Vị trí chèn và vị trí tìm thấy trong cancel

Hàm `bisect_left(queue, order)` trả về vị trí mà tuple `order` cần được chèn vào để duy trì thứ tự tăng dần. Tuy nhiên, vị trí này không đảm bảo phần tử cần tìm thực sự tồn tại.

Vì vậy, sau khi tìm được vị trí `i`, phải kiểm tra:

```python
if i < len(queue) and queue[i] == (time, code):
```

- `i < len(queue)`: đảm bảo vị trí không vượt quá chỉ số cuối của list.
- `queue[i] == (time, code)`: đảm bảo cả giờ hẹn và mã đơn đều chính xác.

Nếu không kiểm tra, chương trình có thể xóa nhầm một đơn khác nằm ngay sau vị trí chèn.

**Chạy tay `cancel(queue, "10:00", "GH209")`:**

Giả sử hàng chờ đang có:

```python
[
    ("09:00", "GH203"),
    ("10:15", "GH209")
]
```

Các bước thực hiện:

1. Tạo tuple cần tìm: `("10:00", "GH209")`.
2. Gọi `bisect_left(queue, ("10:00", "GH209"))`, kết quả `i = 1`.
3. Kiểm tra `i < len(queue)`: đúng.
4. Kiểm tra `queue[1] == ("10:00", "GH209")`: sai vì `queue[1]` là `("10:15", "GH209")`.
5. Không xóa phần tử nào và trả về `False`.

Kết luận: Đơn `GH209` lúc `10:15` vẫn được giữ nguyên, không bị xóa nhầm.

## 3. Mẹo `(now,)`

Trong Python, tuple ngắn hơn sẽ nhỏ hơn tuple dài hơn nếu các phần tử trước đó giống nhau.

Ví dụ:

```python
("09:00",) < ("09:00", "GH203")
("09:00",) < ("09:00", "GH205")
```

Với hàng chờ:

```python
[
    ("08:30", "GH201"),
    ("09:00", "GH203"),
    ("09:00", "GH205"),
    ("10:15", "GH209")
]
```

**Trường hợp 1:**

```python
bisect_left(queue, ("09:00",))
```

Kết quả: `1`.

Vì tuple `("09:00",)` nhỏ hơn mọi tuple có giờ `09:00`, vị trí trả về là vị trí đầu tiên của nhóm đơn lúc 09:00. Có đúng một đơn trước 09:00.

**Trường hợp 2:**

```python
bisect_left(queue, ("09:00", ""))
```

Kết quả: `1` với dữ liệu mã đơn thông thường không rỗng.

Tuy nhiên, `("09:00",)` tốt hơn vì không cần giả định về giá trị mã đơn nhỏ nhất. Nó tận dụng trực tiếp quy tắc so sánh tuple của Python.

Do đó, `pop_due` sử dụng:

```python
i = bisect_left(queue, (now,))
```

Để xác định chính xác số đơn có giờ hẹn nhỏ hơn `now`.

## 4. Thiết kế từng hàm và lưu đồ add

### 4.1. Hàm add(queue, time, code)

- B1: Tạo tuple `order = (time, code)`.
- B2: Sử dụng `bisect_left(queue, order)` để tìm vị trí chèn `i`.
- B3: Kiểm tra `i < len(queue)` và `queue[i] == order`.
- B4: Nếu đã tồn tại, trả về thông báo đơn đã có, không thay đổi queue.
- B5: Nếu chưa tồn tại, sử dụng `queue.insert(i, order)` để chèn đơn.
- B6: Trả về vị trí `i`.

**Lưu đồ add:**

```mermaid
flowchart TD
    A([Bắt đầu]) --> B[Tạo tuple order]
    B --> C[Tìm vị trí i bằng bisect_left]
    C --> D{Đơn đã tồn tại?}
    D -- Có --> E[Trả thông báo đơn đã có]
    D -- Không --> F[Chèn đơn tại vị trí i]
    F --> G[Trả về vị trí i]
    E --> H([Kết thúc])
    G --> H
```

### 4.2. Hàm cancel(queue, time, code)

- B1: Tạo tuple `order = (time, code)`.
- B2: Sử dụng `bisect_left(queue, order)` tìm vị trí `i`.
- B3: Kiểm tra `i < len(queue)` và `queue[i] == order`.
- B4: Nếu đúng, sử dụng `del queue[i]` để xóa đơn và trả về `True`.
- B5: Nếu sai, không thay đổi queue và trả về `False`.

### 4.3. Hàm pop_due(queue, now)

- B1: Sử dụng `bisect_left(queue, (now,))` tìm vị trí `i`.
- B2: Lấy các đơn từ đầu queue đến trước vị trí `i` bằng `queue[:i]`.
- B3: Tạo danh sách mã đơn theo đúng thứ tự.
- B4: Xóa các đơn đã đến hạn bằng `del queue[:i]`.
- B5: Trả về danh sách mã đơn.

## 5. Bộ dữ liệu thử

| **Đầu vào** | **Kết quả mong đợi** | **Kết quả chạy thật** |
|---|---|---|
| Thêm lần lượt GH205 lúc 09:00, GH201 lúc 08:30, GH203 lúc 09:00, GH209 lúc 10:15 | Queue tăng dần: GH201, GH203, GH205, GH209. Các vị trí trả về lần lượt: 0, 0, 1, 3. | Khớp kết quả mong đợi. |
| Thêm lại GH203 lúc 09:00 | Trả thông báo `Đơn đã có trong hàng chờ: GH203`, queue không đổi. | Khớp kết quả mong đợi. |
| Hủy GH205 lúc 09:00 hai lần liên tiếp | Lần đầu trả `True`, lần hai trả `False`. | Khớp kết quả mong đợi. |
| Hủy GH209 lúc 10:00 trong khi đơn thực tế hẹn lúc 10:15 | Trả `False`, GH209 lúc 10:15 vẫn còn. | Khớp kết quả mong đợi. |
| Lấy đơn đến hạn lúc 09:00 | Trả `['GH201']`; đơn lúc 09:00 vẫn ở lại. | Khớp kết quả mong đợi. |
| Lấy đơn khi `now = "07:00"` và đơn sớm nhất lúc 08:30 | Trả `[]`, queue không đổi. | Khớp kết quả mong đợi. |
| Lấy đơn khi `now = "23:59"` và tất cả đơn đều trước giờ này | Trả toàn bộ mã đơn theo thứ tự, queue trở thành `[]`. | Khớp kết quả mong đợi. |
| Hủy một đơn trên queue rỗng | Trả `False`, queue vẫn rỗng. | Khớp kết quả mong đợi. |

**Kết luận kiểm thử:** Các trường hợp trên bao phủ đủ 5 bẫy dữ liệu của đề bài: cùng giờ hẹn, thêm trùng, hủy không tồn tại hoặc sai giờ, biên `pop_due` và dữ liệu lớn. Trường hợp dữ liệu lớn cần chạy benchmark riêng để xác nhận thời gian thực tế dưới 2 giây.

## 6. Độ phức tạp

Gọi `n` là số đơn trong hàng chờ.

| **Thao tác** | **Thuật toán** | **Độ phức tạp** |
|---|---|---|
| Tìm vị trí | `bisect_left()` | `O(log n)` |
| Chèn đơn | `list.insert(i, order)` | `O(n)` |
| Xóa đơn | `del queue[i]` | `O(n)` |
| Lấy đơn đến hạn | Tìm vị trí, sao chép và xóa đoạn đầu | `O(n)` tổng thể |

**So sánh với cách cũ:**

- Cách cũ sử dụng `append()` để thêm đơn, sau đó gọi `sort()` để sắp xếp lại toàn bộ danh sách. Chi phí sắp xếp thường là `O(n log n)` cho mỗi lần thêm.
- Cách mới sử dụng `bisect_left()` để tìm vị trí trong `O(log n)`, sau đó `insert()` để chèn trong `O(n)`.
- Cách mới không cần sắp xếp lại toàn bộ danh sách sau mỗi thao tác và duy trì thứ tự tăng dần ngay sau khi thêm hoặc hủy đơn.

**Kết luận:** Sử dụng `bisect_left` giúp tìm kiếm vị trí hiệu quả hơn so với duyệt tuần tự. Mặc dù chèn và xóa trên list vẫn có độ phức tạp `O(n)` do phải dịch chuyển các phần tử phía sau, giải pháp mới vẫn giảm chi phí so với việc sắp xếp lại toàn bộ hàng chờ sau mỗi lần thêm đơn.