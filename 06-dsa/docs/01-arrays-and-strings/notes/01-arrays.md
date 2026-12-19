# 1. Mảng

## Mục lục

1. [Mảng nằm trong bộ nhớ thế nào](#11-mảng-nằm-trong-bộ-nhớ-thế-nào)
2. [Truy cập theo chỉ số](#12-truy-cập-theo-chỉ-số)
3. [Chèn và xóa](#13-chèn-và-xóa)
4. [Mảng hai chiều](#14-mảng-hai-chiều)
5. [Class Arrays](#15-class-arrays)
6. [Mảng hay ArrayList](#16-mảng-hay-arraylist)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Mảng nằm trong bộ nhớ thế nào

Mảng là một dãy ô **liên tiếp** trong bộ nhớ, các ô cùng kiểu và cùng kích thước. Kích thước cố định khi tạo.

```text
chỉ số:     0    1    2    3    4
          ┌────┬────┬────┬────┬────┐
int[] a = │ 10 │ 20 │ 30 │ 40 │ 50 │
          └────┴────┴────┴────┴────┘
```

Giá trị mặc định khi tạo, kết quả thật:

```text
new int[3]     -> [0, 0, 0]
new String[2]  -> [null, null]
```

---

## 1.2 Truy cập theo chỉ số

Địa chỉ ô `i` = địa chỉ đầu mảng + `i` x kích thước một ô. Một phép tính, nên `a[i]` là `O(1)` với mọi `i`. Kết quả thật:

```text
a[3] = 40, length = 5
```

Truy cập ngoài phạm vi, kết quả thật:

```text
Index 5 out of bounds for length 5
```

Chỉ số hợp lệ là `0` tới `length - 1`. Lỗi lệch một đơn vị là lỗi phổ biến nhất khi làm việc với mảng.

---

## 1.3 Chèn và xóa

Chèn vào giữa phải **dời** các phần tử phía sau sang phải để lấy chỗ:

```java
for (int i = size; i > index; i--) { a[i] = a[i - 1]; shifts++; }
a[index] = value;
```

Kết quả thật với mảng 5 phần tử:

```text
insert at 0: [5, 10, 20, 30, 40, 50, 0, 0] shifts=5
insert at end: [10, 20, 30, 40, 50, 60, 0, 0] shifts=0
```

| Thao tác | Độ phức tạp |
|---|---|
| Đọc, ghi `a[i]` | `O(1)` |
| Thêm vào cuối khi còn chỗ | `O(1)` |
| Chèn, xóa ở đầu hoặc giữa | `O(n)` |
| Tìm theo giá trị, mảng chưa sắp xếp | `O(n)` |
| Tìm theo giá trị, mảng đã sắp xếp | `O(log n)`, tìm kiếm nhị phân |

Vì vậy `ArrayList.remove(0)` và `add(0, x)` là `O(n)`. Cần thêm và bớt ở cả hai đầu thì dùng `ArrayDeque`, phần 03.

---

## 1.4 Mảng hai chiều

```java
int[][] grid = new int[3][4];
grid[1][2] = 7;
```

Kết quả thật:

```text
grid: [[0, 0, 0, 0], [0, 0, 7, 0], [0, 0, 0, 0]]
```

Trong Java, mảng hai chiều là **mảng của các mảng**: mỗi hàng là một mảng riêng, các hàng có thể dài khác nhau. Kết quả thật khi tạo hàng thứ `r` dài `r + 1`: `[[0], [0, 0], [0, 0, 0]]`. Duyệt `grid[r][c]` theo hàng rồi tới cột. Ma trận, bàn cờ, bản đồ ô vuông đều dùng dạng này, và phần 08 coi lưới ô vuông là một đồ thị.

---

## 1.5 Class Arrays

Kết quả thật:

```text
b=[5, 3, 9, 1] sorted copy=[1, 3, 5, 9]
binarySearch 9 -> 3
equals with == : false, Arrays.equals: true
filled=[-1, -1, -1, -1, -1]
```

| Method | Tác dụng |
|---|---|
| `Arrays.toString(a)`, `deepToString` | In mảng một chiều, nhiều chiều |
| `Arrays.sort(a)` | Sắp xếp tại chỗ |
| `Arrays.binarySearch(a, x)` | Tìm trong mảng **đã sắp xếp** |
| `Arrays.equals(a, b)` | So sánh nội dung. `==` chỉ so sánh tham chiếu |
| `Arrays.fill(a, v)` | Gán cùng một giá trị |
| `Arrays.copyOf(a, n)`, `a.clone()` | Sao chép |
| `System.arraycopy` | Chép một đoạn, nhanh |

---

## 1.6 Mảng hay ArrayList

| | Mảng | `ArrayList` |
|---|---|---|
| Kích thước | Cố định | Tự tăng, khấu hao `O(1)` khi thêm cuối |
| Kiểu phần tử | Cả kiểu nguyên thủy `int[]` | Chỉ object, `Integer` phải boxing |
| Bộ nhớ, tốc độ | Gọn, nhanh hơn | Tốn thêm cho object `Integer` |
| Tiện ích | Ít | `add`, `remove`, `contains`, stream |

Bài toán thuật toán với số nguyên và kích thước biết trước: dùng `int[]`. Code nghiệp vụ: dùng `List`.

---

## 1.7 Câu hỏi ôn tập

1. Vì sao truy cập `a[i]` là `O(1)`?
2. Chỉ số hợp lệ của mảng có `length = 5` là gì? Truy cập `a[5]` thì sao?
3. Vì sao chèn vào đầu mảng là `O(n)`?
4. Mảng hai chiều trong Java là gì?
5. `==` và `Arrays.equals` khác nhau thế nào khi so sánh mảng?
6. `Arrays.binarySearch` yêu cầu điều kiện gì?
7. Khi nào dùng `int[]`, khi nào dùng `ArrayList<Integer>`?
