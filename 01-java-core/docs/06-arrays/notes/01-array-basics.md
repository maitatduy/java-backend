# 1. Cơ bản về mảng

## Mục lục

1. [Mảng là gì](#11-mảng-là-gì)
2. [Khai báo và khởi tạo](#12-khai-báo-và-khởi-tạo)
3. [Giá trị mặc định](#13-giá-trị-mặc-định)
4. [Truy cập phần tử và length](#14-truy-cập-phần-tử-và-length)
5. [Mảng là object](#15-mảng-là-object)
6. [Mảng trong bộ nhớ](#16-mảng-trong-bộ-nhớ)
7. [Duyệt mảng](#17-duyệt-mảng)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Mảng là gì

**Mảng**, tiếng Anh là array, là một dãy **cố định** các ô nhớ **cùng kiểu**, nằm liền nhau, được đánh số từ `0`.

```text
chỉ số:   0    1    2    3    4
        +----+----+----+----+----+
scores  |  7 |  9 |  5 |  8 | 10 |
        +----+----+----+----+----+
```

Ba đặc điểm cần nhớ:

| Đặc điểm | Ý nghĩa |
|---|---|
| Cùng kiểu | Mảng `int[]` chỉ chứa `int`, mảng `String[]` chỉ chứa `String` |
| Kích thước cố định | Tạo ra với 5 ô thì mãi mãi là 5 ô, không thêm bớt được |
| Chỉ số từ 0 | Phần tử đầu là `a[0]`, phần tử cuối là `a[a.length - 1]` |

Khi cần danh sách có thể thêm bớt, dùng `ArrayList`, xem mục [4.7](04-array-algorithms.md#47-mảng-và-arraylist).

---

## 1.2 Khai báo và khởi tạo

### Khai báo

```java
int[] scores;          // cách viết khuyên dùng
int scores2[];         // hợp lệ, kiểu C, không nên dùng
```

Khai báo chỉ tạo **biến tham chiếu**, chưa có mảng nào. Biến cục bộ chưa gán thì không dùng được.

### Ba cách tạo mảng

```java
int[] a = new int[5];                 // 5 ô, mọi ô bằng 0
int[] b = {7, 9, 5, 8, 10};           // khởi tạo trực tiếp, chỉ dùng khi khai báo
int[] c = new int[]{7, 9, 5};         // dùng được ở mọi nơi
```

Cách viết `{...}` không có `new` chỉ hợp lệ **ngay tại dòng khai báo**:

```java
int[] d;
d = {1, 2, 3};             // lỗi: illegal start of expression
d = new int[]{1, 2, 3};    // đúng
```

Khi truyền mảng vào method cũng phải dùng `new int[]{...}`:

```java
printAll(new int[]{1, 2, 3});
```

### Kích thước

- Kích thước có thể là biến: `new int[n]`.
- Kích thước `0` hợp lệ, tạo **mảng rỗng**: `new int[0]`.
- Kích thước âm gây `NegativeArraySizeException` lúc chạy.
- Không ghi cả kích thước lẫn giá trị: `new int[3]{1, 2, 3}` là lỗi biên dịch.

### Dùng var

```java
var names = new String[]{"An", "Bình"};    // String[]
var x = {1, 2};                            // lỗi: var cần kiểu rõ ràng
```

---

## 1.3 Giá trị mặc định

Mảng tạo bằng `new` được Java tự điền **giá trị mặc định** vào mọi ô, kể cả khi mảng là biến cục bộ:

| Kiểu phần tử | Giá trị mặc định |
|---|---|
| `byte`, `short`, `int`, `long` | `0` |
| `float`, `double` | `0.0` |
| `char` | `'\u0000'`, ký tự rỗng |
| `boolean` | `false` |
| Mọi kiểu tham chiếu như `String`, `Integer` | `null` |

```java
String[] names = new String[3];
System.out.println(names[0]);            // null
System.out.println(names[0].length());   // NullPointerException
```

Mảng object mới tạo **chưa có object nào**, chỉ có các ô `null`. Phải gán từng phần tử:

```java
for (int i = 0; i < names.length; i++) {
    names[i] = "";
}
```

---

## 1.4 Truy cập phần tử và length

```java
int[] a = {7, 9, 5};
int first = a[0];               // 7
a[2] = 6;                       // ghi đè ô cuối
int last = a[a.length - 1];     // 6
```

- `length` là **thuộc tính**, không có dấu `()`. So sánh: `String` dùng method `length()`.
- `length` là `final`, không gán lại được.
- Chỉ số phải là `int`. Kiểu `byte`, `short`, `char` được tự nới rộng thành `int`. Kiểu `long` thì lỗi biên dịch.

Truy cập ngoài khoảng `0` tới `length - 1` gây lỗi **lúc chạy**:

```java
a[3] = 1;     // ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3
a[-1] = 1;    // ArrayIndexOutOfBoundsException
```

Trình biên dịch không phát hiện được lỗi này, vì chỉ số thường chỉ biết lúc chạy.

---

## 1.5 Mảng là object

Trong Java, mọi mảng đều là **object**, kể cả `int[]`:

- Mảng được tạo trên **heap**.
- Biến mảng chỉ giữ **tham chiếu** tới mảng.
- Biến mảng có thể là `null`.
- Mảng có các method của `Object`, ví dụ `getClass()`, `equals()`, `hashCode()`.

```java
int[] a = null;
System.out.println(a.length);       // NullPointerException

int[] b = {1, 2};
System.out.println(b);              // [I@1b6d3586, không phải nội dung
System.out.println(Arrays.toString(b));   // [1, 2]
```

Chuỗi `[I@...` là tên kiểu `[I`, nghĩa là mảng `int`, cộng mã băm. Muốn in nội dung, dùng `Arrays.toString`, xem [ghi chú 2](02-arrays-class.md).

---

## 1.6 Mảng trong bộ nhớ

### Gán là chia sẻ tham chiếu

```java
int[] a = {1, 2, 3};
int[] b = a;          // b và a cùng trỏ tới MỘT mảng
b[0] = 99;
System.out.println(a[0]);   // 99
```

```text
stack            heap
a ----+
      +------>  [99 | 2 | 3]
b ----+
```

Muốn có bản sao độc lập, phải **copy**, xem [ghi chú 2](02-arrays-class.md#25-sao-chép-mảng).

### So sánh bằng ==

`==` so sánh **tham chiếu**, không so sánh nội dung:

```java
int[] x = {1, 2};
int[] y = {1, 2};
System.out.println(x == y);                 // false: hai mảng khác nhau
System.out.println(x.equals(y));            // false: equals của mảng giống ==
System.out.println(Arrays.equals(x, y));    // true: so nội dung
```

### Mảng object chứa tham chiếu

```java
StringBuilder[] arr = new StringBuilder[2];
arr[0] = new StringBuilder("a");
arr[1] = arr[0];            // hai ô cùng trỏ tới một object
arr[1].append("b");
System.out.println(arr[0]);   // ab
```

---

## 1.7 Duyệt mảng

```java
int[] a = {7, 9, 5};

for (int i = 0; i < a.length; i++) {      // cần chỉ số hoặc cần sửa phần tử
    a[i] = a[i] * 2;
}

for (int x : a) {                         // chỉ cần đọc giá trị
    System.out.println(x);
}

for (int i = a.length - 1; i >= 0; i--) { // duyệt ngược
    System.out.println(a[i]);
}
```

Nhắc lại từ phần vòng lặp: gán cho biến của for-each **không** làm thay đổi mảng, và điều kiện đúng luôn là `i < a.length`.

---

## 1.8 Câu hỏi ôn tập

1. Ba đặc điểm chính của mảng là gì?
2. Vì sao `int[] d; d = {1, 2};` bị lỗi? Sửa thế nào?
3. Mảng `boolean[3]` và `String[3]` mới tạo chứa giá trị gì?
4. `length` của mảng và `length()` của `String` khác nhau thế nào?
5. Truy cập `a[a.length]` gây lỗi gì? Lỗi xảy ra lúc biên dịch hay lúc chạy?
6. Sau `int[] b = a; b[0] = 5;` thì `a[0]` bằng bao nhiêu? Vì sao?
7. Vì sao `System.out.println(arr)` in ra chuỗi lạ?
8. Hai mảng cùng nội dung, `==` và `Arrays.equals` trả về gì?
9. `new int[0]` có hợp lệ không? `new int[-1]` thì sao?
