# 3. Set và Map

## Mục lục

1. [Ba loại Set](#31-ba-loại-set)
2. [Thao tác tập hợp](#32-thao-tác-tập-hợp)
3. [HashMap hoạt động thế nào](#33-hashmap-hoạt-động-thế-nào)
4. [Hợp đồng equals và hashCode](#34-hợp-đồng-equals-và-hashcode)
5. [Ba loại Map](#35-ba-loại-map)
6. [Method hữu ích của Map](#36-method-hữu-ích-của-map)
7. [Duyệt Map](#37-duyệt-map)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Ba loại Set

`Set` không chứa phần tử trùng. `add` trả về `false` nếu phần tử đã có.

| | `HashSet` | `LinkedHashSet` | `TreeSet` |
|---|---|---|---|
| Bên trong | `HashMap` | `LinkedHashMap` | Cây đỏ đen |
| Thứ tự duyệt | Không đảm bảo | Thứ tự thêm vào | Đã sắp xếp |
| `add`, `contains`, `remove` | `O(1)` | `O(1)` | `O(log n)` |
| Chứa `null` | Một phần tử | Một phần tử | Không |
| Yêu cầu phần tử | `equals`, `hashCode` | `equals`, `hashCode` | `Comparable` hoặc `Comparator` |

```java
Set<String> tags = new HashSet<>();
tags.add("java");
tags.add("spring");
tags.add("java");           // false, không thêm
tags.size();                // 2
```

`TreeSet` có thêm method tìm kiếm theo thứ tự:

```java
TreeSet<Integer> scores = new TreeSet<>(List.of(10, 20, 30));
scores.first();             // 10
scores.floor(25);           // 20: lớn nhất mà nhỏ hơn hoặc bằng 25
scores.ceiling(25);         // 30: nhỏ nhất mà lớn hơn hoặc bằng 25
scores.headSet(20);         // [10]: nhỏ hơn 20
scores.descendingSet();     // [30, 20, 10]
```

Loại trùng nhanh mà giữ thứ tự:

```java
List<String> unique = new ArrayList<>(new LinkedHashSet<>(list));
```

---

## 3.2 Thao tác tập hợp

```java
Set<Integer> a = new HashSet<>(Set.of(1, 2, 3));
Set<Integer> b = Set.of(2, 3, 4);

Set<Integer> union = new HashSet<>(a);
union.addAll(b);            // hợp: [1, 2, 3, 4]

Set<Integer> inter = new HashSet<>(a);
inter.retainAll(b);         // giao: [2, 3]

Set<Integer> diff = new HashSet<>(a);
diff.removeAll(b);          // hiệu: [1]
```

Luôn tạo bản sao trước, vì `addAll`, `retainAll`, `removeAll` **sửa trực tiếp** set gọi chúng.

---

## 3.3 HashMap hoạt động thế nào

`HashMap` là một **mảng các bucket**. Mỗi bucket chứa danh sách các cặp có cùng vị trí.

```text
put("apple", 5):
  1. h = "apple".hashCode()
  2. trộn các bit cao xuống: h ^ (h >>> 16)
  3. index = h & (n - 1)          n là kích thước mảng, luôn là lũy thừa của 2
  4. bucket[index] rỗng -> đặt cặp vào
     bucket[index] có phần tử -> duyệt, phần tử nào equals khóa thì thay giá trị,
                                   không có thì thêm vào cuối

bucket:  [0] -> null
         [1] -> ("apple",5) -> ("grape",3)      va chạm: cùng index
         [2] -> null
         [3] -> ("kiwi",7)
```

`get(key)` làm tương tự: tính `hashCode` để tìm bucket, rồi dùng `equals` để tìm đúng khóa.

| Tham số | Giá trị mặc định | Ý nghĩa |
|---|---|---|
| Dung lượng ban đầu | 16 | Số bucket |
| Load factor | 0,75 | Khi số phần tử vượt 75 phần trăm số bucket thì **gấp đôi** mảng và phân bố lại |
| Ngưỡng chuyển thành cây | 8 | Bucket có từ 8 phần tử và mảng đủ lớn thì danh sách chuyển thành cây đỏ đen |

Độ phức tạp `get`, `put`: **`O(1)`** trung bình. Nếu `hashCode` tệ làm mọi khóa rơi vào cùng bucket thì chậm dần, từ Java 8 tệ nhất là `O(log n)` nhờ cây.

Biết trước số lượng thì khai báo dung lượng để tránh phân bố lại nhiều lần. Từ Java 19 có `HashMap.newHashMap(n)` tính sẵn cho `n` phần tử.

---

## 3.4 Hợp đồng equals và hashCode

Object dùng làm **khóa `HashMap`** hoặc **phần tử `HashSet`** phải tuân thủ:

1. Hai object `equals` nhau thì **bắt buộc** có cùng `hashCode`.
2. Hai object cùng `hashCode` thì **chưa chắc** `equals`, đó là va chạm, được phép.
3. `hashCode` của một object không đổi khi các field dùng trong `equals` không đổi.

Vi phạm quy tắc 1, ghi đè `equals` mà quên `hashCode`:

```java
class Point {
    int x, y;
    @Override public boolean equals(Object o) { ... so x, y ... }
    // quên hashCode: dùng hashCode của Object, theo địa chỉ
}

Set<Point> set = new HashSet<>();
set.add(new Point(1, 2));
set.contains(new Point(1, 2));      // false! hai object rơi vào bucket khác nhau
```

Luôn ghi đè **cả hai**, hoặc dùng record, record tự sinh đúng cả hai:

```java
@Override public int hashCode() { return Objects.hash(x, y); }
```

### Khóa thay đổi được

```java
List<String> key = new ArrayList<>(List.of("a"));
Map<List<String>, Integer> map = new HashMap<>();
map.put(key, 1);
key.add("b");                       // hashCode của key đổi
map.get(key);                       // null: tìm sai bucket
map.size();                         // 1: cặp vẫn nằm đó nhưng không lấy ra được
```

Quy tắc: **khóa của Map phải bất biến**. `String`, wrapper, enum, record với field bất biến là khóa tốt.

---

## 3.5 Ba loại Map

| | `HashMap` | `LinkedHashMap` | `TreeMap` |
|---|---|---|---|
| Thứ tự duyệt | Không đảm bảo | Thứ tự thêm vào, hoặc thứ tự truy cập | Sắp xếp theo khóa |
| `get`, `put` | `O(1)` | `O(1)` | `O(log n)` |
| Khóa `null` | Một khóa | Một khóa | Không |
| Dùng khi | Mặc định | Cần giữ thứ tự, làm cache LRU | Cần khóa có thứ tự, tìm theo khoảng |

```java
Map<String, Integer> tm = new TreeMap<>(Map.of("banana", 6, "apple", 5, "cherry", 6));
// {apple=5, banana=6, cherry=6}
```

Cache LRU bằng `LinkedHashMap`, giữ tối đa 100 phần tử:

```java
Map<String, User> cache = new LinkedHashMap<>(16, 0.75f, true) {    // true: thứ tự truy cập
    @Override
    protected boolean removeEldestEntry(Map.Entry<String, User> eldest) {
        return size() > 100;
    }
};
```

**Không bao giờ dựa vào thứ tự duyệt của `HashMap`**. Thứ tự có thể đổi khi thêm phần tử hoặc giữa các phiên bản Java.

---

## 3.6 Method hữu ích của Map

```java
Map<String, Integer> stock = new HashMap<>();

stock.put("pen", 10);                       // thêm hoặc thay, trả giá trị cũ
stock.get("pen");                           // 10
stock.get("book");                          // null
stock.getOrDefault("book", 0);              // 0
stock.containsKey("pen");                   // true
stock.putIfAbsent("pen", 99);               // không thay vì đã có
stock.remove("pen");
```

Các method từ Java 8 giúp bỏ được nhiều `if`:

```java
// đếm số lần xuất hiện
Map<String, Integer> count = new HashMap<>();
for (String w : words) {
    count.merge(w, 1, Integer::sum);        // chưa có thì đặt 1, có rồi thì cộng 1
}

// nhóm theo khóa
Map<String, List<Order>> byCustomer = new HashMap<>();
for (Order o : orders) {
    byCustomer.computeIfAbsent(o.getCustomer(), k -> new ArrayList<>()).add(o);
}

// cập nhật nếu có
stock.computeIfPresent("pen", (k, v) -> v - 1);
stock.replaceAll((k, v) -> v * 2);
```

So với cách cũ:

```java
if (count.containsKey(w)) {
    count.put(w, count.get(w) + 1);
} else {
    count.put(w, 1);
}
```

---

## 3.7 Duyệt Map

```java
for (Map.Entry<String, Integer> e : stock.entrySet()) {     // cách hiệu quả nhất
    System.out.println(e.getKey() + " = " + e.getValue());
}

stock.forEach((k, v) -> System.out.println(k + " = " + v));

for (String k : stock.keySet()) { }                         // chỉ cần khóa
for (Integer v : stock.values()) { }                        // chỉ cần giá trị
```

Tránh duyệt `keySet()` rồi gọi `get(k)`: mỗi lần `get` phải tính lại vị trí, chậm hơn duyệt `entrySet()`.

`keySet()`, `values()`, `entrySet()` là **view**: xóa phần tử từ view là xóa trong map.

```java
stock.values().removeIf(v -> v == 0);       // xóa mọi sản phẩm hết hàng
stock.entrySet().removeIf(e -> e.getKey().startsWith("tmp"));
```

---

## 3.8 Câu hỏi ôn tập

1. So sánh `HashSet`, `LinkedHashSet`, `TreeSet`.
2. Tính hợp, giao, hiệu của hai set thế nào?
3. Mô tả các bước của `HashMap.put`.
4. Load factor là gì? Giá trị mặc định?
5. Nêu hợp đồng giữa `equals` và `hashCode`. Quên `hashCode` thì sao?
6. Vì sao khóa của `Map` phải bất biến?
7. Khi nào dùng `TreeMap`, khi nào dùng `LinkedHashMap`?
8. Đếm số lần xuất hiện của từ bằng `merge` thế nào?
9. Vì sao duyệt `entrySet()` tốt hơn duyệt `keySet()` rồi `get`?
