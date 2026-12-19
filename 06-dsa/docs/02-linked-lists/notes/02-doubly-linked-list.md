# 2. Danh sách liên kết đôi

## Mục lục

1. [Hai chiều](#21-hai-chiều)
2. [Node canh đầu và cuối](#22-node-canh-đầu-và-cuối)
3. [Gỡ một node trong thời gian hằng số](#23-gỡ-một-node-trong-thời-gian-hằng-số)
4. [Đưa một node lên đầu](#24-đưa-một-node-lên-đầu)
5. [java.util.LinkedList](#25-javautillinkedlist)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Hai chiều

Mỗi node có thêm tham chiếu `prev` tới node trước:

```java
static class Node { String key; Node prev, next; }
```

```text
null◄──[A]◄──►[B]◄──►[C]──►null
```

- Duyệt được cả hai chiều.
- Biết một node là gỡ được nó ngay, vì có sẵn node trước.
- Tốn thêm một tham chiếu mỗi node, và phải cập nhật hai con trỏ mỗi lần sửa.

---

## 2.2 Node canh đầu và cuối

Thay vì kiểm tra `null` khắp nơi, đặt hai node canh, sentinel, cố định ở hai đầu. Danh sách rỗng là `HEAD ◄──► TAIL`:

```java
final Node head = new Node("HEAD"), tail = new Node("TAIL");
Doubly() { head.next = tail; tail.prev = head; }

Node addLast(String k) {
    Node n = new Node(k);
    n.prev = tail.prev; n.next = tail;
    tail.prev.next = n; tail.prev = n;
    return n;
}
```

Mọi node thật đều nằm giữa hai node canh, nên luôn có `prev` và `next` khác `null`. Code không còn trường hợp đặc biệt cho danh sách rỗng, node đầu, node cuối.

Kết quả thật sau khi thêm `A`, `B`, `C`:

```text
forward:  A B C | backward: C B A
```

---

## 2.3 Gỡ một node trong thời gian hằng số

```java
void unlink(Node n) {
    n.prev.next = n.next;
    n.next.prev = n.prev;
}
```

```text
trước:  [A]◄──►[B]◄──►[C]
gỡ B:   [A]◄─────────►[C]
```

Kết quả thật:

```text
unlink B: A C
```

Hai phép gán, không duyệt gì: `O(1)`. Điều kiện là **đã có tham chiếu tới node**. Nếu chỉ biết giá trị thì vẫn phải tìm node mất `O(n)`, trừ khi có thêm một `HashMap` từ giá trị tới node.

---

## 2.4 Đưa một node lên đầu

```java
void addFirst(Node n) {
    n.next = head.next; n.prev = head;
    head.next.prev = n; head.next = n;
}
void moveToFront(Node n) { unlink(n); addFirst(n); }
```

Kết quả thật, từ `A C`:

```text
C to front: C A
```

Đây là trái tim của **cache LRU**, Least Recently Used:

| Thao tác cache | Danh sách đôi | `HashMap<key, Node>` |
|---|---|---|
| Đọc một khóa | Đưa node lên đầu, `O(1)` | Tìm node, `O(1)` |
| Ghi khóa mới | Thêm lên đầu, `O(1)` | Lưu node |
| Đầy | Bỏ node sát `TAIL`, dùng lâu nhất, `O(1)` | Xóa khóa |

Phần 04 ghép hai cấu trúc này thành LRU hoàn chỉnh. `LinkedHashMap` của Java đã cài sẵn đúng ý tưởng này.

---

## 2.5 java.util.LinkedList

`LinkedList` của Java là danh sách liên kết **đôi**, cài cả `List` và `Deque`. Kết quả thật:

```text
LinkedList as Deque: [a, b, c] pollFirst=a pollLast=c left=[b]
remove evens via iterator: [1, 3]
```

| Method | Độ phức tạp |
|---|---|
| `addFirst`, `addLast`, `pollFirst`, `pollLast` | `O(1)` |
| `get(i)`, `set(i, x)` | `O(n)`, đi từ đầu gần hơn |
| `iterator().remove()` khi đang duyệt | `O(1)` |
| `remove(Object)`, `contains` | `O(n)` |

Xóa trong lúc duyệt bằng `Iterator.remove` là cách duy nhất tận dụng được ưu điểm gỡ node `O(1)` của `LinkedList`.

---

## 2.6 Câu hỏi ôn tập

1. Danh sách đôi hơn và kém danh sách đơn ở điểm nào?
2. Node canh giúp gì cho code?
3. Viết hai phép gán để gỡ một node. Điều kiện để gỡ được trong `O(1)` là gì?
4. Đưa một node lên đầu gồm những bước nào?
5. Cache LRU dùng danh sách đôi và `HashMap` thế nào?
6. `java.util.LinkedList` là danh sách đơn hay đôi? Cài những interface nào?
7. Xóa phần tử của `LinkedList` trong khi duyệt thế nào cho hiệu quả?
