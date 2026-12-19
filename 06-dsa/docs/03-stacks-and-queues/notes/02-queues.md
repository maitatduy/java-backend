# 2. Queue

## Mục lục

1. [Vào trước ra trước](#21-vào-trước-ra-trước)
2. [Hàng đợi vòng](#22-hàng-đợi-vòng)
3. [Queue bằng hai stack](#23-queue-bằng-hai-stack)
4. [Deque](#24-deque)
5. [Hàng đợi ưu tiên](#25-hàng-đợi-ưu-tiên)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Vào trước ra trước

Queue giống hàng người xếp hàng: vào ở **cuối**, ra ở **đầu**. Gọi là FIFO, First In First Out.

```text
offer ──► [order-3][order-2][order-1] ──► poll
          cuối                  đầu
```

```java
Queue<String> q = new ArrayDeque<>();
q.offer("order-1"); q.offer("order-2"); q.offer("order-3");
```

Kết quả thật:

```text
queue=[order-1, order-2, order-3] peek=order-1 poll=order-1 now=[order-2, order-3]
```

`offer`, `poll`, `peek` đều `O(1)`. Đừng dùng `ArrayList` làm queue: `remove(0)` là `O(n)`.

---

## 2.2 Hàng đợi vòng

Cài queue bằng mảng cố định, hai chỉ số `head` và `tail` chạy vòng nhờ phép chia lấy dư:

```java
boolean offer(int v) {
    if (size == data.length) return false;
    data[tail] = v; tail = (tail + 1) % data.length; size++; return true;
}
Integer poll() {
    if (size == 0) return null;
    int v = data[head]; head = (head + 1) % data.length; size--; return v;
}
```

Kết quả thật với dung lượng 4: thêm 10, 20, 30, 40, lấy ra hai phần tử, rồi thêm 50, 60:

```text
full, offer 50 -> false
poll 10, poll 20
data=[50, 60, 30, 40] head=2 tail=2 size=4
```

50 và 60 quay vòng về đầu mảng, dùng lại chỗ của 10 và 20. Thứ tự ra vẫn là 30, 40, 50, 60. `ArrayDeque` dùng đúng ý tưởng này, kèm tự tăng dung lượng. Hàng đợi vòng cố định còn gọi là ring buffer, hay dùng cho log gần nhất, bộ đệm âm thanh, mạng.

---

## 2.3 Queue bằng hai stack

Bài phỏng vấn kinh điển. Stack `in` nhận phần tử. Khi cần lấy mà `out` rỗng, đổ hết `in` sang `out`, thứ tự bị đảo một lần nên thành đúng thứ tự vào:

```java
void offer(int v) { in.push(v); }
Integer poll() {
    if (out.isEmpty()) while (!in.isEmpty()) { out.push(in.pop()); moves++; }
    return out.poll();
}
```

Kết quả thật với 100 000 phần tử:

```text
two-stack queue: 100000 polls, total moves=100000, first-in-first-out ok=true
```

Một lần `poll` có thể chuyển nhiều phần tử, nhưng **mỗi phần tử chỉ được chuyển một lần**. Tổng số lần chuyển bằng đúng số phần tử, nên `poll` là `O(1)` khấu hao.

---

## 2.4 Deque

Deque, double-ended queue, thêm và lấy được ở **cả hai đầu**. Kết quả thật:

```text
deque=[1, 2, 3] pollLast=3 pollFirst=1
```

| Đầu | Thêm | Lấy | Xem |
|---|---|---|---|
| Đầu | `offerFirst`, `push` | `pollFirst`, `pop` | `peekFirst` |
| Cuối | `offerLast`, `offer` | `pollLast` | `peekLast` |

Một `ArrayDeque` dùng được làm stack, queue, hoặc deque. Ghi chú 3 dùng deque cho cửa sổ trượt.

---

## 2.5 Hàng đợi ưu tiên

`PriorityQueue` không theo thứ tự vào, mà luôn lấy ra phần tử **nhỏ nhất** trước. Kết quả thật khi thêm 5, 1, 4, 2:

```text
PriorityQueue poll order: 1 2 4 5
```

| Thao tác | Độ phức tạp |
|---|---|
| `offer` | `O(log n)` |
| `poll` | `O(log n)` |
| `peek` | `O(1)` |

In thẳng `PriorityQueue` **không** cho thứ tự sắp xếp. Kết quả thật với 5, 1, 4, 2, 3:

```text
[1, 2, 4, 5, 3]
```

Đó là thứ tự của mảng heap bên trong: chỉ bảo đảm phần tử đầu nhỏ nhất. Muốn có thứ tự thì lấy ra bằng `poll`. Phần 07 cài đặt heap chi tiết. Dùng cho lập lịch công việc theo độ ưu tiên, tìm `k` phần tử lớn nhất, thuật toán Dijkstra ở phần 08.

---

## 2.6 Câu hỏi ôn tập

1. FIFO nghĩa là gì? Vì sao không dùng `ArrayList` làm queue?
2. Hàng đợi vòng dùng phép toán gì để quay chỉ số về đầu mảng?
3. Trong ví dụ, vì sao sau khi thêm 50, 60 thì `head` và `tail` đều bằng 2?
4. Queue bằng hai stack hoạt động thế nào? Vì sao `poll` là `O(1)` khấu hao?
5. Deque khác queue thế nào? Kể method thêm và lấy ở mỗi đầu.
6. `PriorityQueue` lấy phần tử theo thứ tự nào? `offer` và `poll` tốn bao nhiêu?
