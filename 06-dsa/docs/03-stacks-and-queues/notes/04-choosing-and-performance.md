# 4. Chọn class và hiệu năng

## Mục lục

1. [Hai nhóm method](#41-hai-nhóm-method)
2. [Đo thật ba cách làm stack](#42-đo-thật-ba-cách-làm-stack)
3. [Bảng chọn class](#43-bảng-chọn-class)
4. [Stack và queue trong backend](#44-stack-và-queue-trong-backend)
5. [Câu hỏi ôn tập](#45-câu-hỏi-ôn-tập)

---

## 4.1 Hai nhóm method

Interface `Queue` và `Deque` có hai nhóm method cho cùng một việc. Khác nhau ở cách báo lỗi khi rỗng hoặc đầy:

| Việc | Ném ngoại lệ | Trả giá trị đặc biệt |
|---|---|---|
| Thêm | `add`, `addFirst`, `addLast`, `push` | `offer`, `offerFirst`, `offerLast` trả `false` |
| Lấy và bỏ | `remove`, `removeFirst`, `pop` | `poll`, `pollFirst`, `pollLast` trả `null` |
| Xem | `element`, `getFirst` | `peek`, `peekFirst` trả `null` |

Kết quả thật ở ghi chú 1: `pop` trên deque rỗng ném `NoSuchElementException`, còn `poll` và `peek` trả `null`.

- Dùng nhóm ném ngoại lệ khi rỗng là **lỗi logic**, không được xảy ra.
- Dùng nhóm trả `null` khi rỗng là **tình huống bình thường**, ví dụ vòng `while ((x = q.poll()) != null)`.
- Với queue có giới hạn dung lượng, `offer` trả `false` thay vì ném ngoại lệ khi đầy.

---

## 4.2 Đo thật ba cách làm stack

Push rồi pop một triệu phần tử, lặp 10 lần, đã khởi động JIT. Kết quả thật hai lần chạy:

```text
10 x 1e6 push+pop: ArrayDeque 377 ms, LinkedList 932 ms, Stack 1021 ms
10 x 1e6 push+pop: ArrayDeque 357 ms, LinkedList 638 ms, Stack 1132 ms
```

| Class | Bên trong | Kết quả |
|---|---|---|
| `ArrayDeque` | Mảng vòng | Nhanh nhất |
| `LinkedList` | Danh sách đôi, một object node mỗi phần tử | Chậm hơn khoảng hai lần |
| `Stack` | `Vector`, method `synchronized` | Chậm nhất, khoảng ba lần |

Cả ba đều `O(1)` mỗi thao tác. Khác biệt đến từ chi phí ẩn như phần 02 đã nói: cấp phát node và khóa đồng bộ.

---

## 4.3 Bảng chọn class

| Cần | Dùng |
|---|---|
| Stack | `Deque<T> s = new ArrayDeque<>()` |
| Queue | `Queue<T> q = new ArrayDeque<>()` |
| Deque | `ArrayDeque` |
| Lấy theo độ ưu tiên | `PriorityQueue` |
| Queue dùng chung giữa nhiều luồng | `BlockingQueue`: `ArrayBlockingQueue`, `LinkedBlockingQueue` |
| Queue cần chứa `null` | Không nên. Bọc trong `Optional` hoặc dùng giá trị khác |

Khai báo bằng interface `Deque`, `Queue` để dễ đổi cài đặt sau này.

---

## 4.4 Stack và queue trong backend

| Tình huống | Cấu trúc |
|---|---|
| Xử lý đơn hàng, gửi email lần lượt | Queue. Ở quy mô lớn là message queue như Kafka, RabbitMQ |
| Thread pool nhận công việc | `BlockingQueue` bên trong `ThreadPoolExecutor` |
| Giới hạn số request trong một phút | Queue lưu thời điểm các request gần nhất, bỏ phần tử cũ ở đầu |
| Lưu 100 log gần nhất | Hàng đợi vòng |
| Duyệt theo tầng: cây danh mục, đồ thị bạn bè | Queue trong BFS, phần 08 |
| Undo, lịch sử điều hướng | Stack |
| Phân tích cú pháp biểu thức, template | Stack |

Ví dụ giới hạn tốc độ bằng queue: mỗi request đến, bỏ các thời điểm cũ hơn 60 giây ở đầu queue, nếu queue còn ít hơn giới hạn thì nhận và thêm thời điểm hiện tại vào cuối. Đây là bài tập 8 của phần thực hành.

---

## 4.5 Câu hỏi ôn tập

1. Kể hai nhóm method của `Deque` cho việc lấy phần tử. Khác nhau thế nào?
2. Khi nào dùng nhóm ném ngoại lệ, khi nào dùng nhóm trả `null`?
3. Trong đo thật, class nào làm stack nhanh nhất? Vì sao hai class kia chậm hơn?
4. Queue dùng chung giữa nhiều luồng thì dùng class nào?
5. Vì sao nên khai báo biến bằng interface `Deque`, `Queue`?
6. Kể ba tình huống backend dùng queue.
7. Mô tả cách giới hạn số request mỗi phút bằng queue.
