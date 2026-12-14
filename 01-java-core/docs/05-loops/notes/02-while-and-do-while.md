# 2. while và do while

## Mục lục

1. [Vòng lặp while](#21-vòng-lặp-while)
2. [while chạy thế nào](#22-while-chạy-thế-nào)
3. [Khi nào dùng while](#23-khi-nào-dùng-while)
4. [Vòng lặp do while](#24-vòng-lặp-do-while)
5. [Khi nào dùng do while](#25-khi-nào-dùng-do-while)
6. [So sánh ba loại vòng lặp](#26-so-sánh-ba-loại-vòng-lặp)
7. [Vòng lặp vô hạn](#27-vòng-lặp-vô-hạn)
8. [Đảm bảo vòng lặp sẽ dừng](#28-đảm-bảo-vòng-lặp-sẽ-dừng)
9. [Câu hỏi ôn tập](#29-câu-hỏi-ôn-tập)

---

## 2.1 Vòng lặp while

```java
while (điều kiện) {
    // thân vòng lặp
}
```

`while` lặp lại thân **chừng nào điều kiện còn đúng**. Điều kiện được kiểm tra **trước** mỗi lần lặp.

```java
int balance = 100;
while (balance >= 30) {
    balance -= 30;
    System.out.println("Rút 30, còn " + balance);
}
// Rút 30, còn 70
// Rút 30, còn 40
// Rút 30, còn 10
```

Khác với `for`, `while` không có phần khởi tạo và cập nhật riêng. Lập trình viên phải tự:

1. Khởi tạo biến **trước** vòng lặp.
2. Cập nhật biến **bên trong** thân để điều kiện có lúc trở thành sai.

---

## 2.2 while chạy thế nào

```text
1. Kiểm tra điều kiện
   - false: thoát vòng lặp
   - true: sang bước 2
2. Chạy thân vòng lặp
3. Quay lại bước 1
```

Nếu điều kiện sai ngay từ đầu, thân **không chạy lần nào**:

```java
int n = 0;
while (n > 0) {
    System.out.println("không bao giờ in");
}
```

Mọi vòng `for` đều viết lại được bằng `while` và ngược lại:

```java
for (int i = 0; i < 5; i++) {
    System.out.println(i);
}

// tương đương
int i = 0;
while (i < 5) {
    System.out.println(i);
    i++;
}
```

Điểm khác duy nhất trong ví dụ này là phạm vi của `i`: với `while`, `i` vẫn còn tồn tại sau vòng lặp. Còn một khác biệt nhỏ nữa liên quan tới `continue`, xem [ghi chú 3](03-break-continue-labels.md).

---

## 2.3 Khi nào dùng while

Dùng `while` khi **không biết trước số lần lặp**, chỉ biết **điều kiện dừng**.

Đếm số chữ số của một số:

```java
int n = 12345;
int digits = 0;
while (n > 0) {
    n /= 10;
    digits++;
}
// digits = 5
```

Tính số năm để tiền gửi tăng gấp đôi:

```java
double money = 100_000_000;
double target = money * 2;
int years = 0;
while (money < target) {
    money *= 1.06;      // lãi 6% mỗi năm
    years++;
}
// years = 12
```

Đọc dữ liệu tới khi hết:

```java
Scanner sc = new Scanner(System.in);
while (sc.hasNextInt()) {
    int x = sc.nextInt();
    sum += x;
}
```

Thuật toán Euclid tìm ước chung lớn nhất:

```java
int a = 48, b = 18;
while (b != 0) {
    int r = a % b;
    a = b;
    b = r;
}
// a = 6
```

---

## 2.4 Vòng lặp do while

```java
do {
    // thân vòng lặp
} while (điều kiện);
```

Điểm khác biệt duy nhất: **điều kiện được kiểm tra sau** khi chạy thân. Vì vậy thân **luôn chạy ít nhất một lần**.

```text
1. Chạy thân vòng lặp
2. Kiểm tra điều kiện
   - true: quay lại bước 1
   - false: thoát vòng lặp
```

```java
int n = 0;
do {
    System.out.println("chạy một lần");     // vẫn in ra
} while (n > 0);
```

Chú ý **dấu chấm phẩy** sau `while (điều kiện)`. Thiếu nó sẽ lỗi biên dịch.

Biến dùng trong điều kiện phải được khai báo **bên ngoài** khối `do`, vì điều kiện nằm ngoài ngoặc nhọn:

```java
do {
    int choice = readMenu();
} while (choice != 0);      // lỗi: cannot find symbol choice

int choice;
do {
    choice = readMenu();
} while (choice != 0);      // đúng
```

---

## 2.5 Khi nào dùng do while

Dùng `do while` khi **phải làm một việc trước** rồi mới biết có cần lặp lại không. Trường hợp điển hình là **menu** và **nhập lại tới khi hợp lệ**.

Menu chương trình:

```java
Scanner sc = new Scanner(System.in);
int choice;
do {
    System.out.println("1. Thêm  2. Xóa  0. Thoát");
    choice = sc.nextInt();
    switch (choice) {
        case 1 -> add();
        case 2 -> remove();
        case 0 -> System.out.println("Tạm biệt");
        default -> System.out.println("Lựa chọn không hợp lệ");
    }
} while (choice != 0);
```

Nhập tuổi tới khi hợp lệ:

```java
int age;
do {
    System.out.print("Nhập tuổi từ 1 đến 120: ");
    age = sc.nextInt();
} while (age < 1 || age > 120);
```

Nếu dùng `while`, phải gán giá trị giả cho `age` trước, hoặc lặp lại lệnh nhập hai lần. `do while` diễn đạt ý "hỏi trước, kiểm tra sau" một cách tự nhiên hơn.

Trong code thực tế, `do while` ít gặp hơn nhiều so với `for` và `while`.

---

## 2.6 So sánh ba loại vòng lặp

| | `for` | `while` | `do while` |
|---|---|---|---|
| Kiểm tra điều kiện | Trước khi chạy thân | Trước khi chạy thân | **Sau** khi chạy thân |
| Số lần chạy tối thiểu | 0 | 0 | **1** |
| Khởi tạo và cập nhật | Nằm ngay trong khai báo | Tự viết bên ngoài và bên trong | Tự viết bên ngoài và bên trong |
| Phạm vi biến đếm | Chỉ trong vòng lặp | Ngoài vòng lặp | Ngoài vòng lặp |
| Phù hợp khi | Biết số lần lặp, duyệt theo chỉ số | Biết điều kiện dừng | Phải chạy ít nhất một lần |

---

## 2.7 Vòng lặp vô hạn

**Vòng lặp vô hạn**, infinite loop, là vòng lặp có điều kiện không bao giờ trở thành sai.

### Vô hạn có chủ đích

Một số chương trình được thiết kế để chạy mãi cho tới khi có tín hiệu dừng: server chờ request, game loop, chương trình đọc lệnh. Hai cách viết phổ biến:

```java
while (true) {
    String cmd = sc.nextLine();
    if (cmd.equals("exit")) {
        break;
    }
    execute(cmd);
}

for (;;) {
    // tương đương while (true)
}
```

Vòng lặp vô hạn có chủ đích **phải có lối thoát**: `break`, `return`, hoặc exception.

Trình biên dịch biết `while (true)` không bao giờ tự kết thúc. Nếu không có `break`, code phía sau vòng lặp sẽ bị báo lỗi `unreachable statement`.

### Vô hạn do bug

Đây là lỗi làm chương trình treo, CPU chạy liên tục:

```java
// quên cập nhật biến
int i = 0;
while (i < 10) {
    System.out.println(i);
    // thiếu i++
}

// cập nhật sai chiều
for (int i = 0; i < 10; i--) { }

// dấu chấm phẩy sau while
int k = 0;
while (k < 10);     // vòng lặp rỗng chạy mãi, k không bao giờ tăng
{
    k++;
}
```

Khi chạy trong IDE mà chương trình bị treo, bấm nút Stop màu đỏ. Trong terminal, bấm `Ctrl + C`.

---

## 2.8 Đảm bảo vòng lặp sẽ dừng

Trước khi viết một vòng `while`, tự trả lời ba câu hỏi:

1. **Biến nào** quyết định điều kiện?
2. Biến đó **thay đổi ở đâu** trong thân vòng lặp?
3. Mỗi lần thay đổi có **tiến gần hơn** tới điều kiện dừng không?

Ví dụ với `while (n > 0) { n /= 10; }`: biến `n`, giảm ở mỗi lần lặp bằng phép chia, chắc chắn có lúc về 0. Vòng lặp an toàn.

Cẩn thận các trường hợp sau, nhìn tưởng sẽ dừng nhưng thật ra không:

```java
// sai số số thực: d không bao giờ đúng bằng 1.0
for (double d = 0; d != 1.0; d += 0.1) { }

// tràn số: b không bao giờ đạt 200, quay vòng về -128
for (byte b = 0; b < 200; b++) { }

// dịch phải số âm: dừng mãi ở -1, không bao giờ về 0
int n = -5;
while (n != 0) { n >>= 1; }     // -5, -3, -2, -1, -1, -1...
```

Cách phòng tránh:

- Dùng `int` làm biến đếm, không dùng `double`, `float` hay `byte`.
- Dùng `<`, `>`, `<=`, `>=` trong điều kiện thay cho `!=` khi có thể. Nhảy qua giá trị đích thì vòng lặp vẫn dừng.
- Với vòng lặp có thể chạy lâu do dữ liệu ngoài, đặt thêm giới hạn số lần lặp tối đa.

---

## 2.9 Câu hỏi ôn tập

1. `while` và `for` khác nhau ở điểm nào? Viết lại một vòng `for` bằng `while`.
2. Khi nào nên dùng `while` thay cho `for`? Cho hai ví dụ.
3. `do while` khác `while` thế nào? Thân chạy tối thiểu mấy lần?
4. Vì sao biến trong điều kiện của `do while` phải khai báo ngoài khối `do`?
5. Vì sao `do while` hợp với menu và nhập dữ liệu?
6. Vòng lặp vô hạn có chủ đích cần có gì?
7. Kể ba nguyên nhân gây vòng lặp vô hạn do bug.
8. Vì sao `for (double d = 0; d != 1.0; d += 0.1)` không dừng?
9. Vì sao `for (byte b = 0; b < 200; b++)` không dừng?
10. Ba câu hỏi nên tự trả lời trước khi viết một vòng `while` là gì?
