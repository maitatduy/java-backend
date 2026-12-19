# 3. Cây cân bằng và TreeMap

## Mục lục

1. [Cây tự cân bằng](#31-cây-tự-cân-bằng)
2. [Chiều cao đo thật của TreeMap](#32-chiều-cao-đo-thật-của-treemap)
3. [API điều hướng](#33-api-điều-hướng)
4. [TreeMap hay HashMap](#34-treemap-hay-hashmap)
5. [B-tree trong cơ sở dữ liệu](#35-b-tree-trong-cơ-sở-dữ-liệu)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Cây tự cân bằng

Cây tự cân bằng sau mỗi lần thêm hoặc xóa sẽ **xoay** vài node để giữ chiều cao `O(log n)` với mọi thứ tự dữ liệu.

```text
xoay trái quanh 10:

  10                 20
    \               /  \
     20     ──►   10    30
       \
        30
```

| Loại | Cách giữ cân bằng | Dùng ở |
|---|---|---|
| Cây AVL | Chiều cao hai cây con lệch tối đa 1 | Sách giáo khoa, một số thư viện |
| Cây đỏ đen | Tô màu node, ràng buộc màu trên mọi đường đi | `TreeMap`, `TreeSet`, bucket dài của `HashMap` ở phần 04 |
| B-tree | Mỗi node chứa nhiều khóa | Index của cơ sở dữ liệu, mục 3.5 |

Không cần tự cài cây đỏ đen khi làm backend. Cần biết nó bảo đảm `O(log n)` và biết dùng `TreeMap`.

---

## 3.2 Chiều cao đo thật của TreeMap

Thêm 100 000 khóa **tăng dần**, đúng trường hợp làm BST ở ghi chú 2 cao 100 000. Đọc cây bên trong `TreeMap` bằng reflection, kết quả thật:

```text
TreeMap 100000 sorted inserts: red-black tree height 31
```

Cây đỏ đen bảo đảm chiều cao không quá khoảng `2 log2 n`, ở đây khoảng 33. Đo được 31.

---

## 3.3 API điều hướng

`TreeMap` không chỉ tra chính xác mà còn trả lời "gần nhất", "trong khoảng". Bảng giá theo bậc:

```java
TreeMap<Integer, String> prices = new TreeMap<>(Map.of(100, "basic", 250, "standard", 500, "pro", 1000, "enterprise"));
```

Kết quả thật:

```text
floorKey(300)=250 ceilingKey(300)=500 floorKey(50)=null headMap(500)=[100, 250] subMap(200,true,600,true)=[250, 500] firstEntry=100=basic descending=[1000, 500, 250, 100]
```

| Method | Trả lời | `O` |
|---|---|---|
| `floorKey(x)` | Khóa lớn nhất `<= x` | `O(log n)` |
| `ceilingKey(x)` | Khóa nhỏ nhất `>= x` | `O(log n)` |
| `lowerKey`, `higherKey` | Như trên nhưng không tính bằng | `O(log n)` |
| `headMap`, `tailMap`, `subMap` | Khung nhìn theo khoảng | `O(log n)` để tạo |
| `firstEntry`, `lastEntry`, `pollFirstEntry` | Nhỏ nhất, lớn nhất | `O(log n)` |

Ví dụ backend:

- Bậc giá, bậc thuế, bậc phí vận chuyển: `floorEntry(số tiền)`.
- Sự kiện trong khoảng thời gian: `subMap(từ, đến)`.
- Định tuyến theo vòng băm nhất quán: `ceilingEntry(hash)`, không có thì quay về `firstEntry`.

`floorKey(50)` trả `null` khi không có khóa nào nhỏ hơn hoặc bằng. Luôn xử lý trường hợp này.

---

## 3.4 TreeMap hay HashMap

| Tiêu chí | `HashMap` | `TreeMap` |
|---|---|---|
| Tra chính xác | `O(1)` | `O(log n)` |
| Duyệt theo thứ tự khóa | Không | Có |
| Gần nhất, theo khoảng | Không | Có |
| Khóa cần | `equals`, `hashCode` | `Comparable` hoặc `Comparator` |
| Khóa `null` | Cho phép một | Không, ném `NullPointerException` |

Kết quả thật với khóa `null`:

```text
HashMap null key get=1
TreeMap.put(null): NullPointerException
```

Phần 04 đo: `HashSet` 3 ms, `TreeSet` 14 ms cho cùng số lần tìm. Chỉ cần tra chính xác thì dùng `HashMap`. Cần thứ tự hoặc khoảng thì dùng `TreeMap`.

---

## 3.5 B-tree trong cơ sở dữ liệu

Cây nhị phân tốn một lần đọc bộ nhớ cho mỗi tầng. Với dữ liệu trên đĩa, mỗi lần đọc rất đắt. B-tree cho mỗi node chứa hàng trăm khóa, nên cây rất **thấp**: vài tầng đã chứa hàng triệu dòng.

```text
                 [  100 | 500  ]
               /        |        \
   [10|40|70]     [200|300|400]     [600|800|900]
     ...               ...               ...
```

Index mặc định của MySQL InnoDB và PostgreSQL là biến thể B-tree, nên:

- Tra theo bằng, theo khoảng `BETWEEN`, `ORDER BY` trên cột có index đều nhanh: giống `TreeMap`.
- `LIKE 'abc%'` dùng được index, `LIKE '%abc'` thì không: tiền tố mới tận dụng được thứ tự.

---

## 3.6 Câu hỏi ôn tập

1. Cây tự cân bằng giải quyết vấn đề gì của BST?
2. Xoay trái làm gì? Vẽ ví dụ.
3. `TreeMap` dùng loại cây nào? Chiều cao đo được với 100 000 khóa tăng dần là bao nhiêu?
4. `floorKey` và `ceilingKey` trả về gì? Cho một ví dụ backend.
5. Khi nào chọn `TreeMap` thay vì `HashMap`?
6. Vì sao cơ sở dữ liệu dùng B-tree thay vì cây nhị phân?
7. Vì sao `LIKE 'abc%'` dùng được index còn `LIKE '%abc'` thì không?
