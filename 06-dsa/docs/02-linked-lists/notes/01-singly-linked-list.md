# 1. Danh sách liên kết đơn

## Mục lục

1. [Node và con trỏ](#11-node-và-con-trỏ)
2. [Thêm vào đầu và cuối](#12-thêm-vào-đầu-và-cuối)
3. [Lấy phần tử thứ i](#13-lấy-phần-tử-thứ-i)
4. [Xóa và node giả](#14-xóa-và-node-giả)
5. [Độ phức tạp](#15-độ-phức-tạp)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Node và con trỏ

Danh sách liên kết gồm các **node** rải rác trong bộ nhớ. Mỗi node giữ một giá trị và tham chiếu tới node kế tiếp.

```java
static class Node {
    int value; Node next;
    Node(int value) { this.value = value; }
}
Node head, tail; int size;
```

```text
head                     tail
 │                        │
 ▼                        ▼
[10|•]──►[20|•]──►[30|•]──►[40|null]
```

- `head` trỏ node đầu. Mất `head` là mất cả danh sách.
- `tail` trỏ node cuối, giúp thêm vào cuối nhanh.
- Node cuối có `next = null`.

Khác mảng: không có ô liên tiếp, nên **không tính được địa chỉ** của phần tử thứ `i`.

---

## 1.2 Thêm vào đầu và cuối

```java
void addFirst(int v) {
    Node n = new Node(v);
    n.next = head;           // 1. node mới trỏ vào head cũ
    head = n;                // 2. head trỏ node mới
    if (tail == null) tail = n;
    size++;
}
void addLast(int v) {
    Node n = new Node(v);
    if (tail == null) head = tail = n;
    else { tail.next = n; tail = n; }
    size++;
}
```

Thứ tự gán ở `addFirst` quan trọng: gán `head = n` trước thì mất node cũ. Cả hai đều `O(1)`, không phải dời phần tử nào như mảng.

Kết quả thật sau `addLast(20)`, `addLast(30)`, `addFirst(10)`, `addLast(40)`:

```text
10 -> 20 -> 30 -> 40 -> null  size=4
```

---

## 1.3 Lấy phần tử thứ i

Phải đi từ `head` qua từng node:

```java
Node cur = head;
for (int i = 0; i < index; i++) { cur = cur.next; steps++; }
return cur.value;
```

Kết quả thật:

```text
get(0)=10 steps=0
get(3)=40 steps=3
Index: 5, Size: 2
```

`get(i)` là `O(n)`. Dòng cuối là lỗi khi gọi `get(5)` với danh sách chỉ còn hai phần tử.

---

## 1.4 Xóa và node giả

Xóa node có giá trị `v`: tìm node **đứng trước** nó rồi nối vòng qua:

```text
trước:  [20]──►[30]──►[40]
xóa 30: [20]─────────►[40]
```

Xóa node đầu là trường hợp đặc biệt vì nó không có node đứng trước. **Node giả**, dummy, đứng trước `head` để mọi node đều có node trước:

```java
Node dummy = new Node(0); dummy.next = head;
Node prev = dummy;
while (prev.next != null && prev.next.value != v) prev = prev.next;
if (prev.next == null) return false;
if (prev.next == tail) tail = prev == dummy ? null : prev;
prev.next = prev.next.next;
head = dummy.next; size--;
return true;
```

Kết quả thật:

```text
remove head 10: 20 -> 30 -> 40 -> null
remove tail 40: 20 -> 30 -> null tail=30
remove 99: false
```

Nhớ cập nhật `tail` khi xóa node cuối, nếu không `tail` sẽ trỏ vào node đã bị gỡ. Node không còn ai tham chiếu sẽ được GC thu hồi.

---

## 1.5 Độ phức tạp

| Thao tác | Danh sách đơn | Mảng, `ArrayList` |
|---|---|---|
| Thêm vào đầu | `O(1)` | `O(n)` |
| Thêm vào cuối, có `tail` | `O(1)` | `O(1)` khấu hao |
| Lấy phần tử thứ `i` | `O(n)` | `O(1)` |
| Tìm theo giá trị | `O(n)` | `O(n)` |
| Xóa node đầu | `O(1)` | `O(n)` |
| Xóa node cuối | `O(n)`, phải tìm node trước | `O(1)` |
| Bộ nhớ mỗi phần tử | Giá trị + một tham chiếu + phần đầu object | Chỉ giá trị hoặc tham chiếu |

Xóa node cuối ở danh sách đơn vẫn `O(n)` dù có `tail`, vì phải tìm node đứng trước nó. Danh sách đôi ở ghi chú 2 giải quyết điều này.

---

## 1.6 Câu hỏi ôn tập

1. Một node gồm những gì? `head` và `tail` dùng để làm gì?
2. Vì sao không tính được địa chỉ phần tử thứ `i` như mảng?
3. Trong `addFirst`, gán sai thứ tự sẽ gây ra điều gì?
4. Vì sao `get(i)` là `O(n)`?
5. Node giả giúp gì khi xóa?
6. Khi xóa node cuối cần cập nhật thêm gì?
7. Vì sao xóa node cuối của danh sách đơn vẫn là `O(n)`?
