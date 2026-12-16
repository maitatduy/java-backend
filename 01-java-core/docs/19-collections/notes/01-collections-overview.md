# 1. Tổng quan Collections Framework

## Mục lục

1. [Collections Framework là gì](#11-collections-framework-là-gì)
2. [Cây interface](#12-cây-interface)
3. [Interface Collection](#13-interface-collection)
4. [Chọn cấu trúc dữ liệu](#14-chọn-cấu-trúc-dữ-liệu)
5. [Collection bất biến](#15-collection-bất-biến)
6. [Collection, Collections và mảng](#16-collection-collections-và-mảng)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Collections Framework là gì

Mảng có kích thước **cố định** và ít thao tác. Trong thực tế cần nhiều hơn: danh sách tự lớn lên, tập không trùng, bảng tra cứu theo khóa, hàng đợi.

**Collections Framework** trong `java.util` gồm:

| Thành phần | Ví dụ |
|---|---|
| **Interface**: định nghĩa thao tác | `List`, `Set`, `Map`, `Queue` |
| **Cài đặt**: cấu trúc dữ liệu cụ thể | `ArrayList`, `HashSet`, `HashMap`, `ArrayDeque` |
| **Thuật toán**: method tiện ích | `Collections.sort`, `Collections.max` |

Nguyên tắc học ở phần 12: **khai báo bằng interface, tạo bằng cài đặt**:

```java
List<String> names = new ArrayList<>();
Map<Long, User> users = new HashMap<>();
Set<String> tags = new HashSet<>();
```

---

## 1.2 Cây interface

```text
                   Iterable
                      |
                  Collection                          Map
         /            |            \               /       \
      List           Set           Queue      HashMap    SortedMap
       |          /       \          |           |           |
   ArrayList  HashSet   SortedSet  Deque   LinkedHashMap  TreeMap
   LinkedList    |          |        |
          LinkedHashSet  TreeSet  ArrayDeque
                                  PriorityQueue (Queue)
```

| Interface | Đặc điểm | Cài đặt chính |
|---|---|---|
| `List` | Có **thứ tự**, cho **trùng**, truy cập theo **chỉ số** | `ArrayList`, `LinkedList` |
| `Set` | **Không trùng** | `HashSet`, `LinkedHashSet`, `TreeSet` |
| `Queue` | Lấy ra theo thứ tự xử lý | `ArrayDeque`, `PriorityQueue` |
| `Deque` | Thêm và lấy ở **cả hai đầu** | `ArrayDeque`, `LinkedList` |
| `Map` | Cặp **khóa và giá trị**, khóa không trùng | `HashMap`, `LinkedHashMap`, `TreeMap` |

`Map` **không** kế thừa `Collection`, vì mỗi phần tử là một cặp chứ không phải một giá trị đơn.

---

## 1.3 Interface Collection

Method chung cho mọi `List`, `Set`, `Queue`:

| Method | Ý nghĩa |
|---|---|
| `add(e)`, `addAll(c)` | Thêm |
| `remove(o)`, `removeAll(c)`, `removeIf(pred)` | Xóa |
| `retainAll(c)` | Chỉ giữ phần tử có trong `c` |
| `contains(o)`, `containsAll(c)` | Kiểm tra có chứa |
| `size()`, `isEmpty()` | Kích thước |
| `clear()` | Xóa hết |
| `iterator()` | Lấy iterator để duyệt |
| `stream()` | Tạo stream, học ở phần 21 |
| `toArray()` | Chuyển sang mảng |

`contains` và `remove(Object)` dựa vào **`equals`**. Class không ghi đè `equals` thì `contains` so sánh theo tham chiếu, thường cho kết quả sai.

Mọi `Collection` đều là `Iterable`, nên dùng được vòng lặp for-each:

```java
for (String name : names) {
    System.out.println(name);
}
names.forEach(System.out::println);
```

---

## 1.4 Chọn cấu trúc dữ liệu

```text
Cần cặp khóa và giá trị?
├── Có  -> Map
│        ├── Không cần thứ tự          -> HashMap
│        ├── Giữ thứ tự thêm vào       -> LinkedHashMap
│        └── Sắp xếp theo khóa          -> TreeMap
└── Không
     ├── Không cho trùng? -> Set
     │        ├── Không cần thứ tự     -> HashSet
     │        ├── Giữ thứ tự thêm vào  -> LinkedHashSet
     │        └── Sắp xếp               -> TreeSet
     ├── Xử lý theo thứ tự vào ra? -> Queue, Deque
     │        ├── FIFO hoặc LIFO        -> ArrayDeque
     │        └── Theo độ ưu tiên       -> PriorityQueue
     └── Còn lại -> List
              └── Gần như luôn là ArrayList
```

Trong thực tế backend, phần lớn code chỉ dùng **`ArrayList`**, **`HashMap`** và **`HashSet`**. Các cấu trúc khác dùng khi có nhu cầu cụ thể.

---

## 1.5 Collection bất biến

Từ Java 9, method factory tạo collection **bất biến**:

```java
List<String> roles = List.of("ADMIN", "USER");
Set<Integer> primes = Set.of(2, 3, 5, 7);
Map<String, Integer> ports = Map.of("http", 80, "https", 443);
Map<String, Integer> big = Map.ofEntries(Map.entry("a", 1), Map.entry("b", 2));

roles.add("GUEST");     // UnsupportedOperationException
```

Đặc điểm của collection từ `of`:

| Đặc điểm | Chi tiết |
|---|---|
| Không sửa được | `add`, `remove`, `set`, `put` ném `UnsupportedOperationException` |
| Không chứa `null` | `List.of("a", null)` ném NPE. Cả `contains(null)` cũng ném NPE |
| `Set.of`, `Map.of` không nhận trùng | `Set.of(1, 1)` ném `IllegalArgumentException` |
| Thứ tự duyệt `Set.of`, `Map.of` | Không đảm bảo, có thể khác giữa các lần chạy |
| `Map.of` | Tối đa 10 cặp, nhiều hơn dùng `Map.ofEntries` |

Từ Java 10, `List.copyOf`, `Set.copyOf`, `Map.copyOf` tạo bản sao bất biến của collection có sẵn.

Từ Java 16, `stream.toList()` trả về list bất biến.

Ưu tiên collection bất biến khi không cần sửa: an toàn khi chia sẻ, an toàn giữa các thread, không bị sửa nhầm.

---

## 1.6 Collection, Collections và mảng

| Tên | Là gì |
|---|---|
| `Collection` | **Interface** gốc của `List`, `Set`, `Queue` |
| `Collections` | **Class tiện ích** chứa method `static`: `sort`, `max`, `unmodifiableList`, `emptyList` |
| `Arrays` | Class tiện ích cho **mảng**: `sort`, `asList`, `toString` |

So sánh mảng và `ArrayList`:

| | Mảng | `ArrayList` |
|---|---|---|
| Kích thước | Cố định | Tự lớn lên |
| Chứa primitive | Có | Không, dùng wrapper |
| Thao tác sẵn | Ít | Nhiều |
| Generics | Không kết hợp tốt | Có |
| Hiệu năng | Nhanh nhất | Gần bằng |

Chuyển đổi qua lại:

```java
String[] arr = {"a", "b"};
List<String> list = new ArrayList<>(Arrays.asList(arr));    // list sửa được
List<String> fixed = List.of(arr);                          // bất biến
String[] back = list.toArray(new String[0]);
String[] back2 = list.toArray(String[]::new);               // Java 11
```

---

## 1.7 Câu hỏi ôn tập

1. Collections Framework gồm những thành phần nào?
2. `List`, `Set`, `Queue`, `Map` khác nhau thế nào?
3. Vì sao `Map` không kế thừa `Collection`?
4. `contains` dựa vào method nào của phần tử?
5. Cần lưu tag không trùng và giữ thứ tự thêm vào thì dùng gì?
6. Nêu bốn đặc điểm của `List.of`.
7. `Collection` và `Collections` khác nhau thế nào?
8. Chuyển `List<String>` sang `String[]` thế nào?
