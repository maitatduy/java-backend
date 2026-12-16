# 1. Câu lệnh if

## Mục lục

1. [Luồng rẽ nhánh là gì](#11-luồng-rẽ-nhánh-là-gì)
2. [if](#12-if)
3. [if else](#13-if-else)
4. [else if](#14-else-if)
5. [if lồng nhau](#15-if-lồng-nhau)
6. [Dangling else](#16-dangling-else)
7. [Luôn dùng ngoặc nhọn](#17-luôn-dùng-ngoặc-nhọn)
8. [Bẫy dấu chấm phẩy](#18-bẫy-dấu-chấm-phẩy)
9. [Bẫy trong điều kiện](#19-bẫy-trong-điều-kiện)
10. [Phạm vi biến trong khối if](#110-phạm-vi-biến-trong-khối-if)
11. [if else và toán tử ba ngôi](#111-if-else-và-toán-tử-ba-ngôi)
12. [Câu hỏi ôn tập](#112-câu-hỏi-ôn-tập)

---

## 1.1 Luồng rẽ nhánh là gì

Mặc định, Java chạy các câu lệnh **từ trên xuống dưới**, lần lượt từng dòng. Câu lệnh **rẽ nhánh**, tiếng Anh là conditional statement hoặc branching, cho phép chương trình **chọn chạy hoặc bỏ qua** một đoạn code tùy theo một điều kiện.

```text
          Điều kiện?
         /          \
      true          false
       |              |
    Khối if      Khối else
         \          /
       Lệnh tiếp theo
```

Java có hai nhóm câu lệnh rẽ nhánh:

| Nhóm | Dùng khi |
|---|---|
| `if`, `if else`, `else if` | Điều kiện là biểu thức `boolean` bất kỳ, kể cả khoảng giá trị |
| `switch` | So sánh một giá trị với nhiều hằng cụ thể |

---

## 1.2 if

```java
if (điều kiện) {
    // chạy khi điều kiện là true
}
```

```java
int age = 20;
if (age >= 18) {
    System.out.println("Đủ tuổi");
}
System.out.println("Kết thúc");   // luôn chạy
```

Điều kiện **bắt buộc là kiểu `boolean`**. Khác với C hay JavaScript, Java không tự coi số khác 0 là đúng hay chuỗi rỗng là sai:

```java
int count = 5;
if (count) { }              // lỗi: incompatible types: int cannot be converted to boolean
if (count > 0) { }          // đúng

String name = "";
if (name) { }               // lỗi
if (!name.isEmpty()) { }    // đúng
```

Điều kiện có thể là:

- Một biến `boolean`: `if (isActive)`.
- Một phép so sánh: `if (age >= 18)`.
- Biểu thức logic: `if (age >= 18 && hasTicket)`.
- Một method trả về `boolean`: `if (list.isEmpty())`.

Với biến `boolean`, viết trực tiếp thay vì so sánh với `true`:

```java
if (isActive == true) { }   // thừa
if (isActive) { }           // gọn hơn

if (isActive == false) { }  // thừa
if (!isActive) { }          // gọn hơn
```

---

## 1.3 if else

`else` chứa đoạn code chạy khi điều kiện **sai**. Luôn có đúng **một** trong hai nhánh được chạy.

```java
if (score >= 5) {
    System.out.println("Đạt");
} else {
    System.out.println("Trượt");
}
```

`else` không có điều kiện riêng, nó là "mọi trường hợp còn lại".

---

## 1.4 else if

Khi có nhiều hơn hai trường hợp, nối các điều kiện bằng `else if`:

```java
double score = 7.2;
String grade;

if (score >= 8) {
    grade = "Giỏi";
} else if (score >= 6.5) {
    grade = "Khá";
} else if (score >= 5) {
    grade = "Trung bình";
} else {
    grade = "Yếu";
}
```

Cách Java chạy chuỗi này:

1. Kiểm tra điều kiện **từ trên xuống**.
2. Gặp điều kiện đúng **đầu tiên** thì chạy nhánh đó và **bỏ qua toàn bộ** các nhánh còn lại.
3. Không điều kiện nào đúng thì chạy `else`, nếu có.

Vì dừng ở điều kiện đúng đầu tiên, **thứ tự rất quan trọng**. Viết sai thứ tự sẽ làm nhánh phía sau không bao giờ chạy:

```java
// sai: điểm 9 cũng lọt vào nhánh đầu
if (score >= 5) {
    grade = "Trung bình";
} else if (score >= 8) {
    grade = "Giỏi";            // không bao giờ tới được
}
```

Quy tắc: **đặt điều kiện hẹp nhất, khắt khe nhất lên trước**.

Cũng nhờ dừng sớm, các nhánh sau không cần lặp lại điều kiện đã loại trừ:

```java
} else if (score >= 6.5 && score < 8) {   // thừa: score < 8 đã chắc chắn
} else if (score >= 6.5) {                // đủ
```

### Nhiều if rời và một chuỗi else if

```java
// chuỗi else if: chỉ chạy tối đa một nhánh
if (x > 0) { a(); }
else if (x > 10) { b(); }   // không bao giờ chạy

// nhiều if rời: mỗi if được kiểm tra độc lập
if (x > 0) { a(); }
if (x > 10) { b(); }        // x = 20 thì cả a và b đều chạy
```

Chọn cách viết theo ý định: các trường hợp **loại trừ nhau** thì dùng `else if`, các kiểm tra **độc lập** thì dùng nhiều `if`.

---

## 1.5 if lồng nhau

Có thể đặt `if` bên trong `if`:

```java
if (user != null) {
    if (user.isActive()) {
        if (user.hasRole("ADMIN")) {
            showAdminPanel();
        }
    }
}
```

Lồng nhiều tầng làm code khó đọc, thường gọi là **arrow code** vì thụt lề tạo thành hình mũi tên. Có hai cách làm phẳng:

```java
// gộp điều kiện bằng &&
if (user != null && user.isActive() && user.hasRole("ADMIN")) {
    showAdminPanel();
}

// return sớm, xem ghi chú 4
if (user == null) return;
if (!user.isActive()) return;
if (user.hasRole("ADMIN")) showAdminPanel();
```

Cách gộp bằng `&&` an toàn nhờ short-circuit: nếu `user` là `null` thì các vế sau không được gọi.

---

## 1.6 Dangling else

Khi `if` lồng nhau mà **không có ngoặc nhọn**, câu hỏi đặt ra là `else` thuộc về `if` nào:

```java
if (a > 0)
    if (b > 0)
        System.out.println("cả hai dương");
else
    System.out.println("a không dương?");
```

Thụt lề khiến người đọc tưởng `else` thuộc `if (a > 0)`. Nhưng quy tắc của Java là: **`else` luôn gắn với `if` gần nhất phía trên chưa có `else`**. Thụt lề không có ý nghĩa gì với trình biên dịch.

Vì vậy đoạn code trên thật ra là:

```java
if (a > 0) {
    if (b > 0) {
        System.out.println("cả hai dương");
    } else {
        System.out.println("a không dương?");   // chạy khi a > 0 và b <= 0
    }
}
```

Với `a = -1`, không có gì được in ra, trái với ý định. Cách sửa là dùng ngoặc nhọn để chỉ rõ:

```java
if (a > 0) {
    if (b > 0) {
        System.out.println("cả hai dương");
    }
} else {
    System.out.println("a không dương");
}
```

---

## 1.7 Luôn dùng ngoặc nhọn

Nếu không có ngoặc nhọn, `if` chỉ quản lý **đúng một câu lệnh** ngay sau nó:

```java
if (isAdmin)
    grantAccess();
    logAccess();        // luôn chạy, dù thụt lề trông như thuộc if
```

Trình biên dịch hiểu là:

```java
if (isAdmin) {
    grantAccess();
}
logAccess();
```

Lỗi này càng dễ xảy ra khi người khác thêm một dòng vào sau này. Một sự cố bảo mật nổi tiếng năm 2014 trong thư viện SSL của Apple, thường gọi là "goto fail", xuất phát từ đúng kiểu lỗi này: một dòng bị lặp lại ngoài khối `if` khiến bước kiểm tra chứng chỉ luôn bị bỏ qua.

Quy tắc trong hầu hết coding convention, kể cả Google Java Style: **luôn dùng ngoặc nhọn**, kể cả khi khối chỉ có một dòng. Ngoại lệ được chấp nhận rộng rãi là guard clause ngắn trên cùng một dòng:

```java
if (o == null) return;
```

---

## 1.8 Bẫy dấu chấm phẩy

Dấu `;` đứng một mình là một **câu lệnh rỗng**. Đặt nó ngay sau điều kiện sẽ kết thúc `if` tại đó:

```java
if (balance < 0); {
    blockAccount();     // luôn chạy
}
```

Trình biên dịch hiểu là:

```java
if (balance < 0) {
    // không làm gì
}
{
    blockAccount();     // một khối lệnh độc lập
}
```

Code vẫn biên dịch được và không có lỗi nào, nên rất khó phát hiện. IDE như IntelliJ sẽ cảnh báo, hãy để ý các cảnh báo đó.

Lỗi tương tự với `else`:

```java
if (x > 0) {
    positive();
} else; {
    negative();         // luôn chạy
}
```

---

## 1.9 Bẫy trong điều kiện

| Viết sai | Vấn đề | Nên viết |
|---|---|---|
| `if (count)` | `int` không phải `boolean` | `if (count > 0)` |
| `if (ok = true)` | Gán thay vì so sánh, luôn đúng | `if (ok)` |
| `if (s == "yes")` | So địa chỉ object | `if ("yes".equals(s))` |
| `if (s.isEmpty() && s != null)` | Gọi method trước khi kiểm tra `null` | `if (s != null && s.isEmpty())` |
| `if (0.1 + 0.2 == 0.3)` | Sai số số thực | So sánh hiệu với epsilon |
| `if (18 <= age <= 60)` | Không so sánh chuỗi được | `if (age >= 18 && age <= 60)` |
| `if (isAdmin \|\| isOwner && isActive)` | `&&` ưu tiên hơn `\|\|` | Thêm cặp ngoặc tròn theo đúng ý |

Các lỗi này đã được giải thích ở bài [Toán tử](../../03-operators/notes/README.md). Ở đây chỉ nhấn mạnh rằng chúng **hay xuất hiện nhất bên trong `if`**.

---

## 1.10 Phạm vi biến trong khối if

Biến khai báo bên trong khối `{ }` của `if` chỉ tồn tại trong khối đó:

```java
if (score >= 5) {
    String message = "Đạt";
}
System.out.println(message);    // lỗi: cannot find symbol
```

Muốn dùng sau `if`, khai báo biến **trước** `if`:

```java
String message;
if (score >= 5) {
    message = "Đạt";
} else {
    message = "Trượt";
}
System.out.println(message);    // hợp lệ
```

Trình biên dịch kiểm tra **definite assignment**: biến phải chắc chắn đã được gán ở **mọi** nhánh trước khi dùng. Nếu thiếu `else`, sẽ có lỗi:

```java
String message;
if (score >= 5) {
    message = "Đạt";
}
System.out.println(message);    // lỗi: variable message might not have been initialized
```

Phần này đã được nhắc tới ở bài [Biến](../../01-variables/notes/README.md).

---

## 1.11 if else và toán tử ba ngôi

| | `if else` | Toán tử ba ngôi |
|---|---|---|
| Loại | Câu lệnh, không có giá trị | Biểu thức, có giá trị |
| Nội dung mỗi nhánh | Nhiều câu lệnh tùy ý | Đúng một giá trị |
| Dùng khi | Logic dài, có tác dụng phụ | Chọn một trong hai giá trị để gán hoặc trả về |

```java
// if else: hợp lý vì mỗi nhánh làm nhiều việc
if (order.isPaid()) {
    ship(order);
    sendEmail(order);
} else {
    remind(order);
}

// ba ngôi: hợp lý vì chỉ chọn một giá trị
String label = order.isPaid() ? "Đã thanh toán" : "Chưa thanh toán";
```

Không dùng ba ngôi chỉ để gọi method có tác dụng phụ, và tránh lồng nhiều tầng.

---

## 1.12 Câu hỏi ôn tập

1. Vì sao `if (count)` lỗi biên dịch trong Java?
2. Trong chuỗi `else if`, Java chạy bao nhiêu nhánh? Vì sao thứ tự điều kiện quan trọng?
3. Nhiều `if` rời và một chuỗi `else if` khác nhau thế nào?
4. Dangling else là gì? `else` gắn với `if` nào?
5. Vì sao nên luôn dùng ngoặc nhọn, kể cả khi khối chỉ có một dòng?
6. `if (x > 0); { doIt(); }` chạy thế nào khi `x = -1`?
7. Vì sao `if (ok = true)` biên dịch được nhưng lại là bug?
8. Biến khai báo trong khối `if` có dùng được sau khối đó không?
9. Vì sao khai báo `String msg;` rồi chỉ gán trong `if` mà thiếu `else` thì không in được `msg`?
10. Khi nào dùng `if else`, khi nào dùng toán tử ba ngôi?
