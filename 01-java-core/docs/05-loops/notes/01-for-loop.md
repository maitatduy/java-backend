# 1. Vòng lặp for

## Mục lục

1. [Vòng lặp là gì](#11-vòng-lặp-là-gì)
2. [Cấu trúc vòng lặp for](#12-cấu-trúc-vòng-lặp-for)
3. [for chạy thế nào](#13-for-chạy-thế-nào)
4. [Các biến thể của for](#14-các-biến-thể-của-for)
5. [Phạm vi của biến đếm](#15-phạm-vi-của-biến-đếm)
6. [Lỗi lệch một](#16-lỗi-lệch-một)
7. [for-each](#17-for-each)
8. [Hạn chế của for-each](#18-hạn-chế-của-for-each)
9. [Câu hỏi ôn tập](#19-câu-hỏi-ôn-tập)

---

## 1.1 Vòng lặp là gì

**Vòng lặp**, tiếng Anh là loop, cho phép chạy **một khối lệnh nhiều lần** mà không phải viết lại nhiều lần.

```java
// không có vòng lặp
System.out.println("Xin chào");
System.out.println("Xin chào");
System.out.println("Xin chào");

// có vòng lặp
for (int i = 0; i < 3; i++) {
    System.out.println("Xin chào");
}
```

Mỗi lần thân vòng lặp được chạy gọi là **một lần lặp**, tiếng Anh là iteration.

Java có bốn loại vòng lặp:

| Loại | Có từ | Ghi chú |
|---|---|---|
| `for` | Java 1 | Ghi chú này |
| for-each | Java 5 | Ghi chú này |
| `while` | Java 1 | [Ghi chú 2](02-while-and-do-while.md) |
| `do while` | Java 1 | [Ghi chú 2](02-while-and-do-while.md) |

Ngoài ra còn có Stream API từ Java 8, sẽ học ở phần riêng.

---

## 1.2 Cấu trúc vòng lặp for

```java
for (khởi tạo; điều kiện; cập nhật) {
    // thân vòng lặp
}
```

| Phần | Chạy khi nào | Ví dụ |
|---|---|---|
| Khởi tạo | **Một lần duy nhất** trước khi bắt đầu | `int i = 0` |
| Điều kiện | **Trước mỗi** lần lặp | `i < 5` |
| Thân | Khi điều kiện đúng | `System.out.println(i);` |
| Cập nhật | **Sau mỗi** lần lặp | `i++` |

```java
for (int i = 0; i < 5; i++) {
    System.out.println(i);      // 0 1 2 3 4
}
```

`for` phù hợp khi **biết trước số lần lặp**, hoặc cần duyệt theo chỉ số.

Tên biến đếm theo quy ước là `i`, vòng lồng bên trong dùng `j`, rồi `k`. Khi biến đếm có ý nghĩa rõ ràng, nên đặt tên cụ thể như `row`, `col`, `day`.

---

## 1.3 for chạy thế nào

Các bước Java thực hiện:

```text
1. Chạy phần khởi tạo
2. Kiểm tra điều kiện
   - false: thoát vòng lặp, chạy lệnh sau for
   - true: sang bước 3
3. Chạy thân vòng lặp
4. Chạy phần cập nhật
5. Quay lại bước 2
```

Lập bảng giá trị cho `for (int i = 0; i < 3; i++) print(i);`:

| Bước | `i` | `i < 3` | Hành động |
|---|---|---|---|
| Khởi tạo | 0 | | |
| Lần lặp 1 | 0 | true | in 0, rồi `i++` |
| Lần lặp 2 | 1 | true | in 1, rồi `i++` |
| Lần lặp 3 | 2 | true | in 2, rồi `i++` |
| Kiểm tra | 3 | false | thoát |

Một số nhận xét quan trọng:

- Thân chạy **3 lần**, nhưng điều kiện được kiểm tra **4 lần**.
- Sau khi thoát, `i` có giá trị 3, nhưng không truy cập được vì đã hết phạm vi, xem mục [1.5](#15-phạm-vi-của-biến-đếm).
- Nếu điều kiện sai ngay từ đầu, thân **không chạy lần nào**:

```java
for (int i = 10; i < 5; i++) {
    System.out.println("không bao giờ in");
}
```

Công thức số lần lặp với `for (int i = a; i < b; i++)` là `b - a` lần, khi `b > a`. Với `i <= b` là `b - a + 1` lần.

---

## 1.4 Các biến thể của for

### Đếm ngược

```java
for (int i = 5; i > 0; i--) {
    System.out.print(i + " ");      // 5 4 3 2 1
}
```

### Bước nhảy khác 1

```java
for (int i = 0; i <= 10; i += 2) {
    System.out.print(i + " ");      // 0 2 4 6 8 10
}

for (int i = 1; i <= 1000; i *= 10) {
    System.out.print(i + " ");      // 1 10 100 1000
}
```

### Nhiều biến

Phần khởi tạo và phần cập nhật có thể chứa nhiều biểu thức, cách nhau bằng dấu phẩy. Các biến khai báo trong phần khởi tạo phải **cùng kiểu**:

```java
for (int i = 0, j = 9; i < j; i++, j--) {
    System.out.println(i + " " + j);    // 0 9, 1 8, 2 7, 3 6, 4 5
}
```

Mẫu này hay dùng để đảo ngược mảng hoặc kiểm tra chuỗi đối xứng.

### Bỏ trống các phần

Cả ba phần đều có thể bỏ trống, nhưng **hai dấu chấm phẩy bắt buộc phải có**:

```java
int i = 0;
for (; i < 5; ) {           // không khởi tạo, không cập nhật
    i++;
}

for (;;) {                  // không có điều kiện: lặp vô hạn
    if (done()) break;
}
```

Thiếu điều kiện thì Java coi như điều kiện luôn đúng. `for (;;)` tương đương với `while (true)`.

---

## 1.5 Phạm vi của biến đếm

Biến khai báo trong phần khởi tạo **chỉ tồn tại bên trong vòng lặp**:

```java
for (int i = 0; i < 3; i++) {
    System.out.println(i);
}
System.out.println(i);      // lỗi: cannot find symbol
```

Đây là điều tốt: biến đếm không làm "bẩn" phần code phía sau, và hai vòng lặp liên tiếp có thể dùng lại tên `i`:

```java
for (int i = 0; i < 3; i++) { }
for (int i = 0; i < 5; i++) { }     // hợp lệ
```

Muốn dùng biến đếm sau vòng lặp, khai báo nó **trước** vòng lặp:

```java
int i;
for (i = 0; i < 3; i++) { }
System.out.println(i);      // 3
```

Biến khai báo **trong thân** vòng lặp được tạo lại ở **mỗi lần lặp**:

```java
for (int i = 0; i < 3; i++) {
    int square = i * i;     // mỗi lần lặp là một biến square mới
}
```

Không được khai báo biến đếm trùng tên với biến cục bộ đang tồn tại:

```java
int i = 10;
for (int i = 0; i < 3; i++) { }     // lỗi: variable i is already defined
```

---

## 1.6 Lỗi lệch một

**Lỗi lệch một**, tiếng Anh là off-by-one error, là khi vòng lặp chạy **thừa hoặc thiếu đúng một lần**. Đây là một trong những lỗi phổ biến nhất trong lập trình.

### Với mảng

Mảng có `n` phần tử thì chỉ số đi từ `0` tới `n - 1`:

```java
int[] a = {10, 20, 30, 40, 50};     // a.length = 5, chỉ số 0 đến 4

for (int i = 0; i <= a.length; i++) {
    System.out.println(a[i]);       // lỗi ở i = 5: ArrayIndexOutOfBoundsException
}

for (int i = 0; i < a.length; i++) {
    System.out.println(a[i]);       // đúng
}

for (int i = 1; i < a.length; i++) {
    System.out.println(a[i]);       // thiếu phần tử đầu tiên
}
```

### Quy tắc để tránh

- Duyệt mảng **luôn bắt đầu từ `0`** và dùng **`i < a.length`**.
- Duyệt ngược: bắt đầu từ **`a.length - 1`**, điều kiện **`i >= 0`**:

```java
for (int i = a.length - 1; i >= 0; i--) {
    System.out.println(a[i]);
}
```

- Khi đếm từ 1 tới `n`, dùng `i = 1; i <= n`. Khi đếm `n` lần từ 0, dùng `i = 0; i < n`. Không trộn lẫn hai kiểu.
- Kiểm tra với **các trường hợp biên**: mảng rỗng, mảng một phần tử, phần tử đầu, phần tử cuối.

---

## 1.7 for-each

**for-each**, còn gọi là enhanced for, có từ Java 5, dùng để duyệt **lần lượt mọi phần tử** của mảng hoặc Collection:

```java
for (KiểuPhầnTử biến : mảngHoặcCollection) {
    // dùng biến
}
```

Đọc dấu `:` là "trong": "với mỗi `s` trong `scores`".

```java
int[] scores = {7, 9, 5, 8};
int sum = 0;
for (int s : scores) {
    sum += s;
}
System.out.println(sum);    // 29

List<String> names = List.of("An", "Bình", "Chi");
for (String name : names) {
    System.out.println(name);
}
```

So sánh với `for` thường:

```java
for (int i = 0; i < scores.length; i++) {
    int s = scores[i];
    sum += s;
}
```

Ưu điểm của for-each:

- **Ngắn gọn**, rõ ý: chỉ quan tâm tới phần tử, không quan tâm chỉ số.
- **Không thể bị lỗi lệch một** hay vượt biên.
- Dùng được với mọi Collection như `List`, `Set`.

Có thể dùng `var` cho biến phần tử:

```java
for (var name : names) { }
```

Nếu mảng hoặc Collection là `null`, for-each ném `NullPointerException`. Mảng rỗng thì vòng lặp không chạy lần nào.

---

## 1.8 Hạn chế của for-each

### Không có chỉ số

for-each không cho biết phần tử đang ở vị trí nào, không duyệt ngược được, không nhảy bước được. Khi cần những điều này, dùng `for` thường.

```java
// cần in vị trí: dùng for thường
for (int i = 0; i < names.length; i++) {
    System.out.println((i + 1) + ". " + names[i]);
}
```

### Gán cho biến không làm thay đổi mảng

Biến trong for-each là **bản sao** của phần tử. Với mảng primitive, gán giá trị mới cho biến không ảnh hưởng tới mảng:

```java
int[] a = {1, 2, 3};
for (int x : a) {
    x = x * 2;              // chỉ đổi biến x
}
System.out.println(Arrays.toString(a));     // [1, 2, 3], không đổi

for (int i = 0; i < a.length; i++) {
    a[i] = a[i] * 2;        // đổi phần tử thật
}
// [2, 4, 6]
```

Với mảng object, biến giữ **tham chiếu** tới cùng object, nên gọi method để thay đổi **nội dung** object thì có tác dụng. Nhưng gán biến sang object khác thì vẫn không làm đổi mảng.

### Không được xóa phần tử của Collection khi đang duyệt

```java
List<Integer> nums = new ArrayList<>(List.of(1, 2, 3, 4));
for (Integer n : nums) {
    if (n % 2 == 0) {
        nums.remove(n);     // ConcurrentModificationException
    }
}
```

Cách đúng là dùng `removeIf` hoặc `Iterator`, sẽ học ở phần Collection:

```java
nums.removeIf(n -> n % 2 == 0);
```

### Bên trong for-each dùng gì

Với mảng, trình biên dịch chuyển for-each thành vòng `for` theo chỉ số. Với Collection, nó dùng `Iterator`, vì thế mới có lỗi `ConcurrentModificationException` khi sửa Collection trong lúc duyệt.

---

## 1.9 Câu hỏi ôn tập

1. Ba phần trong khai báo `for` là gì? Mỗi phần chạy bao nhiêu lần?
2. Lập bảng giá trị của `i` cho `for (int i = 1; i <= 7; i += 3)`. Thân chạy mấy lần?
3. Với `for (int i = 0; i < 3; i++)`, điều kiện được kiểm tra mấy lần?
4. Biến `i` khai báo trong `for` có dùng được sau vòng lặp không?
5. Lỗi lệch một là gì? Viết vòng lặp duyệt ngược một mảng cho đúng.
6. `for (;;)` có hợp lệ không? Nó tương đương với gì?
7. for-each có ưu điểm gì so với `for` thường?
8. Vì sao gán `x = x * 2` trong for-each không làm thay đổi mảng?
9. Xóa phần tử của `List` trong for-each sẽ gây lỗi gì?
10. Khi nào bắt buộc phải dùng `for` thường thay vì for-each?
