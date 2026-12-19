# 4. LinkedList hay ArrayList

## Mục lục

1. [Đo thật](#41-đo-thật)
2. [Vì sao gọi get theo chỉ số trong vòng lặp tệ như vậy](#42-vì-sao-gọi-get-theo-chỉ-số-trong-vòng-lặp-tệ-như-vậy)
3. [Chi phí ẩn của LinkedList](#43-chi-phí-ẩn-của-linkedlist)
4. [Khi nào dùng cấu trúc nào](#44-khi-nào-dùng-cấu-trúc-nào)
5. [Câu hỏi ôn tập](#45-câu-hỏi-ôn-tập)

---

## 4.1 Đo thật

Đã khởi động JIT, mỗi danh sách 100 000 phần tử, kết quả thật:

```text
add(0, x) x 100000: ArrayList 844 ms, LinkedList 2 ms
get(i) loop:          ArrayList 12 ms, LinkedList 10128 ms
for-each loop:        ArrayList 11 ms, LinkedList 25 ms
```

| Thao tác | Thắng | Vì sao |
|---|---|---|
| Thêm vào đầu | `LinkedList`, khoảng 400 lần | `ArrayList` dời mọi phần tử, `O(n)` mỗi lần |
| `get(i)` trong vòng lặp | `ArrayList`, gần 1000 lần | `LinkedList.get(i)` đi từ đầu, cả vòng thành `O(n^2)` |
| Duyệt for-each | `ArrayList`, khoảng 2 lần | Cùng `O(n)`, nhưng mảng liên tiếp đọc nhanh hơn |

---

## 4.2 Vì sao gọi get theo chỉ số trong vòng lặp tệ như vậy

```java
for (int i = 0; i < list.size(); i++) sum += list.get(i);
```

Với `LinkedList`, mỗi `get(i)` đi từ đầu hoặc cuối tới vị trí `i`. Tổng số bước khoảng `n^2 / 4`, với `n = 100 000` là hàng tỉ bước. Viết `for (int x : list)` thì dùng iterator, mỗi bước chỉ sang node kế, tổng `O(n)`.

Đoạn code nhận tham số kiểu `List` không biết bên trong là `ArrayList` hay `LinkedList`. Vì vậy với `List` bất kỳ, nên duyệt bằng for-each hoặc iterator thay vì `get(i)`.

---

## 4.3 Chi phí ẩn của LinkedList

Big-O như nhau chưa chắc nhanh như nhau, như dòng for-each ở trên:

| Yếu tố | `ArrayList` | `LinkedList` |
|---|---|---|
| Vị trí trong bộ nhớ | Liên tiếp, CPU đọc trước vào cache | Rải rác, mỗi node một chỗ |
| Bộ nhớ mỗi phần tử | Một tham chiếu trong mảng | Object node: phần đầu object, `prev`, `next`, `item` |
| Áp lực lên GC | Một mảng lớn | Một object mỗi phần tử |

Trên thực tế `ArrayList` thắng ở hầu hết mọi trường hợp, **kể cả chèn vào giữa**. Đo `add(list.size() / 2, x)` lặp lại, kết quả thật:

```text
add(size/2) x 10000: ArrayList 4 ms, LinkedList 101 ms
add(size/2) x 50000: ArrayList 96 ms, LinkedList 3170 ms
```

Cả hai đều `O(n)` mỗi lần chèn: `ArrayList` phải dời nửa mảng, `LinkedList` phải đi bộ tới giữa. Nhưng chép một khối bộ nhớ liên tiếp nhanh hơn nhiều so với nhảy qua hàng chục nghìn node rải rác. "Chèn giữa thì dùng `LinkedList`" là lời khuyên sai, trừ khi đã đứng sẵn ở vị trí đó với một iterator.

---

## 4.4 Khi nào dùng cấu trúc nào

| Nhu cầu | Nên dùng |
|---|---|
| Danh sách thông thường, truy cập theo vị trí | `ArrayList` |
| Thêm và lấy ở hai đầu: queue, stack, deque | `ArrayDeque`, phần 03 |
| Xóa nhiều phần tử trong khi duyệt danh sách rất lớn | `LinkedList` với `Iterator.remove`, hoặc `removeIf` trên `ArrayList` |
| Cache LRU | `LinkedHashMap`, hoặc tự ghép `HashMap` với danh sách đôi |
| Học thuật toán, phỏng vấn | Tự cài đặt node để luyện thao tác con trỏ |

Trong code Java hiện đại, `LinkedList` hiếm khi là lựa chọn tốt nhất. Giá trị lớn của danh sách liên kết là **ý tưởng**: node và con trỏ là nền tảng của cây, đồ thị, bảng băm dùng chuỗi, cache LRU.

---

## 4.5 Câu hỏi ôn tập

1. Thao tác nào `LinkedList` thắng rõ? Thao tác nào thua rõ?
2. Vì sao vòng `get(i)` trên `LinkedList` là `O(n^2)`?
3. Với tham số kiểu `List`, nên duyệt thế nào?
4. Cùng `O(n)` nhưng vì sao duyệt `ArrayList` vẫn nhanh hơn?
5. Kể ba chi phí ẩn của `LinkedList`.
6. Cần queue hoặc stack thì dùng class nào?
7. Giá trị lớn nhất của việc học danh sách liên kết là gì?
