# Phân tích và thiết kế: chế độ "Phát ngược"

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về | Danh sách gốc sau khi gọi | Trong các bẫy |
|---|---|---|---|---|
| `reversed_copy(playlist)` | `playlist`: đối tượng `Playlist` (danh sách liên kết đơn có `head`, `tail`, `size`) | Một `Playlist` **mới** chứa các mã bài theo thứ tự ngược lại, `head`, `tail`, `size` đầy đủ | Giữ nguyên hoàn toàn: đúng các đối tượng `Node` cũ, đúng thứ tự cũ, `head`/`tail`/`size` không đổi | **Bẫy 1:** tạo toàn bộ `Node` mới, không dùng chung node với bản gốc nên thêm bài ở danh sách này không ảnh hưởng danh sách kia.<br>**Bẫy 3:** `tail` của bản sao được gán đúng là node đầu tiên được tạo (mang giá trị của `head` cũ) và có `next = None`.<br>**Bẫy 4:** danh sách rỗng trả về `Playlist` rỗng (`head = None`, `tail = None`, `size = 0`); danh sách 1 bài trả về `Playlist` mới có 1 `Node` mới với `head = tail` và `tail.next = None`.<br>**Bẫy 5:** bản sao không sửa `next` trên danh sách gốc nên không làm mất phần sau; đảo 2 lần liên tiếp ra đúng thứ tự ban đầu. |
| `reverse_in_place(playlist)` | `playlist`: đối tượng `Playlist` (danh sách liên kết đơn có `head`, `tail`, `size`) | `None` (không trả về giá trị) | Bị thay đổi trực tiếp: thứ tự các bài bị đảo ngược, chỉ thay đổi `next` của các node cũ cùng `head` và `tail` của `playlist` (`size` giữ nguyên) | **Bẫy 2:** không cấp phát thêm `Node` nào (`0` node mới), tái sử dụng chính các `Node` ban đầu.<br>**Bẫy 3:** lưu lại `old_head` trước khi đảo để sau vòng lặp gán `playlist.tail = old_head` (và node này đã có `next = None` từ bước đầu tiên), nên `add_last` sau đó nối đúng vào cuối.<br>**Bẫy 4:** danh sách rỗng giữ `head = None`, `tail = None`, `size = 0`; danh sách 1 bài giữ `head = tail` là node duy nhất, `next = None`.<br>**Bẫy 5:** lưu `next_node = current_node.next` trước khi gán `current_node.next = previous_node` nên không mất phần đuôi danh sách; đảo 2 lần liên tiếp khôi phục nguyên trạng. |

## 2. Giải pháp 1: Tạo danh sách mới bằng cách duyệt và chèn vào đầu (`add_first`)

**Ý tưởng:**
Duyệt danh sách gốc một lượt từ `head` đến `tail`. Với mỗi node đi qua, tạo một `Node` mới mang cùng `value` rồi chèn vào đầu danh sách kết quả mới. Vì phần tử đi qua trước bị đẩy dần về sau và phần tử đi qua sau nằm ở đầu, danh sách mới tự động có thứ tự ngược lại mà không làm thay đổi danh sách gốc.

**Hình minh họa (trên ví dụ `ZM001 -> ZM002 -> ZM003 -> ZM004 -> None`):**

```text
Ban đầu (gốc):  head -> [ZM001] -> [ZM002] -> [ZM003] -> [ZM004] -> None  (tail = ZM004)
Danh sách mới:  head = None, tail = None

Bước 1 (đọc ZM001): tạo node mới [ZM001*], chèn đầu:
  mới:  head -> [ZM001*] -> None  (tail = ZM001*)

Bước 2 (đọc ZM002): tạo node mới [ZM002*], chèn đầu:
  mới:  head -> [ZM002*] -> [ZM001*] -> None  (tail = ZM001*)

Bước 3 (đọc ZM003): tạo node mới [ZM003*], chèn đầu:
  mới:  head -> [ZM003*] -> [ZM002*] -> [ZM001*] -> None  (tail = ZM001*)

Bước 4 (đọc ZM004): tạo node mới [ZM004*], chèn đầu:
  mới:  head -> [ZM004*] -> [ZM003*] -> [ZM002*] -> [ZM001*] -> None  (tail = ZM001*)
  gốc:  head -> [ZM001]  -> [ZM002]  -> [ZM003]  -> [ZM004]  -> None  (giữ nguyên)
```

*(Ký hiệu `*` chỉ các đối tượng `Node` mới độc lập với danh sách gốc.)*

**Mã giả:**

```text
HÀM Giải_Pháp_1(playlist):
    tạo result = Playlist rỗng (head = None, tail = None, size = 0)
    current = playlist.head
    TRONG KHI current != None:
        new_node = Node(current.value, next = result.head)
        result.head = new_node
        NẾU result.tail == None:
            result.tail = new_node
        result.size = result.size + 1
        current = current.next
    TRẢ VỀ result
```

## 3. Giải pháp 2: Đảo chiều liên kết tại chỗ bằng 3 con trỏ

**Ý tưởng:**
Duyệt qua từng node trên chính danh sách đang có bằng 3 con trỏ `previous_node`, `current_node`, `next_node`. Ở mỗi node, ta tạm lưu `next_node` (node kế tiếp), rồi đổi `current_node.next` quay ngược về `previous_node`, sau đó tịnh tiến cả hai con trỏ lên một bước. Trước khi duyệt, lưu lại `old_head` để cập nhật `tail` ở cuối cùng và `previous_node` chính là `head` mới.

**Hình minh họa (trên ví dụ `ZM001 -> ZM002 -> ZM003 -> ZM004 -> None`):**

