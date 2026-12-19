# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.dsa.linkedlist`:

```text
src/main/java/com/backend/dsa/
├── introduction/
├── arrays/
└── linkedlist/
    ├── theory/
    │   ├── MyLinkedList.java
    │   ├── Doubly.java
    │   ├── ListAlgorithms.java
    │   ├── ListVsArray.java
    │   └── MiddleInsert.java
    └── exercises/
        ├── Ex01AddAtIndex.java
        ├── Ex02RemoveAll.java
        ├── Ex03Palindrome.java
        ├── Ex04CycleStart.java
        ├── Ex05Intersection.java
        ├── Ex06AddTwoNumbers.java
        ├── Ex07ReorderList.java
        ├── Ex08MyDeque.java
        ├── Ex09BrowserHistory.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `MyLinkedList.java` | Ghi chú 1 | `addFirst`, `addLast`, `get` kèm số bước, `remove` với node giả, cập nhật `tail` |
| `Doubly.java` | Ghi chú 2 | Node canh, duyệt hai chiều, `unlink`, `moveToFront` |
| `ListAlgorithms.java` | Ghi chú 3 | Đảo hai cách, tràn stack, node giữa, chu trình, trộn, xóa từ cuối |
| `ListVsArray.java`, `MiddleInsert.java` | Ghi chú 4 | Thêm đầu, `get(i)`, for-each, chèn giữa trên hai loại danh sách |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Mất cả danh sách sau khi thêm | Gán `head = n` trước `n.next = head` | Nối node mới trước, dời `head` sau |
| `NullPointerException` khi xóa node đầu hoặc danh sách rỗng | Thiếu trường hợp đặc biệt | Node giả hoặc node canh |
| `tail` trỏ vào node đã xóa | Quên cập nhật khi xóa node cuối | Kiểm tra `prev.next == tail` |
| Vòng lặp vô hạn khi duyệt | Danh sách có chu trình | Floyd, hoặc kiểm tra cách nối |
| `NullPointerException` ở `fast.next.next` | Thiếu điều kiện `fast.next != null` | `while (fast != null && fast.next != null)` |
| `StackOverflowError` | Đệ quy trên danh sách dài | Viết bằng vòng lặp |
| So sánh node bằng `equals` hoặc giá trị | Hai node khác nhau có thể cùng giá trị | Dùng `==` khi cần cùng một node |
| Code dùng `List` rất chậm | `get(i)` trong vòng lặp trên `LinkedList` | for-each hoặc iterator |
| Chọn `LinkedList` để chèn giữa | Tin vào `O(1)` mà quên phải đi tới vị trí | Đo thật, thường `ArrayList` nhanh hơn |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java MyLinkedList.java
java Doubly.java
java ListAlgorithms.java
java ListVsArray.java
java MiddleInsert.java
```

---

## 5.5 Bài tập

1. **Thêm tại vị trí**: bổ sung `add(int index, int value)` và `removeAt(int index)` cho `MyLinkedList`, xử lý đủ đầu, giữa, cuối, chỉ số sai.

2. **Xóa mọi giá trị**: xóa mọi node có giá trị `v`, dùng node giả, một lần duyệt.

3. **Danh sách palindrome**: kiểm tra danh sách có đọc xuôi ngược như nhau không, `O(1)` bộ nhớ. Gợi ý: tìm giữa, đảo nửa sau, so sánh.

4. **Điểm bắt đầu chu trình**: sau khi Floyd gặp nhau, đưa một con trỏ về `head`, cho cả hai cùng đi một bước, điểm gặp là đầu chu trình. Kiểm chứng với ví dụ `5 -> 3`.

5. **Giao điểm**: hai danh sách nhập vào nhau ở một node. Tìm node đó trong `O(n + m)`, `O(1)` bộ nhớ.

6. **Cộng hai số**: mỗi số lưu ngược trong một danh sách, `2 -> 4 -> 3` là 342. Trả về danh sách của tổng.

7. **Sắp xếp lại**: `1 -> 2 -> 3 -> 4 -> 5` thành `1 -> 5 -> 2 -> 4 -> 3`, tại chỗ.

8. **Deque của riêng bạn**: cài deque bằng danh sách đôi với node canh: `addFirst`, `addLast`, `pollFirst`, `pollLast`, `size`, tất cả `O(1)`.

9. **Lịch sử trình duyệt**: cài `visit(url)`, `back(steps)`, `forward(steps)` bằng danh sách đôi. Visit trang mới thì xóa lịch sử phía trước.

10. **Tìm bug**: đoạn code sau định thêm vào đầu, đảo ngược và in danh sách. Tìm năm vấn đề:

```java
public class Ex10FindBug {
    static class Node { int value; Node next; Node(int v) { value = v; } }
    static Node head;

    static void addFirst(int v) {
        Node n = new Node(v);
        head = n;
        n.next = head;
    }

    static Node reverse(Node head) {
        Node prev = null, cur = head;
        while (cur != null) {
            cur.next = prev;
            prev = cur;
            cur = cur.next;
        }
        return cur;
    }

    public static void main(String[] args) {
        for (int i = 1; i <= 3; i++) addFirst(i);
        LinkedList<Integer> copy = new LinkedList<>();
        for (Node c = head; c != null; c = c.next) copy.add(c.value);
        for (int i = 0; i < copy.size(); i++) System.out.print(copy.get(i) + " ");
        head = reverse(head);
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Node, `head`, `tail`, thêm đầu và cuối, `get(i)` `O(n)`, xóa với node giả.
- Danh sách đôi, node canh, gỡ node `O(1)`, ý tưởng cache LRU, `java.util.LinkedList`.
- Đảo ngược, nhanh và chậm, Floyd, trộn, xóa thứ `n` từ cuối.
- Kết quả đo `LinkedList` và `ArrayList`, chi phí ẩn, khi nào dùng cấu trúc nào.
