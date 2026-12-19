# 3. Sắp xếp trong Java

## Mục lục

1. [Hai họ thuật toán](#31-hai-họ-thuật-toán)
2. [Mảng nguyên thủy và mảng object](#32-mảng-nguyên-thủy-và-mảng-object)
3. [List.sort ổn định](#33-listsort-ổn-định)
4. [Comparator nhiều tiêu chí](#34-comparator-nhiều-tiêu-chí)
5. [Lỗi so sánh bằng phép trừ](#35-lỗi-so-sánh-bằng-phép-trừ)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Hai họ thuật toán

Theo Javadoc của `Arrays`:

| Method | Thuật toán | Ổn định |
|---|---|---|
| `Arrays.sort(int[])` và các kiểu nguyên thủy khác | Dual-Pivot Quicksort, sắp xếp nhanh hai pivot | Không cần, số bằng nhau không phân biệt được |
| `Arrays.sort(Object[])`, `List.sort`, `Collections.sort` | TimSort, biến thể của sắp xếp trộn | Có |

Đọc bằng reflection các class bên trong JDK 17, kết quả thật:

```text
DualPivotQuicksort method insertionSort
DualPivotQuicksort method mixedInsertionSort
DualPivotQuicksort.MAX_INSERTION_SORT_SIZE=44
DualPivotQuicksort.MAX_MIXED_INSERTION_SORT_SIZE=65
TimSort.MIN_MERGE=32
```

Cả hai đều chuyển sang sắp xếp chèn cho đoạn nhỏ, đúng như ghi chú 1 dự đoán. TimSort còn tận dụng các đoạn đã sắp xếp sẵn trong dữ liệu.

---

## 3.2 Mảng nguyên thủy và mảng object

Hai triệu số nguyên ngẫu nhiên, đã khởi động JIT. Kết quả thật hai lần chạy:

```text
n=2e6: Arrays.sort int[] 315 ms, Integer[] 2144 ms, parallelSort int[] 231 ms
Integer[] already sorted: 74 ms
n=2e6: Arrays.sort int[] 265 ms, Integer[] 1611 ms, parallelSort int[] 216 ms
Integer[] already sorted: 52 ms
```

- `Integer[]` chậm hơn `int[]` khoảng sáu lần: mỗi phần tử là một object rải rác trong heap, so sánh qua `compareTo`.
- Mảng `Integer[]` đã sắp xếp chỉ mất vài chục mili giây: TimSort nhận ra cả mảng là một đoạn đã sắp, gần `O(n)`.
- `parallelSort` chia việc cho nhiều luồng, chỉ đáng dùng với mảng rất lớn và máy nhiều nhân.

Dữ liệu số lớn cần sắp xếp thì giữ ở dạng `int[]`, `long[]`, đừng đóng hộp.

---

## 3.3 List.sort ổn định

Năm đơn hàng, sắp xếp theo số tiền. Kết quả thật, mỗi phần tử in `số tiền#id`:

```text
sort by amount (stable): [20#3, 50#1, 50#2, 50#5, 70#4]
```

Ba đơn 50 giữ nguyên thứ tự ban đầu 1, 2, 5. Nhờ tính ổn định, có thể sắp xếp nhiều lần: sắp theo tiêu chí phụ trước, tiêu chí chính sau.

---

## 3.4 Comparator nhiều tiêu chí

Cách rõ ràng hơn là ghép tiêu chí trong một `Comparator`:

```java
chain.sort(Comparator.comparing(Order::customer)
        .thenComparing(Order::amount, Comparator.reverseOrder()));
```

Kết quả thật:

```text
customer asc, amount desc: [ann:70, ann:50, bob:50, bob:20, cid:50]
```

| Cần | Viết |
|---|---|
| Tăng dần theo trường | `Comparator.comparing(Order::customer)` |
| Trường kiểu `int`, tránh đóng hộp | `Comparator.comparingInt(Order::amount)` |
| Giảm dần | `.reversed()` hoặc `Comparator.reverseOrder()` |
| Tiêu chí phụ | `.thenComparing(...)` |
| Giá trị `null` | `Comparator.nullsLast(...)` |

Lưu ý: sắp xếp dữ liệu lấy từ cơ sở dữ liệu nên làm bằng `ORDER BY` khi có thể, nhất là khi kèm phân trang.

---

## 3.5 Lỗi so sánh bằng phép trừ

Code hay gặp: `(x, y) -> x - y`. Kết quả thật với các giá trị gần giới hạn của `int`:

```text
comparator x - y: [5, 2147483647, -2147483648, -3] | Integer::compare: [-2147483648, -3, 5, 2147483647]
```

`Integer.MIN_VALUE - 5` tràn số thành số dương, nên comparator khẳng định `MIN_VALUE` lớn hơn 5. Kết quả sai mà không có lỗi nào được báo. Luôn dùng `Integer.compare`, `Long.compare`, hoặc `Comparator.comparingInt`.

---

## 3.6 Câu hỏi ôn tập

1. `Arrays.sort(int[])` và `Arrays.sort(Object[])` dùng thuật toán nào? Vì sao khác nhau?
2. Bằng chứng nào cho thấy JDK dùng sắp xếp chèn cho đoạn nhỏ?
3. Vì sao `Integer[]` sắp xếp chậm hơn `int[]` nhiều lần?
4. Vì sao `Integer[]` đã sắp xếp lại sắp xếp rất nhanh?
5. Viết `Comparator` sắp xếp theo khách hàng tăng dần, số tiền giảm dần.
6. Vì sao comparator `x - y` sai? Sửa thế nào?
