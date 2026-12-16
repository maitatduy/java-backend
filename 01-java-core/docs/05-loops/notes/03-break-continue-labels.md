# 3. break, continue và nhãn

## Mục lục

1. [Điều khiển luồng trong vòng lặp](#31-điều-khiển-luồng-trong-vòng-lặp)
2. [break](#32-break)
3. [continue](#33-continue)
4. [continue trong for và while](#34-continue-trong-for-và-while)
5. [Vòng lặp lồng nhau](#35-vòng-lặp-lồng-nhau)
6. [Nhãn và labeled break](#36-nhãn-và-labeled-break)
7. [Labeled continue](#37-labeled-continue)
8. [Thay nhãn bằng method](#38-thay-nhãn-bằng-method)
9. [Câu hỏi ôn tập](#39-câu-hỏi-ôn-tập)

---

## 3.1 Điều khiển luồng trong vòng lặp

Bình thường vòng lặp chỉ dừng khi điều kiện sai. Java có các lệnh để thay đổi luồng chạy **ngay giữa** một lần lặp:

| Lệnh | Tác dụng |
|---|---|
| `break` | **Thoát hẳn** vòng lặp, chạy lệnh ngay sau vòng lặp |
| `continue` | **Bỏ qua phần còn lại** của lần lặp hiện tại, sang lần lặp tiếp theo |
| `return` | Thoát khỏi **cả method**, vòng lặp đương nhiên dừng theo |
| `throw` | Ném exception, thoát khỏi vòng lặp và method nếu không được bắt |

---

## 3.2 break

```java
for (int i = 0; i < 10; i++) {
    if (i == 3) {
        break;
    }
    System.out.print(i + " ");
}
System.out.println("xong");
// 0 1 2 xong
```

Khi `i == 3`, `break` thoát vòng lặp ngay lập tức. Lệnh in và cả phần cập nhật `i++` đều không chạy nữa.

Công dụng chính là **dừng sớm khi đã có kết quả**, ví dụ tìm kiếm:

```java
int[] a = {4, 8, 15, 16, 23, 42};
int target = 15;
boolean found = false;

for (int x : a) {
    if (x == target) {
        found = true;
        break;          // không cần duyệt các phần tử còn lại
    }
}
```

Kết hợp với `while (true)` để tạo vòng lặp có điểm thoát ở giữa:

```java
while (true) {
    String line = sc.nextLine();
    if (line.isBlank()) break;
    process(line);
}
```

`break` cũng dùng trong `switch`. Khi `switch` nằm trong vòng lặp, `break` bên trong `case` **chỉ thoát `switch`**, không thoát vòng lặp:

```java
while (running) {
    switch (cmd) {
        case "stop":
            running = false;
            break;          // chỉ thoát switch
    }
}
```

---

## 3.3 continue

```java
for (int i = 0; i < 6; i++) {
    if (i % 2 == 0) {
        continue;
    }
    System.out.print(i + " ");
}
// 1 3 5
```

Khi `i` chẵn, `continue` bỏ qua lệnh in và chuyển sang lần lặp tiếp theo.

`continue` hay dùng để **lọc bỏ** các phần tử không cần xử lý, giống guard clause trong method:

```java
for (String email : emails) {
    if (email == null || email.isBlank()) continue;
    if (!email.contains("@")) continue;

    send(email);        // chỉ xử lý email hợp lệ
}
```

Cách này giúp tránh `if` lồng nhau trong thân vòng lặp.

---

## 3.4 continue trong for và while

Đây là chỗ `for` và `while` khác nhau một cách tinh tế:

- Với `for`, `continue` nhảy tới **phần cập nhật** rồi mới kiểm tra điều kiện.
- Với `while` và `do while`, `continue` nhảy **thẳng tới điều kiện**.

Vì vậy vòng `while` có thể bị lặp vô hạn nếu phần cập nhật nằm sau `continue`:

```java
int i = 0;
while (i < 6) {
    if (i % 2 == 0) {
        continue;       // i không bao giờ tăng: lặp vô hạn ở i = 0
    }
    System.out.print(i + " ");
    i++;
}
```

Cách sửa: cập nhật biến **trước** `continue`, hoặc dùng `for`:

```java
int i = 0;
while (i < 6) {
    i++;
    if (i % 2 == 0) continue;
    System.out.print(i + " ");
}
// 1 3 5
```

---

## 3.5 Vòng lặp lồng nhau

Vòng lặp có thể đặt bên trong vòng lặp khác. Với **mỗi** lần lặp của vòng ngoài, vòng trong chạy **trọn vẹn** từ đầu tới cuối.

```java
for (int i = 1; i <= 3; i++) {
    for (int j = 1; j <= 3; j++) {
        System.out.print(i * j + "\t");
    }
    System.out.println();
}
```

```text
1   2   3
2   4   6
3   6   9
```

Vòng ngoài thường đại diện cho **hàng**, vòng trong cho **cột**.

Vòng trong có thể phụ thuộc biến của vòng ngoài:

```java
for (int i = 1; i <= 4; i++) {
    for (int j = 1; j <= i; j++) {
        System.out.print("*");
    }
    System.out.println();
}
```

```text
*
**
***
****
```

### Số lần lặp

Vòng ngoài `n` lần, vòng trong `m` lần thì thân trong cùng chạy **`n × m` lần**. Với `n = m = 10.000`, đó là 100 triệu lần lặp. Vì vậy cần cẩn thận khi lồng vòng lặp trên dữ liệu lớn. Khái niệm này gọi là **độ phức tạp thời gian**, sẽ gặp lại ở [ghi chú 4](04-loop-patterns.md).

### break và continue trong vòng lồng nhau

`break` và `continue` không có nhãn chỉ tác động lên **vòng lặp trong cùng** chứa nó:

```java
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (j == 1) break;      // chỉ thoát vòng j
        System.out.println(i + "," + j);
    }
}
// 0,0  1,0  2,0
```

---

## 3.6 Nhãn và labeled break

Muốn thoát **nhiều tầng** vòng lặp cùng lúc, đặt **nhãn** trước vòng lặp ngoài, rồi dùng `break` kèm tên nhãn:

```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
int target = 5;
int foundRow = -1, foundCol = -1;

search:
for (int i = 0; i < matrix.length; i++) {
    for (int j = 0; j < matrix[i].length; j++) {
        if (matrix[i][j] == target) {
            foundRow = i;
            foundCol = j;
            break search;       // thoát cả hai vòng
        }
    }
}
// foundRow = 1, foundCol = 1
```

Quy tắc:

- Nhãn là một định danh, theo sau là dấu hai chấm, đặt **ngay trước** câu lệnh lặp.
- `break nhãn` thoát khỏi câu lệnh mang nhãn đó.
- Tên nhãn theo quy ước viết chữ thường, mô tả mục đích như `search`, `outer`, `rows`.

Java **không có lệnh `goto`**: `goto` là từ khóa được giữ chỗ nhưng không dùng được. Labeled break là cách duy nhất để nhảy ra khỏi nhiều tầng một cách có kiểm soát, và chỉ nhảy **ra ngoài**, không nhảy tới chỗ tùy ý được.

---

## 3.7 Labeled continue

`continue nhãn` bỏ qua phần còn lại của **lần lặp hiện tại của vòng mang nhãn**, chuyển sang lần lặp tiếp theo của vòng đó:

```java
rows:
for (int i = 0; i < matrix.length; i++) {
    for (int j = 0; j < matrix[i].length; j++) {
        if (matrix[i][j] < 0) {
            System.out.println("Hàng " + i + " có số âm, bỏ qua");
            continue rows;      // sang hàng tiếp theo
        }
    }
    System.out.println("Hàng " + i + " hợp lệ");
}
```

Khi gặp số âm, vòng `j` dừng, lệnh in "hợp lệ" bị bỏ qua, và vòng `i` sang hàng kế tiếp.

---

## 3.8 Thay nhãn bằng method

Nhãn hợp lệ nhưng **ít gặp** trong code thực tế, và nhiều người thấy khó đọc. Cách thay thế phổ biến là **tách vòng lặp lồng nhau thành method** rồi dùng `return`:

```java
static int[] findPosition(int[][] matrix, int target) {
    for (int i = 0; i < matrix.length; i++) {
        for (int j = 0; j < matrix[i].length; j++) {
            if (matrix[i][j] == target) {
                return new int[] {i, j};    // thoát cả hai vòng
            }
        }
    }
    return null;    // không tìm thấy
}
```

Ưu điểm:

- Method có **tên mô tả** việc nó làm.
- Không cần biến cờ hay biến kết quả ở ngoài.
- Dễ viết test riêng cho method.

Hãy biết đọc hiểu nhãn, nhưng khi tự viết thì ưu tiên tách method.

---

## 3.9 Câu hỏi ôn tập

1. `break` và `continue` khác nhau thế nào?
2. In ra kết quả của vòng lặp `for (int i = 0; i < 10; i++)` có `if (i == 4) break;` trước lệnh in.
3. Trong `switch` nằm trong vòng lặp, `break` thoát khỏi đâu?
4. Vì sao `continue` trong `while` dễ gây lặp vô hạn hơn trong `for`?
5. Vòng ngoài chạy 5 lần, vòng trong chạy 4 lần. Thân trong cùng chạy bao nhiêu lần?
6. `break` không có nhãn trong vòng lặp lồng nhau thoát khỏi vòng nào?
7. Viết cú pháp đặt nhãn và thoát hai tầng vòng lặp.
8. `continue outer` làm gì?
9. Java có `goto` không? Labeled break khác `goto` ở điểm nào?
10. Vì sao nên tách vòng lặp lồng nhau thành method thay cho dùng nhãn?
