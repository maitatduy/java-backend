# 3. Kỹ thuật thường gặp

## Mục lục

1. [Đảo ngược danh sách](#31-đảo-ngược-danh-sách)
2. [Con trỏ nhanh và chậm](#32-con-trỏ-nhanh-và-chậm)
3. [Phát hiện chu trình](#33-phát-hiện-chu-trình)
4. [Trộn hai danh sách đã sắp xếp](#34-trộn-hai-danh-sách-đã-sắp-xếp)
5. [Xóa node thứ n tính từ cuối](#35-xóa-node-thứ-n-tính-từ-cuối)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Đảo ngược danh sách

Dùng ba con trỏ `prev`, `cur`, `next`, lật từng mũi tên:

```java
Node prev = null, cur = head;
while (cur != null) {
    Node next = cur.next;   // 1. giữ phần còn lại
    cur.next = prev;        // 2. lật mũi tên
    prev = cur;             // 3. tiến prev
    cur = next;             // 4. tiến cur
}
return prev;
```

```text
null ◄─[1]  [2]─►[3]─►...
       prev  cur
```

Bản đệ quy: đảo phần sau, rồi cho node kế tiếp trỏ ngược về mình:

```java
static Node reverseRecursive(Node head) {
    if (head == null || head.next == null) return head;
    Node newHead = reverseRecursive(head.next);
    head.next.next = head; head.next = null;
    return newHead;
}
```

Kết quả thật:

```text
reverse:           5 -> 4 -> 3 -> 2 -> 1 -> null
reverse recursive: 5 -> 4 -> 3 -> 2 -> 1 -> null
reverseRecursive(100000 nodes): StackOverflowError
reverse iterative 100000 nodes ok: true
```

Cả hai `O(n)` thời gian. Bản vòng lặp dùng `O(1)` bộ nhớ, bản đệ quy dùng `O(n)` stack và **tràn stack** với 100 000 node. Code thật nên dùng vòng lặp.

---

## 3.2 Con trỏ nhanh và chậm

`slow` đi một bước, `fast` đi hai bước. Khi `fast` tới cuối thì `slow` ở giữa:

```java
Node slow = head, fast = head;
while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
return slow;
```

Kết quả thật:

```text
middle of 1..5 = 3, middle of 1..6 = 4
```

Danh sách chẵn phần tử cho node giữa **thứ hai**. Một lần duyệt, không cần biết trước độ dài.

---

## 3.3 Phát hiện chu trình

Nếu có node cuối trỏ ngược về một node trước đó, duyệt bằng `next` sẽ chạy mãi. Thuật toán Floyd: trong vòng tròn, `fast` nhanh hơn `slow` một bước mỗi lượt nên chắc chắn đuổi kịp.

```java
while (fast != null && fast.next != null) {
    slow = slow.next; fast = fast.next.next;
    if (slow == fast) return true;
}
return false;
```

Kết quả thật, cho node `5` trỏ ngược về node `3`:

```text
hasCycle (no cycle): false
hasCycle (5 -> 3): true
```

So sánh bằng `==` vì cần **cùng một node**, không phải cùng giá trị. `O(n)` thời gian, `O(1)` bộ nhớ. Cách dễ hơn là lưu mọi node đã thăm vào `HashSet`, nhưng tốn `O(n)` bộ nhớ.

---

## 3.4 Trộn hai danh sách đã sắp xếp

Node giả làm điểm bắt đầu, `tail` nối dần node nhỏ hơn:

```java
Node dummy = new Node(0), tail = dummy;
while (a != null && b != null) {
    if (a.value <= b.value) { tail.next = a; a = a.next; } else { tail.next = b; b = b.next; }
    tail = tail.next;
}
tail.next = a != null ? a : b;
return dummy.next;
```

Kết quả thật:

```text
merge: 1 -> 2 -> 3 -> 4 -> 7 -> 8 -> 9 -> null
```

Không tạo node mới, chỉ nối lại các node có sẵn. Đây là bước trộn của sắp xếp trộn ở phần 06.

---

## 3.5 Xóa node thứ n tính từ cuối

Cho `fast` đi trước `n + 1` bước, rồi hai con trỏ cùng đi. Khi `fast` hết danh sách, `slow` đứng ngay **trước** node cần xóa:

```java
Node dummy = new Node(0); dummy.next = head;
Node fast = dummy, slow = dummy;
for (int i = 0; i <= n; i++) fast = fast.next;
while (fast != null) { fast = fast.next; slow = slow.next; }
slow.next = slow.next.next;
return dummy.next;
```

Kết quả thật, xóa node thứ 2 từ cuối của `1..5`:

```text
remove 2nd from end: 1 -> 2 -> 3 -> 5 -> null
```

Node giả giúp trường hợp xóa node đầu không cần xử lý riêng.

| Kỹ thuật | Dùng cho |
|---|---|
| Ba con trỏ `prev`, `cur`, `next` | Đảo ngược |
| Nhanh và chậm | Node giữa, chu trình |
| Hai con trỏ cách nhau `n` | Node thứ `n` từ cuối |
| Node giả | Mọi thao tác có thể đổi `head` |

---

## 3.6 Câu hỏi ôn tập

1. Viết bốn bước trong vòng lặp đảo ngược danh sách.
2. Vì sao bản đệ quy tràn stack với 100 000 node?
3. Tìm node giữa bằng con trỏ nhanh và chậm thế nào? Danh sách chẵn cho node nào?
4. Vì sao thuật toán Floyd chắc chắn phát hiện chu trình? Vì sao so sánh bằng `==`?
5. Trộn hai danh sách đã sắp xếp có tạo node mới không?
6. Xóa node thứ `n` từ cuối trong một lần duyệt thế nào?
7. Khi nào nên dùng node giả?
