# 3. HashMap trong Java

## Mục lục

1. [Các hằng số bên trong](#31-các-hằng-số-bên-trong)
2. [Tăng dung lượng thật](#32-tăng-dung-lượng-thật)
3. [Hàm băm tệ và cây đỏ đen](#33-hàm-băm-tệ-và-cây-đỏ-đen)
4. [Thứ tự duyệt](#34-thứ-tự-duyệt)
5. [API hữu ích](#35-api-hữu-ích)
6. [Giá trị null và map bất biến](#36-giá-trị-null-và-map-bất-biến)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Các hằng số bên trong

Đọc bằng reflection trên Java 17, kết quả thật:

```text
DEFAULT_INITIAL_CAPACITY=16
DEFAULT_LOAD_FACTOR=0.75
TREEIFY_THRESHOLD=8
UNTREEIFY_THRESHOLD=6
MIN_TREEIFY_CAPACITY=64
```

| Hằng số | Ý nghĩa |
|---|---|
| 16 | Số bucket ban đầu, luôn là lũy thừa của 2 |
| 0,75 | Hệ số tải tối đa trước khi tăng dung lượng |
| 8 | Bucket dài từ ngưỡng này thì chuyển danh sách thành cây |
| 6 | Cây ngắn lại tới ngưỡng này thì chuyển về danh sách |
| 64 | Bảng phải có ít nhất ngần này bucket mới chuyển sang cây, nhỏ hơn thì tăng dung lượng trước |

Vì số bucket là lũy thừa của 2, `HashMap` tính chỉ số bằng `hash & (n - 1)` thay cho phép chia, sau khi trộn 16 bit cao vào 16 bit thấp: `h ^ (h >>> 16)`. Kết quả thật với 16 bucket:

```text
HashMap bucket of apple=1 banana=0 Aa=0 BB=0
```

---

## 3.2 Tăng dung lượng thật

Đọc kích thước mảng `table` bằng reflection trong khi thêm 100 phần tử, kết quả thật:

```text
size 1 -> cap 16; size 13 -> cap 32; size 25 -> cap 64; size 49 -> cap 128; size 97 -> cap 256;
```

- Mảng chỉ được tạo khi `put` lần đầu.
- Phần tử thứ 13 vượt `16 * 0,75 = 12` nên nhân đôi.
- Biết trước số phần tử thì tạo sẵn đủ chỗ. Nhưng tham số của constructor là **dung lượng**, không phải số phần tử. Kết quả thật khi thêm 1000 phần tử:

```text
new HashMap<>(1000): capacity 2048, resizes 1
new HashMap<>(1334): capacity 2048, resizes 0
```

`new HashMap<>(1000)` cho 1024 bucket, ngưỡng là 768, nên vẫn tăng dung lượng một lần. Muốn chứa `n` phần tử không tăng lần nào, truyền `n * 4 / 3 + 1`.

---

## 3.3 Hàm băm tệ và cây đỏ đen

Ba loại khóa, cùng 20 000 lần `put` rồi 20 000 lần `containsKey`. Kết quả thật hai lần chạy:

```text
n=20000 put+get: good hash 6 ms, constant hash 12489 ms, constant hash + Comparable 22 ms
n=20000 put+get: good hash 14 ms, constant hash 12192 ms, constant hash + Comparable 32 ms
```

| Khóa | `hashCode` | Điều xảy ra |
|---|---|---|
| Tốt | `Integer.hashCode(v)` | Rải đều, `O(1)` |
| Hằng số | `return 42` | Mọi khóa chung một bucket |
| Hằng số và `Comparable` | `return 42` | Chung bucket, nhưng bucket thành cây sắp xếp theo `compareTo` |

Từ Java 8, bucket dài được chuyển thành cây đỏ đen, tìm trong `O(log n)` thay vì `O(n)`. Nhưng cây chỉ tìm nhanh khi so sánh được thứ tự hai khóa. Khóa không cài `Comparable` và không phân biệt được bằng cách khác thì vẫn phải duyệt gần hết, nên chậm hơn khóa tốt khoảng hai nghìn lần.

Bài học: hàm băm tệ là lỗi nghiêm trọng. Cây chỉ là lưới an toàn, không thay được `hashCode` tốt.

---

## 3.4 Thứ tự duyệt

Thêm `pear`, `apple`, `fig`, `banana`. Kết quả thật:

```text
HashMap [banana, apple, pear, fig] | LinkedHashMap [pear, apple, fig, banana] | TreeMap [apple, banana, fig, pear]
```

| Class | Thứ tự | Thao tác |
|---|---|---|
| `HashMap` | Theo bucket, coi như không có thứ tự | `O(1)` |
| `LinkedHashMap` | Thứ tự thêm, hoặc thứ tự truy cập | `O(1)`, thêm một danh sách đôi |
| `TreeMap` | Khóa tăng dần | `O(log n)` |

Đừng viết code, test, hay API dựa vào thứ tự của `HashMap`: thứ tự có thể đổi khi tăng dung lượng hoặc đổi phiên bản Java.

---

## 3.5 API hữu ích

```java
cnt.merge(w, 1, Integer::sum);                                    // đếm
byLen.computeIfAbsent(w.length(), x -> new ArrayList<>()).add(w); // nhóm
cnt.getOrDefault("cow", 0);                                       // giá trị mặc định
```

Kết quả thật:

```text
merge count: {and=2, bird=1, cat=1, dog=1, the=3}
computeIfAbsent group: {1=[c], 2=[go, js], 4=[java, rust]}
getOrDefault missing: 0, get missing: null
```

Các method này thay cho mẫu `if (map.containsKey(k)) ... else ...`, ngắn hơn và chỉ tìm bucket một lần.

---

## 3.6 Giá trị null và map bất biến

Kết quả thật:

```text
HashMap null value: containsKey=true get=null
Map.of put: UnsupportedOperationException
```

- `HashMap` cho phép giá trị `null`, nên `get` trả `null` không phân biệt được "không có khóa" và "khóa có giá trị null". Dùng `containsKey` khi cần phân biệt, tốt hơn là không lưu `null`.
- `Map.of` tạo map bất biến, mọi thao tác sửa ném ngoại lệ.

---

## 3.7 Câu hỏi ôn tập

1. Kể năm hằng số bên trong `HashMap` và ý nghĩa.
2. Vì sao số bucket luôn là lũy thừa của 2?
3. Phần tử thứ mấy làm `HashMap` mặc định tăng từ 16 lên 32 bucket?
4. Vì sao khóa có `hashCode` hằng số nhưng cài `Comparable` lại nhanh hơn nhiều khóa không cài?
5. So sánh thứ tự duyệt của `HashMap`, `LinkedHashMap`, `TreeMap`.
6. Viết code đếm tần suất từ bằng `merge` và nhóm theo độ dài bằng `computeIfAbsent`.
7. Vì sao `get` trả `null` chưa chắc là không có khóa?