```text
Trước vòng lặp:
  old_head = ZM001, prev = None, curr = ZM001
  [ZM001] -> [ZM002] -> [ZM003] -> [ZM004] -> None

Sau bước 1 (đổi chiều ZM001):
  None <- [ZM001]    [ZM002] -> [ZM003] -> [ZM004] -> None
            prev       curr

Sau bước 2 (đổi chiều ZM002):
  None <- [ZM001] <- [ZM002]    [ZM003] -> [ZM004] -> None
                       prev       curr

Sau bước 3 (đổi chiều ZM003):
  None <- [ZM001] <- [ZM002] <- [ZM003]    [ZM004] -> None
                                  prev       curr

Sau bước 4 (đổi chiều ZM004):
  None <- [ZM001] <- [ZM002] <- [ZM003] <- [ZM004]    curr = None
                                             prev

Cập nhật head = prev (ZM004), tail = old_head (ZM001):
  head -> [ZM004] -> [ZM003] -> [ZM002] -> [ZM001] -> None  (tail = ZM001)
```

**Mã giả:**

```text
HÀM Giải_Pháp_2(playlist):
    old_head = playlist.head
    previous_node = None
    current_node = playlist.head
    TRONG KHI current_node != None:
        next_node = current_node.next
        current_node.next = previous_node
        previous_node = current_node
        current_node = next_node
    playlist.head = previous_node
    playlist.tail = old_head
```

## 4. So sánh

| Tiêu chí | Giải pháp 1 (Tạo bản sao chèn đầu) | Giải pháp 2 (Đảo tại chỗ 3 con trỏ) |
|---|---|---|
| Thời gian (Big-O) | $O(n)$ — duyệt 1 lần qua $n$ node | $O(n)$ — duyệt 1 lần qua $n$ node |
| Bộ nhớ dùng thêm (Big-O) | $O(n)$ — phải cấp phát $n$ node mới cho danh sách mới | $O(1)$ — chỉ dùng vài biến con trỏ cố định |
| Giữ nguyên danh sách gốc? | Có — danh sách gốc và toàn bộ node cũ không bị đụng vào | Không — sửa trực tiếp `next`, `head`, `tail` của danh sách gốc |
| Dễ đọc, dễ bảo trì | Rất dễ đọc, thao tác chèn đầu quen thuộc, ít nguy cơ mất liên kết | Tương đối gọn nhưng cần cẩn thận thứ tự 4 dòng hoán đổi con trỏ và cập nhật `tail` |
| Phù hợp với bối cảnh | Phù hợp cho chức năng cần bản xem trước độc lập mà không làm hỏng dữ liệu đang phát | Rất phù hợp để chạy trên thiết bị di động với playlist tới 10.000 bài khi người dùng bấm áp dụng thật |

**Giải pháp cho nút "Xem trước" và lý do:**
Chọn **Giải pháp 1** cho `reversed_copy(playlist)`. Dựa trên bảng so sánh, chỉ có Giải pháp 1 giữ nguyên được danh sách gốc và tạo ra các node độc lập hoàn toàn (đáp ứng Bẫy 1 và yêu cầu xem thử trước khi áp dụng). Chi phí thời gian vẫn là $O(n)$ đúng yêu cầu, và bộ nhớ $O(n)$ là cần thiết để lưu bản sao xem trước độc lập.

**Giải pháp cho nút "Áp dụng" và lý do:**
Chọn **Giải pháp 2** cho `reverse_in_place(playlist)`. Dựa trên bảng so sánh, Giải pháp 2 có thời gian $O(n)$ nhưng chỉ tốn $O(1)$ bộ nhớ dùng thêm và không tạo thêm bất kỳ node nào (đáp ứng yêu cầu tối ưu bộ nhớ trên điện thoại với playlist 10.000 bài và vượt qua Bẫy 2). Đồng thời hàm thay đổi trực tiếp trên danh sách đang dùng như yêu cầu nút "Áp dụng".

**Với 10.000 bài, số node tạo thêm của từng giải pháp:**
- **Giải pháp 1:** tạo thêm đúng **10.000 node** (mỗi bài 1 node mới).
- **Giải pháp 2:** tạo thêm **0 node** (chỉ tái sử dụng 10.000 node sẵn có).

## 5. Chạy tay: đảo tại chỗ ZM001 -> ZM002 -> ZM003

Khởi tạo trước vòng lặp: `old_head = ZM001`, `playlist.size = 3`.

| Sau vòng lặp | Các biến con trỏ | Các liên kết lúc này |
|---|---|---|
| Trước vòng lặp | `old_head = ZM001`, `previous_node = None`, `current_node = ZM001`, `next_node` chưa gán | `ZM001 -> ZM002 -> ZM003 -> None` |
| 1 | `old_head = ZM001`, `next_node = ZM002`, `previous_node = ZM001`, `current_node = ZM002` | `None <- ZM001` và `ZM002 -> ZM003 -> None` |
| 2 | `old_head = ZM001`, `next_node = ZM003`, `previous_node = ZM002`, `current_node = ZM003` | `None <- ZM001 <- ZM002` và `ZM003 -> None` |
| 3 | `old_head = ZM001`, `next_node = None`, `previous_node = ZM003`, `current_node = None` | `None <- ZM001 <- ZM002 <- ZM003` |

Sau khi kết thúc vòng lặp (`current_node == None`), gán `playlist.head = previous_node` (`ZM003`) và `playlist.tail = old_head` (`ZM001`):

```text
head -> ZM003 -> ZM002 -> ZM001 -> None   (tail = ZM001, tail.next = None, size = 3)
```
