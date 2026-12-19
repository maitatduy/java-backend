# 4. Các mẫu dùng bảng băm

## Mục lục

1. [Tra cứu nhanh: đo thật](#41-tra-cứu-nhanh-đo-thật)
2. [Hai số có tổng bằng đích](#42-hai-số-có-tổng-bằng-đích)
3. [Đếm tần suất và nhóm](#43-đếm-tần-suất-và-nhóm)
4. [Cache LRU bằng LinkedHashMap](#44-cache-lru-bằng-linkedhashmap)
5. [Bảng băm trong backend](#45-bảng-băm-trong-backend)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Tra cứu nhanh: đo thật

20 000 lần `contains` trong tập 100 000 số nguyên. Kết quả thật hai lần chạy:

```text
20000 lookups in 100000: ArrayList 17270 ms, HashSet 7 ms, TreeSet 15 ms (hits 60000)
20000 lookups in 100000: ArrayList 12067 ms, HashSet 3 ms, TreeSet 14 ms (hits 60000)
```

| Cấu trúc | `contains` | Khi nào chọn |
|---|---|---|
| `ArrayList` | `O(n)` | Ít phần tử, hoặc cần thứ tự và chỉ số |
| `HashSet` | `O(1)` | Chỉ cần "có hay không" |
| `TreeSet` | `O(log n)` | Cần thêm thứ tự, phần tử nhỏ nhất, khoảng giá trị |

Dấu hiệu nên dùng bảng băm: có `contains`, `indexOf`, hoặc vòng lặp tìm kiếm **bên trong** một vòng lặp khác.

---

## 4.2 Hai số có tổng bằng đích

Tìm hai chỉ số có tổng bằng `target`. Phần 01 dùng hai con trỏ nhưng cần mảng đã sắp xếp. Bảng băm làm được với mảng bất kỳ, một lần duyệt:

```java
Map<Integer, Integer> seen = new HashMap<>();     // giá trị -> chỉ số
for (int i = 0; i < a.length; i++) {
    Integer j = seen.get(target - a[i]);
    if (j != null) return new int[]{j, i};
    seen.put(a[i], i);
}
```

Kết quả thật:

```text
twoSum [2,7,11,15] target 9 -> [0, 1], [3,2,4] target 6 -> [1, 2]
```

Với `[3, 2, 4]`, kiểm tra **trước** rồi mới `put`, nên số 3 không tự ghép với chính nó. `O(n)` thời gian, đổi lại `O(n)` bộ nhớ.

---

## 4.3 Đếm tần suất và nhóm

Nhóm các từ đảo chữ: hai từ cùng chữ cái thì sắp xếp chữ cái sẽ giống nhau, dùng chuỗi đã sắp làm khóa:

```java
char[] ch = w.toCharArray(); Arrays.sort(ch);
groups.computeIfAbsent(new String(ch), x -> new ArrayList<>()).add(w);
```

Kết quả thật:

```text
group anagrams: {abt=[bat], aet=[eat, tea, ate], ant=[tan, nat]}
```

| Bài | Khóa | Giá trị |
|---|---|---|
| Đếm từ | Từ | Số lần |
| Nhóm đảo chữ | Chữ cái đã sắp xếp | Danh sách từ |
| Phần tử đầu tiên không lặp | Ký tự | Số lần, duyệt lại theo thứ tự |
| Tổng mảng con bằng `k` | Tổng tiền tố | Số lần xuất hiện, kết hợp phần 01 |

Chọn khóa đúng là phần khó nhất của các bài này.

---

## 4.4 Cache LRU bằng LinkedHashMap

Phần 02 cài cache LRU bằng `HashMap` cộng danh sách đôi. `LinkedHashMap` đã có sẵn cả hai:

```java
LinkedHashMap<String, String> lru = new LinkedHashMap<>(16, 0.75f, true) {   // true: thứ tự truy cập
    protected boolean removeEldestEntry(Map.Entry<String, String> e) { return size() > 3; }
};
lru.put("a", "1"); lru.put("b", "2"); lru.put("c", "3"); lru.get("a"); lru.put("d", "4");
```

Kết quả thật:

```text
LRU cap 3 after put a,b,c get a put d: [c, a, d]
```

`get("a")` đưa `a` về cuối, nên khi thêm `d`, phần tử lâu chưa dùng nhất là `b` bị bỏ. Class này không an toàn khi nhiều luồng dùng chung. Trong ứng dụng thật nên dùng thư viện cache như Caffeine.

---

## 4.5 Bảng băm trong backend

| Nơi | Vai trò |
|---|---|
| Cache trong bộ nhớ | Tra kết quả theo khóa |
| Redis | Một bảng băm khổng lồ chạy riêng, truy cập qua mạng |
| Index kiểu hash trong cơ sở dữ liệu | Tra bằng phép so sánh bằng |
| Loại trùng request theo mã | `Set` các mã đã xử lý |
| Gom dữ liệu trước khi trả API | `Map` theo `userId` thay vì tìm lồng nhau |
| Session, header HTTP | `Map` tên tới giá trị |

Mẫu hay gặp nhất khi tối ưu code backend: thay vòng lặp lồng tìm theo `id` bằng một `Map` dựng trước, từ `O(n * m)` thành `O(n + m)`.

---

## 4.6 Câu hỏi ôn tập

1. Theo kết quả đo, `HashSet` nhanh hơn `ArrayList` bao nhiêu lần khi `contains`?
2. Khi nào chọn `TreeSet` thay vì `HashSet`?
3. Vì sao trong bài hai số có tổng phải kiểm tra trước rồi mới `put`?
4. Khóa của bài nhóm đảo chữ là gì?
5. Cài cache LRU bằng `LinkedHashMap` cần hai điều gì?
6. Kể ba nơi bảng băm xuất hiện trong backend.
7. Mô tả cách thay vòng lặp lồng tìm theo `id` bằng `Map`.
