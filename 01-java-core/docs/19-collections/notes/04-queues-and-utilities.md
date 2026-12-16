# 4. Queue, Deque và tiện ích

## Mục lục

1. [Queue](#41-queue)
2. [Deque và ngăn xếp](#42-deque-và-ngăn-xếp)
3. [PriorityQueue](#43-priorityqueue)
4. [Class Collections](#44-class-collections)
5. [Bản chỉ đọc và bản sao](#45-bản-chỉ-đọc-và-bản-sao)
6. [Collection cho nhiều thread](#46-collection-cho-nhiều-thread)
7. [Bảng độ phức tạp](#47-bảng-độ-phức-tạp)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Queue

**Queue**, hàng đợi, thường hoạt động theo **FIFO**: vào trước ra trước.

Mỗi thao tác có hai phiên bản:

| Thao tác | Ném exception khi lỗi | Trả giá trị đặc biệt |
|---|---|---|
| Thêm vào cuối | `add(e)` | `offer(e)` trả `false` |
| Lấy và xóa ở đầu | `remove()` | `poll()` trả `null` |
| Xem đầu, không xóa | `element()` | `peek()` trả `null` |

```java
Queue<String> tasks = new ArrayDeque<>();
tasks.offer("gửi email");
tasks.offer("tạo hóa đơn");
tasks.poll();               // "gửi email"
tasks.peek();               // "tạo hóa đơn"
tasks.poll();               // "tạo hóa đơn"
tasks.poll();               // null, hàng đợi rỗng
```

Thường dùng `offer`, `poll`, `peek` để không phải bắt exception.

---

## 4.2 Deque và ngăn xếp

**Deque**, double-ended queue, thêm và lấy được ở **cả hai đầu**:

| | Đầu | Cuối |
|---|---|---|
| Thêm | `offerFirst`, `push` | `offerLast`, `offer` |
| Lấy và xóa | `pollFirst`, `pop`, `poll` | `pollLast` |
| Xem | `peekFirst`, `peek` | `peekLast` |

Dùng `ArrayDeque` làm **ngăn xếp**, LIFO: vào sau ra trước:

```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1);
stack.push(2);
stack.push(3);
stack.pop();                // 3
stack.peek();               // 2
```

Không dùng class `Stack` cũ: nó kế thừa `Vector`, mọi method đều `synchronized` nên chậm, và cho phép chèn vào giữa, phá vỡ ý nghĩa ngăn xếp. Javadoc của `Stack` cũng khuyên dùng `Deque`.

`ArrayDeque` dùng **mảng vòng** bên trong, nhanh hơn `LinkedList` cho cả vai trò queue lẫn stack. Không chứa `null`.

Ứng dụng: kiểm tra dấu ngoặc hợp lệ, duyệt đồ thị theo chiều rộng bằng queue và theo chiều sâu bằng stack, lịch sử thao tác để hoàn tác.

```java
static boolean balanced(String s) {
    Deque<Character> st = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '[') st.push(c);
        else if (c == ')' && (st.isEmpty() || st.pop() != '(')) return false;
        else if (c == ']' && (st.isEmpty() || st.pop() != '[')) return false;
    }
    return st.isEmpty();
}
```

---

## 4.3 PriorityQueue

`PriorityQueue` luôn trả về phần tử **nhỏ nhất** trước, theo thứ tự tự nhiên hoặc `Comparator`:

```java
Queue<Integer> pq = new PriorityQueue<>(List.of(5, 1, 3));
pq.poll();      // 1
pq.poll();      // 3

Queue<Task> tasks = new PriorityQueue<>(Comparator.comparingInt(Task::priority).reversed());
```

Bên trong là **heap nhị phân** lưu trong mảng:

| Thao tác | Độ phức tạp |
|---|---|
| `offer`, `poll` | `O(log n)` |
| `peek` | `O(1)` |

Lưu ý: duyệt `PriorityQueue` bằng for-each hoặc in ra **không** theo thứ tự ưu tiên. Chỉ `poll` lần lượt mới cho đúng thứ tự.

Ứng dụng: lập lịch công việc theo độ ưu tiên, tìm k phần tử lớn nhất, thuật toán Dijkstra.

```java
// k số lớn nhất: giữ heap nhỏ kích thước k
PriorityQueue<Integer> heap = new PriorityQueue<>();
for (int x : nums) {
    heap.offer(x);
    if (heap.size() > k) heap.poll();
}
```

---

## 4.4 Class Collections

| Method | Ý nghĩa |
|---|---|
| `sort(list)`, `sort(list, c)` | Sắp xếp |
| `reverse`, `shuffle`, `swap` | Đảo, trộn, đổi chỗ |
| `max`, `min` | Lớn nhất, nhỏ nhất |
| `frequency(c, o)` | Đếm số lần xuất hiện |
| `binarySearch(list, key)` | Tìm nhị phân trên list đã sắp xếp |
| `nCopies(n, o)` | List bất biến gồm `n` bản `o` |
| `emptyList()`, `emptyMap()` | Collection rỗng bất biến |
| `singletonList(o)` | List bất biến một phần tử |
| `unmodifiableList(list)` | View chỉ đọc |
| `synchronizedList(list)` | Bọc đồng bộ cho nhiều thread |
| `disjoint(a, b)` | Hai collection không có phần tử chung |

Trả về collection rỗng thay vì `null`:

```java
public List<Order> findOrders(long userId) {
    if (...) return Collections.emptyList();    // hoặc List.of()
    ...
}
```

Bên gọi không phải kiểm tra `null`, duyệt for-each luôn an toàn.

---

## 4.5 Bản chỉ đọc và bản sao

Hai cách "không cho sửa" có hành vi khác nhau:

```java
List<String> base = new ArrayList<>(List.of("a"));
List<String> view = Collections.unmodifiableList(base);
List<String> copy = List.copyOf(base);

base.add("b");
view;           // [a, b]: view nhìn xuyên qua, thấy thay đổi của base
copy;           // [a]: bản sao độc lập
```

| | `Collections.unmodifiableList` | `List.copyOf` |
|---|---|---|
| Là | **View** chỉ đọc bọc list gốc | **Bản sao** bất biến |
| Thay đổi của list gốc | Nhìn thấy | Không thấy |
| Chứa `null` | Được | Không |
| Chi phí | `O(1)` | `O(n)` |

Getter trả về list nội bộ:

```java
public List<Item> getItems() {
    return Collections.unmodifiableList(items);     // bên ngoài không sửa được, vẫn thấy cập nhật
}
public List<Item> snapshot() {
    return List.copyOf(items);                      // ảnh chụp tại thời điểm gọi
}
```

---

## 4.6 Collection cho nhiều thread

`ArrayList`, `HashMap`, `HashSet` **không an toàn** khi nhiều thread cùng sửa: có thể mất dữ liệu, sai kích thước, hoặc lặp vô hạn ở các phiên bản cũ.

| Cần | Dùng |
|---|---|
| Map dùng chung giữa thread | `ConcurrentHashMap` |
| List đọc nhiều, ghi rất ít | `CopyOnWriteArrayList` |
| Hàng đợi giữa thread sản xuất và tiêu thụ | `LinkedBlockingQueue`, `ArrayBlockingQueue` |
| Map có thứ tự dùng chung | `ConcurrentSkipListMap` |

```java
Map<String, Integer> counter = new ConcurrentHashMap<>();
counter.merge("visit", 1, Integer::sum);        // nguyên tử, an toàn
```

`Collections.synchronizedMap` và `Hashtable` khóa toàn bộ map cho mỗi thao tác, chậm hơn nhiều so với `ConcurrentHashMap`. `Vector` và `Hashtable` là class cũ, không dùng trong code mới.

Chi tiết về thread và đồng bộ học ở phần 25. Trong Spring, bean là singleton dùng chung cho mọi request, nên field kiểu collection trong bean phải là loại an toàn cho nhiều thread hoặc không được sửa.

---

## 4.7 Bảng độ phức tạp

| Cấu trúc | Thêm | Xóa | Tìm, `contains` | Lấy theo chỉ số, khóa |
|---|---|---|---|---|
| `ArrayList` | `O(1)` cuối, `O(n)` giữa | `O(n)` | `O(n)` | `O(1)` |
| `LinkedList` | `O(1)` hai đầu | `O(1)` hai đầu | `O(n)` | `O(n)` |
| `HashSet`, `HashMap` | `O(1)` | `O(1)` | `O(1)` | `O(1)` |
| `TreeSet`, `TreeMap` | `O(log n)` | `O(log n)` | `O(log n)` | `O(log n)` |
| `ArrayDeque` | `O(1)` hai đầu | `O(1)` hai đầu | `O(n)` | Không có |
| `PriorityQueue` | `O(log n)` | `O(log n)` `poll` | `O(n)` | `O(1)` `peek` |

Lỗi hiệu năng hay gặp: gọi `list.contains(x)` trong vòng lặp lớn, tốn `O(n bình phương)`. Chuyển list sang `HashSet` trước:

```java
Set<Long> paidIds = new HashSet<>(paidOrderIds);
for (Order o : orders) {
    if (paidIds.contains(o.getId())) { ... }        // `O(1)` mỗi lần
}
```

---

## 4.8 Câu hỏi ôn tập

1. `offer` và `add`, `poll` và `remove` khác nhau thế nào?
2. Vì sao dùng `ArrayDeque` thay cho `Stack`?
3. `PriorityQueue` trả phần tử theo thứ tự nào? Duyệt bằng for-each có đúng thứ tự không?
4. Tìm k số lớn nhất bằng `PriorityQueue` thế nào?
5. Vì sao nên trả `Collections.emptyList()` thay vì `null`?
6. `unmodifiableList` và `List.copyOf` khác nhau thế nào?
7. Map dùng chung giữa nhiều thread nên dùng class nào?
8. Vì sao `list.contains` trong vòng lặp lớn chậm? Sửa thế nào?
