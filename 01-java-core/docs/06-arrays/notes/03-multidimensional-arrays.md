# 3. Mảng nhiều chiều

## Mục lục

1. [Mảng hai chiều là gì](#31-mảng-hai-chiều-là-gì)
2. [Khai báo và khởi tạo](#32-khai-báo-và-khởi-tạo)
3. [Mảng răng cưa](#33-mảng-răng-cưa)
4. [Duyệt mảng hai chiều](#34-duyệt-mảng-hai-chiều)
5. [Các thao tác với ma trận](#35-các-thao-tác-với-ma-trận)
6. [Mảng ba chiều trở lên](#36-mảng-ba-chiều-trở-lên)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Mảng hai chiều là gì

Java không có mảng hai chiều thật sự. `int[][]` là **mảng của các mảng**: mỗi phần tử của mảng ngoài là tham chiếu tới một mảng `int[]`, gọi là một **hàng**.

```text
m ---> [ ref0 | ref1 | ref2 ]
          |      |      |
          v      v      v
        [1,2,3] [4,5,6] [7,8,9]
```

| Biểu thức | Ý nghĩa |
|---|---|
| `m.length` | Số hàng |
| `m[i]` | Hàng thứ `i`, kiểu `int[]` |
| `m[i].length` | Số cột của hàng `i` |
| `m[i][j]` | Phần tử ở hàng `i`, cột `j` |

---

## 3.2 Khai báo và khởi tạo

```java
int[][] m = new int[3][4];          // 3 hàng, mỗi hàng 4 cột, mọi ô bằng 0

int[][] grid = {
    {1, 2, 3},
    {4, 5, 6},
};                                  // dấu phẩy cuối được phép

m[1][2] = 7;                        // hàng 1, cột 2
int rows = grid.length;             // 2
int cols = grid[0].length;          // 3
```

Có thể chỉ ghi số hàng, để các hàng tạo sau:

```java
int[][] t = new int[3][];           // 3 hàng, mỗi hàng là null
t[0] = new int[5];
```

Không được bỏ kích thước đầu mà ghi kích thước sau: `new int[][3]` là lỗi biên dịch.

---

## 3.3 Mảng răng cưa

Vì mỗi hàng là một mảng riêng, các hàng có thể **dài ngắn khác nhau**. Loại này gọi là **mảng răng cưa**, tiếng Anh là jagged array:

```java
int[][] tri = new int[4][];
for (int i = 0; i < tri.length; i++) {
    tri[i] = new int[i + 1];        // hàng 0 có 1 ô, hàng 3 có 4 ô
}
```

```text
tri[0]  [0]
tri[1]  [0, 0]
tri[2]  [0, 0, 0]
tri[3]  [0, 0, 0, 0]
```

Mảng răng cưa phù hợp cho tam giác Pascal, lịch có số ngày mỗi tháng khác nhau, danh sách kề của đồ thị.

Hệ quả quan trọng: **không được** dùng `m[0].length` làm số cột chung khi mảng có thể răng cưa. Luôn dùng `m[i].length` của chính hàng đang duyệt.

---

## 3.4 Duyệt mảng hai chiều

### Hai vòng for lồng nhau

```java
for (int i = 0; i < grid.length; i++) {             // từng hàng
    for (int j = 0; j < grid[i].length; j++) {      // từng cột của hàng i
        System.out.print(grid[i][j] + "\t");
    }
    System.out.println();
}
```

### for-each lồng nhau

```java
for (int[] row : grid) {
    for (int x : row) {
        System.out.print(x + " ");
    }
    System.out.println();
}
```

### In nhanh

```java
System.out.println(Arrays.deepToString(grid));    // [[1, 2, 3], [4, 5, 6]]
```

### Duyệt theo cột

Đổi vai trò hai vòng lặp. Cách này chỉ đúng khi mọi hàng cùng độ dài:

```java
for (int j = 0; j < grid[0].length; j++) {
    int colSum = 0;
    for (int i = 0; i < grid.length; i++) {
        colSum += grid[i][j];
    }
    System.out.println("cột " + j + ": " + colSum);
}
```

Duyệt theo hàng thường **nhanh hơn** duyệt theo cột với mảng lớn, vì các phần tử trong một hàng nằm liền nhau trong bộ nhớ nên tận dụng được bộ nhớ đệm của CPU.

---

## 3.5 Các thao tác với ma trận

### Tổng mỗi hàng

```java
for (int[] row : grid) {
    int s = 0;
    for (int x : row) s += x;
    System.out.println(s);
}
```

### Đường chéo của ma trận vuông

```java
int n = sq.length;
int main = 0, anti = 0;
for (int i = 0; i < n; i++) {
    main += sq[i][i];               // đường chéo chính
    anti += sq[i][n - 1 - i];       // đường chéo phụ
}
```

### Chuyển vị

Ma trận `r x c` chuyển vị thành ma trận `c x r`:

```java
int[][] t = new int[c][r];
for (int i = 0; i < r; i++) {
    for (int j = 0; j < c; j++) {
        t[j][i] = m[i][j];
    }
}
```

### Ô lân cận và kiểm tra biên

Trong bài toán lưới như game, bản đồ, luôn kiểm tra biên trước khi truy cập:

```java
int[] dr = {-1, 1, 0, 0};
int[] dc = {0, 0, -1, 1};
for (int d = 0; d < 4; d++) {
    int r = row + dr[d], c = col + dc[d];
    if (r >= 0 && r < grid.length && c >= 0 && c < grid[r].length) {
        // ô (r, c) hợp lệ
    }
}
```

Thứ tự trong điều kiện quan trọng: kiểm tra `r` hợp lệ **trước** khi dùng `grid[r].length`, nhờ `&&` ngắt mạch.

---

## 3.6 Mảng ba chiều trở lên

```java
int[][][] cube = new int[2][3][4];      // 2 tầng, mỗi tầng 3 hàng, mỗi hàng 4 ô
cube[1][2][3] = 9;
System.out.println(cube.length);         // 2
System.out.println(cube[0].length);      // 3
System.out.println(cube[0][0].length);   // 4
```

Mảng nhiều hơn hai chiều hiếm gặp. Khi dữ liệu phức tạp, nên tạo class mô tả rõ ý nghĩa thay vì lồng nhiều tầng mảng.

---

## 3.7 Câu hỏi ôn tập

1. Vì sao nói Java không có mảng hai chiều thật sự?
2. `new int[3][]` tạo ra gì? Mỗi hàng có giá trị gì?
3. Mảng răng cưa là gì? Cho một ví dụ thực tế.
4. Vì sao không nên dùng `m[0].length` làm điều kiện cho mọi hàng?
5. Viết vòng lặp tính tổng từng cột của ma trận chữ nhật.
6. Ma trận vuông `n x n`, phần tử trên đường chéo phụ có chỉ số thế nào?
7. Khi kiểm tra ô lân cận, vì sao phải kiểm tra `r` trước `c`?
8. Vì sao duyệt theo hàng nhanh hơn duyệt theo cột?
