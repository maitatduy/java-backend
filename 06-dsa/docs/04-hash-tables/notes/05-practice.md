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

Đặt code của phần này trong package `com.backend.dsa.hashing`:

```text
src/main/java/com/backend/dsa/
├── introduction/
├── arrays/
├── linkedlist/
├── stackqueue/
└── hashing/
    ├── theory/
    │   ├── MyHashMap.java
    │   ├── HashDemo.java
    │   └── HashPerf.java
    └── exercises/
        ├── Ex01FirstUniqueChar.java
        ├── Ex02ContainsDuplicateWithinK.java
        ├── Ex03SubarraySumK.java
        ├── Ex04LongestConsecutive.java
        ├── Ex05IsomorphicStrings.java
        ├── Ex06MyHashMapRemove.java
        ├── Ex07OpenAddressing.java
        ├── Ex08JoinOrdersUsers.java
        ├── Ex09TopKFrequent.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `MyHashMap.java` | Ghi chú 1 | Bucket nối chuỗi, `get`, `put` ghi đè, in bucket trước và sau khi tăng dung lượng |
| `HashDemo.java` | Ghi chú 2 và 3 | Xung đột `Aa` và `BB`, thiếu `hashCode`, khóa bị sửa, `record`, dung lượng thật, thứ tự duyệt, `merge`, `computeIfAbsent` |
| `HashPerf.java` | Ghi chú 3 và 4 | Hàm băm tốt và tệ, `ArrayList` so với `HashSet` và `TreeSet`, hai số có tổng, nhóm đảo chữ, LRU |

`HashDemo.java` đọc trường riêng của `HashMap` nên cần chạy với `--add-opens`, xem mục 5.4.

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `HashSet` chứa hai object "bằng nhau" | Có `equals`, thiếu `hashCode` | Viết cả hai, hoặc dùng `record` |
| Đã `put` mà `get` trả `null` | Sửa trường của khóa sau khi `put` | Khóa bất biến |
| `HashMap` chậm bất thường | `hashCode` trả hằng số hoặc ít giá trị khác nhau | Dùng mọi trường của `equals` trong `hashCode` |
| Test lúc qua lúc trượt khi so sánh chuỗi in ra | Dựa vào thứ tự của `HashMap` | `LinkedHashMap`, `TreeMap`, hoặc so sánh không theo thứ tự |
| `NullPointerException` khi cộng giá trị | `map.get(k) + 1` khi chưa có khóa | `merge` hoặc `getOrDefault` |
| `UnsupportedOperationException` | Sửa map tạo bằng `Map.of` | `new HashMap<>(Map.of(...))` |
| `ConcurrentModificationException` | Xóa khỏi map trong vòng for-each | `entrySet().removeIf(...)` hoặc `Iterator.remove` |
| Dữ liệu sai khi nhiều luồng ghi | `HashMap` không an toàn luồng | `ConcurrentHashMap` |
| Tạo `new HashMap<>(n)` vẫn tăng dung lượng | Tham số là dung lượng, không phải số phần tử | `n * 4 / 3 + 1` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java MyHashMap.java
java --add-opens java.base/java.util=ALL-UNNAMED HashDemo.java
java HashPerf.java
```

---

## 5.5 Bài tập

1. **Ký tự đầu tiên không lặp**: `"leetcode"` cho chỉ số 0, `"loveleetcode"` cho 2.

2. **Trùng lặp trong khoảng k**: có hai chỉ số `i`, `j` với `a[i] == a[j]` và `|i - j| <= k` không? Dùng `Map` giá trị tới chỉ số gần nhất.

3. **Số mảng con có tổng bằng k**: `[1, 1, 1]` với `k = 2` cho 2. Kết hợp tổng tiền tố của phần 01 với `Map` đếm.

4. **Dãy liên tiếp dài nhất**: `[100, 4, 200, 1, 3, 2]` cho 4, chạy `O(n)` bằng `HashSet`, chỉ bắt đầu đếm từ số không có số liền trước.

5. **Chuỗi đẳng cấu**: `"egg"` và `"add"` đẳng cấu, `"foo"` và `"bar"` không. Cần hai map hai chiều.

6. **Thêm remove cho MyHashMap**: gỡ node khỏi bucket như gỡ node ở phần 02. Viết test xóa node đầu, giữa, cuối bucket.

7. **Địa chỉ mở**: cài bảng băm thăm dò tuyến tính. Vì sao không được đặt ô bị xóa về `null`? Gợi ý: đánh dấu đã xóa.

8. **Ghép đơn hàng với người dùng**: cho `List<Order>` có `userId` và `List<User>`. Viết bản vòng lặp lồng và bản dựng `Map` trước, đo với 20 000 phần tử mỗi danh sách.

9. **k phần tử xuất hiện nhiều nhất**: đếm bằng `HashMap`, rồi lấy `k` phần tử bằng `PriorityQueue` của phần 03. Độ phức tạp?

10. **Tìm bug**: đoạn code sau loại trùng và đếm sản phẩm. Tìm năm vấn đề:

```java
public class Ex10FindBug {
    static class Product {
        String sku;
        Product(String sku) { this.sku = sku; }
        @Override public boolean equals(Object o) { return o instanceof Product p && p.sku.equals(sku); }
    }

    public static void main(String[] args) {
        Set<Product> unique = new HashSet<>(List.of(new Product("A1"), new Product("A1")));
        System.out.println(unique.size());

        Map<String, Integer> count = new HashMap<>();
        for (String sku : List.of("A1", "B2", "A1")) count.put(sku, count.get(sku) + 1);

        Product p = new Product("C3");
        Map<Product, Integer> stock = new HashMap<>();
        stock.put(p, 5);
        p.sku = "C4";

        for (String k : count.keySet()) if (count.get(k) == 0) count.remove(k);
        System.out.println(count);
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Hàm băm, bucket, xung đột, nối chuỗi, hệ số tải, tăng dung lượng.
- Hợp đồng `equals` và `hashCode`, hậu quả khi thiếu `hashCode` hoặc sửa khóa.
- Hằng số bên trong `HashMap`, chuyển sang cây, thứ tự duyệt, `merge`, `computeIfAbsent`.
- Hai số có tổng, nhóm đảo chữ, LRU bằng `LinkedHashMap`, ứng dụng trong backend.
