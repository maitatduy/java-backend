# 4. Các mẫu vòng lặp

## Mục lục

1. [Vì sao cần học theo mẫu](#41-vì-sao-cần-học-theo-mẫu)
2. [Tính tổng và trung bình](#42-tính-tổng-và-trung-bình)
3. [Đếm theo điều kiện](#43-đếm-theo-điều-kiện)
4. [Tìm lớn nhất và nhỏ nhất](#44-tìm-lớn-nhất-và-nhỏ-nhất)
5. [Tìm kiếm và dừng sớm](#45-tìm-kiếm-và-dừng-sớm)
6. [Kiểm tra mọi phần tử](#46-kiểm-tra-mọi-phần-tử)
7. [Xử lý từng chữ số](#47-xử-lý-từng-chữ-số)
8. [Nối chuỗi trong vòng lặp](#48-nối-chuỗi-trong-vòng-lặp)
9. [Độ phức tạp của vòng lặp](#49-độ-phức-tạp-của-vòng-lặp)
10. [Bẫy thường gặp](#410-bẫy-thường-gặp)
11. [Chọn vòng lặp nào](#411-chọn-vòng-lặp-nào)
12. [Câu hỏi ôn tập](#412-câu-hỏi-ôn-tập)

---

## 4.1 Vì sao cần học theo mẫu

Phần lớn các bài toán dùng vòng lặp chỉ là biến thể của một số **mẫu** cơ bản. Nắm các mẫu này giúp viết code nhanh và ít sai, vì mỗi mẫu đều có cách khởi tạo, cập nhật và các trường hợp biên quen thuộc.

Mỗi mẫu gồm ba phần:

1. **Khởi tạo** biến kết quả trước vòng lặp.
2. **Cập nhật** biến kết quả trong mỗi lần lặp.
3. **Dùng** kết quả sau vòng lặp.

---

## 4.2 Tính tổng và trung bình

```java
int[] scores = {7, 9, 5, 8};

int sum = 0;                    // khởi tạo bằng 0
for (int s : scores) {
    sum += s;                   // cộng dồn
}
double avg = (double) sum / scores.length;
// sum = 29, avg = 7.25
```

Các điểm cần chú ý:

- Biến tổng khởi tạo bằng **0**, khai báo **ngoài** vòng lặp. Khai báo bên trong thì mỗi lần lặp lại bị đặt về 0.
- Ép kiểu sang `double` **trước** khi chia, nếu không sẽ là chia nguyên.
- Mảng rỗng thì `scores.length` bằng 0: với `int` sẽ ném `ArithmeticException`, với `double` sẽ ra `NaN`. Cần kiểm tra trước.
- Tổng nhiều số `int` lớn có thể **tràn số**, nên dùng `long` cho biến tổng.

Tính tích dùng cùng mẫu, nhưng khởi tạo bằng **1**:

```java
long factorial = 1;
for (int i = 2; i <= n; i++) {
    factorial *= i;
}
// 20! vẫn vừa long, 21! thì tràn
```

---

## 4.3 Đếm theo điều kiện

```java
int[] nums = {3, -1, 0, 7, -5, 2};

int positive = 0;
for (int x : nums) {
    if (x > 0) {
        positive++;
    }
}
// positive = 3
```

Đếm nhiều loại cùng lúc trong một lần duyệt:

```java
int positive = 0, negative = 0, zero = 0;
for (int x : nums) {
    if (x > 0) positive++;
    else if (x < 0) negative++;
    else zero++;
}
```

Duyệt một lần và đếm ba loại hiệu quả hơn duyệt ba lần.

---

## 4.4 Tìm lớn nhất và nhỏ nhất

Có hai cách khởi tạo đúng:

```java
// cách 1: khởi tạo bằng phần tử đầu tiên
int max = nums[0];
for (int i = 1; i < nums.length; i++) {
    if (nums[i] > max) {
        max = nums[i];
    }
}

// cách 2: khởi tạo bằng giá trị nhỏ nhất có thể
int max2 = Integer.MIN_VALUE;
for (int x : nums) {
    if (x > max2) max2 = x;
}
```

Cách khởi tạo **sai** phổ biến:

```java
int max = 0;        // sai nếu mọi phần tử đều âm: kết quả là 0
```

Với nhỏ nhất thì ngược lại: khởi tạo bằng phần tử đầu hoặc `Integer.MAX_VALUE`, so sánh bằng `<`.

Cách 1 yêu cầu mảng **không rỗng**, nếu không `nums[0]` ném `ArrayIndexOutOfBoundsException`.

Muốn biết **vị trí** của phần tử lớn nhất, lưu thêm chỉ số:

```java
int maxIndex = 0;
for (int i = 1; i < nums.length; i++) {
    if (nums[i] > nums[maxIndex]) {
        maxIndex = i;
    }
}
```

Với Java có sẵn, có thể dùng `Math.max(a, b)` trong thân vòng lặp: `max = Math.max(max, x);`.

---

## 4.5 Tìm kiếm và dừng sớm

**Tìm kiếm tuyến tính**, linear search: duyệt lần lượt cho tới khi gặp phần tử cần tìm.

```java
int index = -1;                 // -1 nghĩa là chưa tìm thấy
for (int i = 0; i < a.length; i++) {
    if (a[i] == target) {
        index = i;
        break;                  // tìm thấy thì dừng
    }
}

if (index == -1) {
    System.out.println("Không tìm thấy");
}
```

Quy ước trả về `-1` khi không tìm thấy được dùng rộng rãi trong JDK, ví dụ `String.indexOf`.

Viết thành method thì gọn hơn, không cần biến tạm và `break`:

```java
static int indexOf(int[] a, int target) {
    for (int i = 0; i < a.length; i++) {
        if (a[i] == target) return i;
    }
    return -1;
}
```

Với `String` và object, so sánh bằng `equals`, không dùng `==`.

---

## 4.6 Kiểm tra mọi phần tử

Kiểm tra "**tất cả** thỏa mãn" hoặc "**có ít nhất một** thỏa mãn":

```java
// tất cả đều dương?
boolean allPositive = true;
for (int x : nums) {
    if (x <= 0) {
        allPositive = false;
        break;                  // một phần tử sai là đủ kết luận
    }
}

// có ít nhất một số chẵn?
boolean hasEven = false;
for (int x : nums) {
    if (x % 2 == 0) {
        hasEven = true;
        break;                  // một phần tử đúng là đủ kết luận
    }
}
```

Quy tắc khởi tạo:

- "Tất cả" khởi tạo bằng `true`, gặp phản ví dụ thì đổi thành `false`.
- "Có ít nhất một" khởi tạo bằng `false`, gặp ví dụ thì đổi thành `true`.

Ví dụ kiểm tra số nguyên tố:

```java
static boolean isPrime(int n) {
    if (n < 2) return false;
    for (int i = 2; (long) i * i <= n; i++) {
        if (n % i == 0) return false;
    }
    return true;
}
```

Chỉ cần thử tới căn bậc hai của `n`, vì nếu `n = a × b` thì một trong hai thừa số phải nhỏ hơn hoặc bằng căn của `n`. Ép `i` sang `long` trước khi nhân để `i * i` không bị tràn khi `n` gần `Integer.MAX_VALUE`.

---

## 4.7 Xử lý từng chữ số

Dùng `% 10` để lấy chữ số cuối và `/ 10` để bỏ chữ số cuối:

```java
int n = 4721;
int sum = 0, reversed = 0;
while (n > 0) {
    int digit = n % 10;         // 1, 2, 7, 4
    sum += digit;
    reversed = reversed * 10 + digit;
    n /= 10;
}
// sum = 14, reversed = 1274
```

Mẫu này dùng `while` vì không biết trước số có bao nhiêu chữ số. Lưu ý vòng lặp làm thay đổi `n`, nên nếu cần giá trị gốc thì sao chép ra biến khác trước. Với số âm, lấy `Math.abs` trước, và với `n = 0` vòng lặp không chạy lần nào.

---

## 4.8 Nối chuỗi trong vòng lặp

`String` là **bất biến**: mỗi lần `+=` sẽ tạo một object `String` mới và sao chép toàn bộ nội dung cũ sang.

```java
String s = "";
for (int i = 0; i < 10_000; i++) {
    s += i;             // tạo 10.000 object String, sao chép ngày càng nhiều
}
```

Với `n` lần lặp, tổng lượng dữ liệu sao chép tăng theo `n²`. Dùng `StringBuilder` để nối chuỗi trên cùng một vùng nhớ có thể mở rộng:

```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10_000; i++) {
    sb.append(i);
}
String s = sb.toString();
```

Ví dụ thực tế: nối danh sách với dấu phẩy, không có dấu phẩy thừa ở cuối:

```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < names.length; i++) {
    if (i > 0) sb.append(", ");
    sb.append(names[i]);
}
// "An, Bình, Chi"
```

Trường hợp đơn giản như vậy có thể dùng `String.join(", ", names)`.

Ngoài vòng lặp, nối vài chuỗi bằng `+` vẫn ổn, trình biên dịch đã tự tối ưu. Chỉ cần `StringBuilder` khi nối **trong vòng lặp**.

---

## 4.9 Độ phức tạp của vòng lặp

Số lần lặp quyết định chương trình chạy nhanh hay chậm khi dữ liệu lớn. Người ta mô tả điều này bằng ký hiệu **Big O**:

| Dạng vòng lặp | Số lần lặp | Ký hiệu |
|---|---|---|
| Không có vòng lặp | Cố định | `O(1)` |
| Một vòng duyệt `n` phần tử | `n` | `O(n)` |
| Hai vòng lồng nhau, mỗi vòng `n` | `n × n` | `O(n²)` |
| Vòng lặp chia đôi mỗi lần như `n /= 2` | Khoảng `log₂ n` | `O(log n)` |

Với `n = 1.000.000`:

- `O(n)`: một triệu lần lặp, chạy gần như tức thì.
- `O(n²)`: một nghìn tỷ lần lặp, có thể mất nhiều giờ.

Bài học thực tế: **tránh lồng vòng lặp trên dữ liệu lớn** khi có cách khác. Ví dụ tìm phần tử trùng trong danh sách, hai vòng lồng nhau là `O(n²)`, còn dùng `HashSet` chỉ là `O(n)`. Phần này sẽ học kỹ ở phần Collection và cấu trúc dữ liệu.

---

## 4.10 Bẫy thường gặp

| Lỗi | Ví dụ | Hậu quả |
|---|---|---|
| Dấu `;` sau `for` hoặc `while` | `for (int i = 0; i < 5; i++);` | Thân rỗng, khối phía sau chỉ chạy một lần |
| Lệch một | `i <= a.length` | `ArrayIndexOutOfBoundsException` |
| Quên cập nhật biến trong `while` | Thiếu `i++` | Lặp vô hạn |
| `continue` trước lệnh cập nhật trong `while` | | Lặp vô hạn |
| Biến đếm kiểu số thực | `d != 1.0` với `d += 0.1` | Lặp vô hạn do sai số |
| Biến đếm kiểu `byte` | `b < 200` | Lặp vô hạn do tràn số |
| Sửa biến đếm trong thân `for` | `i += 2` bên trong thân có `i++` | Khó đoán số lần lặp |
| Khai báo biến tích lũy trong thân | `int sum = 0;` bên trong vòng lặp | Kết quả bị đặt lại mỗi lần |
| Khởi tạo max bằng 0 | `int max = 0;` | Sai khi mọi phần tử âm |
| Gọi method tốn kém trong điều kiện | `i < list.size()` với cấu trúc tính chậm | Chậm, tính lại mỗi lần |
| Xóa phần tử của List trong for-each | `list.remove(x)` | `ConcurrentModificationException` |
| Nối chuỗi bằng `+=` trong vòng lặp lớn | `s += i` | Chậm, tốn bộ nhớ |

Về dòng gọi method trong điều kiện: `a.length` là thuộc tính nên không tốn gì, và `ArrayList.size()` cũng rất nhanh. Chỉ cần lưu ra biến khi method thật sự phải tính toán nhiều.

---

## 4.11 Chọn vòng lặp nào

| Tình huống | Nên dùng |
|---|---|
| Duyệt mọi phần tử, không cần chỉ số | for-each |
| Cần chỉ số, duyệt ngược, nhảy bước, sửa phần tử mảng | `for` |
| Lặp đúng `n` lần | `for` |
| Lặp tới khi điều kiện thay đổi, không biết trước số lần | `while` |
| Phải chạy ít nhất một lần: menu, nhập lại tới khi hợp lệ | `do while` |
| Chạy mãi cho tới khi có lệnh dừng | `while (true)` có `break` |
| Lọc, biến đổi, gom nhóm dữ liệu trong Collection | Stream API, học ở phần sau |

---

## 4.12 Câu hỏi ôn tập

1. Vì sao biến tổng phải khai báo ngoài vòng lặp?
2. Khi tính tích, biến kết quả khởi tạo bằng bao nhiêu? Vì sao?
3. Vì sao khởi tạo `max = 0` là sai? Nêu hai cách khởi tạo đúng.
4. Viết method tìm vị trí đầu tiên của một phần tử trong mảng, trả về `-1` nếu không có.
5. Kiểm tra "tất cả" và "có ít nhất một" khởi tạo biến cờ khác nhau thế nào?
6. Vì sao kiểm tra số nguyên tố chỉ cần thử tới căn bậc hai?
7. Dùng phép toán nào để lấy và bỏ chữ số cuối của một số nguyên?
8. Vì sao không nên nối chuỗi bằng `+=` trong vòng lặp lớn?
9. Hai vòng lặp lồng nhau, mỗi vòng `n` lần, có độ phức tạp gì? Với `n = 1.000.000` thì sao?
10. Khi nào dùng for-each, `for`, `while`, `do while`?
