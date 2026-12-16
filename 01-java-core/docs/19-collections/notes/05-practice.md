# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với jshell](#54-thử-nhanh-với-jshell)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.javacore.collections`, chia thành hai package con:

```text
src/main/java/com/backend/javacore/
├── ...
├── generics/
└── collections/
    ├── theory/
    │   ├── ListDemo.java
    │   ├── IterationDemo.java
    │   ├── SetDemo.java
    │   ├── MapDemo.java
    │   ├── HashCodeContract.java
    │   └── QueueDemo.java
    └── exercises/
        ├── Ex01Todo.java
        ├── Ex02RemoveDuplicates.java
        ├── Ex03WordCount.java
        ├── Ex04GroupOrders.java
        ├── Ex05Brackets.java
        ├── Ex06TopK.java
        ├── Ex07LruCache.java
        ├── Ex08Leaderboard.java
        ├── Ex09FastLookup.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `ListDemo.java` | Ghi chú 2 | Thao tác cơ bản, `Arrays.asList` và `List.of` khác nhau, sắp xếp bằng `Comparator` nhiều tiêu chí |
| `IterationDemo.java` | Ghi chú 2 | `ConcurrentModificationException`, ba cách xóa đúng, bẫy xóa phần tử áp chót |
| `SetDemo.java` | Ghi chú 3 | Ba loại set và thứ tự duyệt, hợp, giao, hiệu, method của `TreeSet` |
| `MapDemo.java` | Ghi chú 3 | `getOrDefault`, `merge`, `computeIfAbsent`, duyệt `entrySet`, ba loại map |
| `HashCodeContract.java` | Ghi chú 3 | Class quên `hashCode` làm `contains` sai, khóa thay đổi được làm mất phần tử |
| `QueueDemo.java` | Ghi chú 4 | `ArrayDeque` làm queue và stack, `PriorityQueue` với `Comparator`, `unmodifiableList` và `copyOf` |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `UnsupportedOperationException` | Sửa list từ `List.of`, `Arrays.asList`, `unmodifiableList` | `new ArrayList<>(...)` |
| `ConcurrentModificationException` | Sửa collection khi đang duyệt for-each | `removeIf`, `iterator.remove()` |
| `NullPointerException` với `List.of` | Chứa hoặc tìm `null` | Dùng `ArrayList` nếu cần `null` |
| `IndexOutOfBoundsException` | Chỉ số ngoài `0` tới `size() - 1` | Kiểm tra `size()` |
| `contains` trả `false` dù có phần tử bằng | Thiếu `equals` hoặc `hashCode` | Ghi đè cả hai, hoặc dùng record |
| Mất phần tử trong `HashMap` | Khóa bị sửa sau khi `put` | Dùng khóa bất biến |
| `ClassCastException: cannot be cast to Comparable` | `TreeSet`, `TreeMap`, `sort` với class không `Comparable` | Cài đặt `Comparable` hoặc truyền `Comparator` |
| Thứ tự in ra thay đổi | Dựa vào thứ tự `HashMap`, `HashSet` | `LinkedHashMap` hoặc `TreeMap` |
| Chương trình chậm với dữ liệu lớn | `list.contains` trong vòng lặp | Chuyển sang `HashSet` |
| Dữ liệu sai khi nhiều request | `HashMap` dùng chung trong bean | `ConcurrentHashMap` |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> var fixed = java.util.Arrays.asList("a", "b")
jshell> fixed.set(0, "z")
jshell> fixed.add("c")
jshell> java.util.List.of("a", null)
jshell> var nums = new java.util.ArrayList<>(java.util.List.of(1, 2, 3, 4))
jshell> for (Integer x : nums) if (x == 2) nums.remove(x);
jshell> nums.removeIf(x -> x % 2 == 0); nums
jshell> var count = new java.util.HashMap<String, Integer>()
jshell> for (String w : "a b a c a b".split(" ")) count.merge(w, 1, Integer::sum);
jshell> count
jshell> new java.util.TreeMap<>(count)
jshell> var pq = new java.util.PriorityQueue<>(java.util.List.of(5, 1, 3))
jshell> pq
jshell> pq.poll()
jshell> var ts = new java.util.TreeSet<>(java.util.List.of(10, 20, 30))
jshell> ts.floor(25)
```

Chú ý `pq` in ra không theo thứ tự tăng dần, nhưng `poll` thì có.

---

## 5.5 Bài tập

1. **Danh sách việc**: chương trình console thêm, xóa, đánh dấu xong, liệt kê công việc bằng `ArrayList<Task>`. Xóa mọi việc đã xong bằng `removeIf`.

2. **Loại trùng**: loại phần tử trùng khỏi `List<String>` theo ba cách: giữ thứ tự, sắp xếp, không cần thứ tự. Đo thời gian với một triệu phần tử.

3. **Đếm từ**: đọc một đoạn văn, đếm số lần xuất hiện mỗi từ không phân biệt hoa thường, in mười từ xuất hiện nhiều nhất.

4. **Nhóm đơn hàng**: cho `List<Order>`, tạo `Map<String, List<Order>>` theo khách hàng bằng `computeIfAbsent`, rồi tính tổng tiền mỗi khách.

5. **Dấu ngoặc**: kiểm tra chuỗi chứa `()[]{}` có hợp lệ không bằng `ArrayDeque`.

6. **Top k**: tìm k số lớn nhất trong mảng một triệu số bằng `PriorityQueue`, so sánh thời gian với sắp xếp cả mảng.

7. **Cache LRU**: viết `LruCache<K, V>` bằng `LinkedHashMap`, sức chứa cố định. Viết các trường hợp thử chứng minh phần tử ít dùng nhất bị loại.

8. **Bảng xếp hạng**: dùng `TreeMap<Integer, List<String>>` lưu điểm và người chơi. Tìm người có điểm cao nhất, người ngay trên và ngay dưới một điểm cho trước.

9. **Tra cứu nhanh**: cho 100 nghìn đơn hàng và 50 nghìn id đã thanh toán. Đếm đơn đã thanh toán bằng `List.contains`, rồi bằng `HashSet.contains`. So sánh thời gian.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
class Product {
    String code;
    Product(String code) { this.code = code; }
    @Override public boolean equals(Object o) {
        return o instanceof Product p && code.equals(p.code);
    }
}

List<String> names = List.of("An", "Bình");
names.add("Chi");

Set<Product> set = new HashSet<>();
set.add(new Product("P1"));
System.out.println(set.contains(new Product("P1")));

List<Integer> ids = new ArrayList<>(List.of(1, 2, 3, 4));
for (Integer id : ids) if (id % 2 == 0) ids.remove(id);

Stack<Integer> stack = new Stack<>();
Map<String, Integer> m = new HashMap<>();
int v = m.get("x");
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Cây interface, `List`, `Set`, `Queue`, `Map` khác nhau thế nào và chọn cái nào.
- Collection bất biến từ `List.of`, `copyOf`, `toList`.
- `ArrayList` bên trong, tăng dung lượng, độ phức tạp, so với `LinkedList`.
- `Arrays.asList` và `List.of`.
- `ConcurrentModificationException` và cách xóa đúng khi duyệt.
- Sắp xếp với `Comparator` nhiều tiêu chí.
- `HashMap` hoạt động thế nào, hợp đồng `equals` và `hashCode`, khóa bất biến.
- `merge`, `computeIfAbsent`, duyệt `entrySet`.
- `ArrayDeque` làm queue và stack, `PriorityQueue`.
- View chỉ đọc và bản sao, collection cho nhiều thread.
