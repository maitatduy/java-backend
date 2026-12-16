# 3. Switch expression

## Mục lục

1. [Câu lệnh và biểu thức](#31-câu-lệnh-và-biểu-thức)
2. [Cú pháp switch expression](#32-cú-pháp-switch-expression)
3. [yield](#33-yield)
4. [Phải bao quát mọi trường hợp](#34-phải-bao-quát-mọi-trường-hợp)
5. [Kiểu kết quả](#35-kiểu-kết-quả)
6. [switch và null](#36-switch-và-null)
7. [Pattern matching cho switch](#37-pattern-matching-cho-switch)
8. [Tóm tắt các dạng switch](#38-tóm-tắt-các-dạng-switch)
9. [Câu hỏi ôn tập](#39-câu-hỏi-ôn-tập)

---

## 3.1 Câu lệnh và biểu thức

- **Câu lệnh**, statement, thực hiện một hành động nhưng **không có giá trị**. `if`, `switch` cổ điển, vòng lặp đều là câu lệnh.
- **Biểu thức**, expression, luôn **cho ra một giá trị**. `a + b`, `x > 0`, `a > b ? a : b` đều là biểu thức.

Trước Java 14, muốn dùng `switch` để chọn giá trị, phải khai báo biến trước rồi gán trong từng `case`:

```java
String type;
switch (day) {
    case SATURDAY:
    case SUNDAY:
        type = "Cuối tuần";
        break;
    default:
        type = "Ngày thường";
}
```

Cách này dài, dễ quên `break`, dễ quên gán ở một nhánh. Từ Java 14, `switch` có thể là **biểu thức**, tiếng Anh là switch expression.

---

## 3.2 Cú pháp switch expression

```java
String type = switch (day) {
    case SATURDAY, SUNDAY -> "Cuối tuần";
    default -> "Ngày thường";
};
```

Những điểm cần nhớ:

- Mỗi nhánh `->` **trả về một giá trị**, không có `break`.
- Có **dấu chấm phẩy sau ngoặc nhọn đóng**, vì cả `switch` là vế phải của một câu lệnh gán.
- Dùng được ở mọi nơi cần một giá trị: vế phải phép gán, `return`, tham số method, bên trong biểu thức khác.

```java
return switch (level) {
    case 1 -> "Dễ";
    case 2 -> "Trung bình";
    case 3 -> "Khó";
    default -> throw new IllegalArgumentException("Level không hợp lệ: " + level);
};

System.out.println("Phí: " + switch (type) {
    case "VIP" -> 0;
    default -> 30_000;
});
```

Một nhánh có thể **ném exception** thay vì trả về giá trị, như nhánh `default` ở trên.

---

## 3.3 yield

Khi một nhánh cần **nhiều câu lệnh** trước khi trả về giá trị, dùng khối `{ }` và từ khóa `yield`:

```java
int fee = switch (level) {
    case "VIP" -> 0;
    case "MEMBER" -> 10_000;
    default -> {
        log("Khách vãng lai: tính phí đầy đủ");
        int base = 30_000;
        yield base + tax(base);     // giá trị của nhánh này
    }
};
```

`yield` giống `return` nhưng chỉ thoát khỏi **switch expression**, không thoát khỏi method.

`yield` cũng dùng được với switch expression viết theo kiểu `case ... :` cổ điển:

```java
int days = switch (month) {
    case 4: case 6: case 9: case 11:
        yield 30;
    case 2:
        yield isLeap ? 29 : 28;
    default:
        yield 31;
};
```

Ở dạng này vẫn có thể fall-through nếu thiếu `yield`, nên **ưu tiên dạng mũi tên**.

Lưu ý: không dùng được `return` để thoát method từ bên trong switch expression, và không dùng `break` để trả giá trị.

---

## 3.4 Phải bao quát mọi trường hợp

Switch expression **bắt buộc phải có giá trị cho mọi đầu vào có thể**. Tính chất này gọi là **exhaustive**, đầy đủ.

```java
int n = 5;
String s = switch (n) {
    case 1 -> "một";
    case 2 -> "hai";
};  // lỗi: the switch expression does not cover all possible input values
```

Với `int`, `String`, có vô số giá trị nên **bắt buộc có `default`**.

Với `enum`, nếu đã liệt kê **đủ mọi hằng** thì không cần `default`:

```java
enum Light { RED, YELLOW, GREEN }

String action = switch (light) {
    case RED -> "Dừng";
    case YELLOW -> "Chậm lại";
    case GREEN -> "Đi";
};  // hợp lệ, không cần default
```

Đây là một lợi ích lớn: nếu sau này thêm hằng `BLINKING` vào `Light`, **mọi switch expression thiếu nhánh đó sẽ lỗi biên dịch**, buộc lập trình viên xử lý. Nếu có `default`, lỗi này sẽ không được phát hiện. Vì vậy với `enum`, nên liệt kê đủ các hằng thay vì dùng `default`.

Lưu ý: `switch` dạng **câu lệnh** với `int`, `String`, `enum` thì **không** bắt buộc đầy đủ. Chỉ switch expression mới bắt buộc.

---

## 3.5 Kiểu kết quả

Tất cả các nhánh phải trả về giá trị **tương thích** với nhau. Kiểu của cả biểu thức được xác định theo quy tắc giống toán tử ba ngôi:

```java
var x = switch (n) {
    case 1 -> 10;
    default -> 2.5;
};  // x là double, giá trị 10.0 khi n = 1

int y = switch (n) {
    case 1 -> 10;
    default -> "mười";      // lỗi: String không gán được cho int
};
```

Khi gán vào một biến có kiểu cụ thể, mỗi nhánh phải gán được cho kiểu đó.

---

## 3.6 switch và null

Với `switch` trên kiểu tham chiếu như `String`, wrapper, `enum`, nếu giá trị là `null` thì **ném `NullPointerException`**, kể cả khi có `default`:

```java
String cmd = null;
switch (cmd) {                  // NullPointerException
    case "start" -> start();
    default -> help();
}
```

Với Java 17, phải kiểm tra trước:

```java
if (cmd == null) {
    help();
} else {
    switch (cmd) { ... }
}
```

Từ **Java 21**, có thể xử lý `null` ngay trong `switch`:

```java
switch (cmd) {
    case null -> help();
    case "start" -> start();
    default -> help();
}

// hoặc gộp null với default
switch (cmd) {
    case "start" -> start();
    case null, default -> help();
}
```

---

## 3.7 Pattern matching cho switch

Tính năng này **cần Java 21**. Dự án đang dùng Java 17 nên đoạn code dưới đây sẽ không biên dịch được, phần này để bạn biết và đọc hiểu code Java hiện đại.

Ở bài toán tử, bạn đã gặp pattern matching cho `instanceof`. Java 21 đưa ý tưởng đó vào `switch`: `case` có thể **kiểm tra kiểu** và **khai báo biến** cùng lúc.

```java
static String describe(Object obj) {
    return switch (obj) {
        case null -> "null";
        case Integer i when i > 0 -> "Số nguyên dương " + i;
        case Integer i -> "Số nguyên " + i;
        case String s when s.isBlank() -> "Chuỗi rỗng";
        case String s -> "Chuỗi dài " + s.length();
        default -> "Kiểu khác: " + obj.getClass().getSimpleName();
    };
}
```

Các thành phần:

- `case Integer i`: khớp khi `obj` là `Integer`, và `i` là biến đã được ép sẵn sang `Integer`.
- `when i > 0`: **guard**, điều kiện phụ. Chỉ khớp khi kiểu đúng **và** điều kiện đúng.
- `switch` trên `Object` phải có `default` để đầy đủ.

### Thứ tự case quan trọng

Các `case` được kiểm tra **từ trên xuống**. `case` tổng quát đứng trước `case` cụ thể sẽ làm `case` cụ thể không bao giờ tới được, và trình biên dịch báo lỗi:

```java
case Integer i -> "Số";
case Integer i when i > 0 -> "Số dương";    // lỗi: this case label is dominated by a preceding case label
```

Quy tắc giống `else if`: **cụ thể trước, tổng quát sau**.

### So sánh với chuỗi if instanceof

```java
// Java 17: chuỗi if với instanceof pattern matching
if (obj instanceof Integer i && i > 0) {
    return "Số nguyên dương " + i;
} else if (obj instanceof Integer i) {
    return "Số nguyên " + i;
} else if (obj instanceof String s) {
    return "Chuỗi dài " + s.length();
} else {
    return "Kiểu khác";
}
```

Hai cách cho cùng kết quả. Phiên bản `switch` gọn hơn và được trình biên dịch kiểm tra tính đầy đủ. Pattern matching cho `switch` phát huy sức mạnh nhất khi kết hợp với `sealed interface` và `record`, sẽ gặp lại ở phần OOP.

---

## 3.8 Tóm tắt các dạng switch

| Dạng | Có từ | Trả giá trị | Fall-through | Bắt buộc đầy đủ |
|---|---|---|---|---|
| Câu lệnh, `case :` | Java 1 | Không | Có | Không |
| Câu lệnh, `case ->` | Java 14 | Không | Không | Không, trừ khi dùng pattern |
| Biểu thức, `case ->` | Java 14 | Có | Không | Có |
| Biểu thức, `case :` với `yield` | Java 14 | Có | Có | Có |
| Pattern matching, `case Type t` | Java 21 | Cả hai | Không, khi dùng `->` | Có |

Khuyến nghị cho code mới: **dùng `case ->`**. Cần giá trị thì dùng switch expression.

---

## 3.9 Câu hỏi ôn tập

1. Câu lệnh và biểu thức khác nhau thế nào? Switch expression thuộc loại nào?
2. Vì sao switch expression có dấu chấm phẩy sau ngoặc nhọn đóng?
3. `yield` dùng để làm gì? Khác `return` ở điểm nào?
4. Vì sao switch expression trên `int` bắt buộc có `default`, còn trên `enum` thì có thể không?
5. Vì sao với `enum` nên liệt kê đủ các hằng thay vì dùng `default`?
6. `switch` trên một `String` có giá trị `null` sẽ thế nào? Java 21 giải quyết ra sao?
7. Guard `when` trong pattern matching dùng để làm gì?
8. Vì sao `case Integer i` đặt trước `case Integer i when i > 0` lại bị lỗi biên dịch?
9. Pattern matching cho `switch` cần phiên bản Java nào? Dự án hiện tại dùng được không?
10. Viết lại một chuỗi `if else` so sánh `level` với `1`, `2`, `3` bằng switch expression.
