# 2. Câu lệnh switch

## Mục lục

1. [switch dùng để làm gì](#21-switch-dùng-để-làm-gì)
2. [Cú pháp switch cổ điển](#22-cú-pháp-switch-cổ-điển)
3. [break và fall-through](#23-break-và-fall-through)
4. [Gộp nhiều case](#24-gộp-nhiều-case)
5. [default](#25-default)
6. [Kiểu dữ liệu dùng được với switch](#26-kiểu-dữ-liệu-dùng-được-với-switch)
7. [Quy tắc cho giá trị case](#27-quy-tắc-cho-giá-trị-case)
8. [switch với String và enum](#28-switch-với-string-và-enum)
9. [Phạm vi biến trong switch](#29-phạm-vi-biến-trong-switch)
10. [switch mũi tên](#210-switch-mũi-tên)
11. [Câu hỏi ôn tập](#211-câu-hỏi-ôn-tập)

---

## 2.1 switch dùng để làm gì

`switch` so sánh **một giá trị** với **nhiều hằng cụ thể** và nhảy tới nhánh khớp. Nó thay thế cho chuỗi `else if` dài khi mọi điều kiện đều có dạng `x == hằng`:

```java
// else if: lặp lại day == nhiều lần
if (day == 1) {
    name = "Thứ hai";
} else if (day == 2) {
    name = "Thứ ba";
} else if (day == 3) {
    name = "Thứ tư";
} else {
    name = "Không rõ";
}

// switch: gọn và rõ ý hơn
switch (day) {
    case 1: name = "Thứ hai"; break;
    case 2: name = "Thứ ba"; break;
    case 3: name = "Thứ tư"; break;
    default: name = "Không rõ";
}
```

`switch` **không** dùng được cho khoảng giá trị như `score >= 8`. Trường hợp đó vẫn phải dùng `if else`.

---

## 2.2 Cú pháp switch cổ điển

```java
switch (biểu thức) {
    case HẰNG_1:
        // các câu lệnh
        break;
    case HẰNG_2:
        // các câu lệnh
        break;
    default:
        // khi không khớp case nào
}
```

Cách hoạt động:

1. Tính giá trị của biểu thức trong `switch`, **một lần duy nhất**.
2. Tìm `case` có hằng bằng giá trị đó và **nhảy tới** vị trí đó.
3. Chạy các câu lệnh **từ vị trí đó trở xuống** cho tới khi gặp `break` hoặc hết khối `switch`.
4. Không có `case` nào khớp thì nhảy tới `default`, nếu có. Không có `default` thì bỏ qua toàn bộ `switch`.

Điểm quan trọng nằm ở bước 3: `case` chỉ là **nhãn để nhảy tới**, không phải ranh giới của một khối lệnh.

---

## 2.3 break và fall-through

`break` thoát khỏi `switch` ngay lập tức. Nếu **thiếu `break`**, Java chạy tiếp các câu lệnh của `case` bên dưới mà **không kiểm tra** giá trị của `case` đó nữa. Hiện tượng này gọi là **fall-through**, chạy tràn.

```java
int n = 1;
switch (n) {
    case 1:
        System.out.println("một");
    case 2:
        System.out.println("hai");
    case 3:
        System.out.println("ba");
        break;
    case 4:
        System.out.println("bốn");
}
```

Kết quả:

```text
một
hai
ba
```

Java nhảy tới `case 1`, in "một", không có `break` nên chạy tiếp "hai", "ba", gặp `break` thì dừng.

Fall-through là **nguồn bug kinh điển** của `switch` cổ điển. Đây là lý do Java 14 thêm cú pháp mũi tên, xem mục [2.10](#210-switch-mũi-tên).

Ngoài `break`, các lệnh sau cũng kết thúc một `case`:

- `return`: thoát khỏi cả method.
- `throw`: ném exception.
- `continue`: khi `switch` nằm trong vòng lặp, chuyển sang vòng lặp tiếp theo.

```java
String dayName(int day) {
    switch (day) {
        case 1: return "Thứ hai";      // không cần break sau return
        case 2: return "Thứ ba";
        default: throw new IllegalArgumentException("Ngày không hợp lệ: " + day);
    }
}
```

---

## 2.4 Gộp nhiều case

Fall-through có một công dụng hợp lệ: **nhiều giá trị dùng chung một xử lý**. Đặt các `case` liền nhau, không có lệnh ở giữa:

```java
switch (month) {
    case 4:
    case 6:
    case 9:
    case 11:
        days = 30;
        break;
    case 2:
        days = isLeap ? 29 : 28;
        break;
    default:
        days = 31;
}
```

Khi cố ý để fall-through mà có code ở giữa, hãy ghi chú rõ để người đọc không tưởng là quên `break`:

```java
case WARNING:
    log(message);
    // cố ý chạy tiếp xuống ERROR
case ERROR:
    notifyAdmin(message);
    break;
```

---

## 2.5 default

`default` xử lý mọi giá trị không khớp `case` nào.

- Không bắt buộc với `switch` dạng câu lệnh.
- Có thể đặt ở **bất kỳ vị trí nào** trong `switch`, nhưng theo quy ước nên đặt cuối cùng.
- Nếu `default` không ở cuối, nó cũng có thể bị fall-through như `case` thường.

Nên luôn có `default`, kể cả khi tin chắc mọi giá trị đều đã được xử lý. Dùng nó để phát hiện dữ liệu bất thường:

```java
default:
    throw new IllegalStateException("Trạng thái không hợp lệ: " + status);
```

---

## 2.6 Kiểu dữ liệu dùng được với switch

| Được | Không được |
|---|---|
| `byte`, `short`, `char`, `int` | `long` |
| `Byte`, `Short`, `Character`, `Integer` | `float`, `double` |
| `String`, từ Java 7 | `boolean` |
| `enum` | |
| Mọi kiểu tham chiếu, chỉ với pattern matching từ Java 21 | |

Vì sao không có `long`, `float`, `double`, `boolean`?

- `switch` cổ điển được thiết kế quanh giá trị `int`. JVM có hai lệnh bytecode riêng cho `switch` là `tableswitch` và `lookupswitch`, đều làm việc với `int`. `byte`, `short`, `char` được nâng lên `int` nên dùng được, còn `long` thì không vừa.
- Số thực có sai số nên so sánh bằng nhau là không đáng tin cậy.
- `boolean` chỉ có hai giá trị, dùng `if else` là đủ.

Với wrapper như `Integer`, Java sẽ unboxing trước khi so sánh. Nếu giá trị là `null` thì ném `NullPointerException`, xem [ghi chú 3](03-switch-expression.md).

---

## 2.7 Quy tắc cho giá trị case

**Giá trị `case` phải là hằng số biết được lúc biên dịch**, tiếng Anh là compile-time constant:

```java
final int LIMIT = 10;
int max = 20;

switch (x) {
    case 1:             // hợp lệ: literal
    case LIMIT:         // hợp lệ: biến final được gán bằng hằng
    case 2 + 3:         // hợp lệ: biểu thức hằng
    case max:           // lỗi: constant expression required
}
```

Các quy tắc khác:

- **Không được trùng** giá trị giữa hai `case`: `duplicate case label`.
- Giá trị `case` phải **vừa với kiểu** của biểu thức `switch`. Ví dụ `switch` trên `byte` không có `case 200`.
- Không dùng được khoảng: `case 1..5` hay `case > 10` đều không có trong Java.

---

## 2.8 switch với String và enum

### String

Từ Java 7, `switch` dùng được với `String`. Việc so sánh dùng `equals`, nên **phân biệt chữ hoa chữ thường**:

```java
String command = "start";
switch (command) {
    case "start":
        start();
        break;
    case "stop":
        stop();
        break;
    default:
        System.out.println("Lệnh không hợp lệ");
}
```

Muốn không phân biệt hoa thường, chuẩn hóa trước: `switch (command.toLowerCase())`.

Bên trong, trình biên dịch dùng `hashCode` của chuỗi để nhảy nhanh tới nhóm `case`, sau đó dùng `equals` để xác nhận.

### enum

`enum` là kiểu có một tập giá trị cố định, rất hợp với `switch`. Với Java 17, bên trong `case` chỉ viết **tên hằng**, không viết kèm tên enum. Từ Java 21 mới được phép viết đầy đủ như `case OrderStatus.PENDING`:

```java
enum OrderStatus { PENDING, PAID, SHIPPED, CANCELLED }

switch (status) {
    case PENDING:               // không viết OrderStatus.PENDING
        remind();
        break;
    case PAID:
        ship();
        break;
    case SHIPPED:
    case CANCELLED:
        break;
}
```

`enum` sẽ được học kỹ ở phần OOP.

---

## 2.9 Phạm vi biến trong switch

Toàn bộ thân `switch` cổ điển là **một khối duy nhất**. Biến khai báo trong một `case` sẽ thấy được ở các `case` phía dưới, gây lỗi khó hiểu:

```java
switch (x) {
    case 1:
        String msg = "một";
        break;
    case 2:
        String msg = "hai";     // lỗi: variable msg is already defined
        break;
}
```

Cách sửa là bọc mỗi `case` trong ngoặc nhọn để tạo khối riêng:

```java
switch (x) {
    case 1: {
        String msg = "một";
        print(msg);
        break;
    }
    case 2: {
        String msg = "hai";
        print(msg);
        break;
    }
}
```

`switch` mũi tên không gặp vấn đề này vì mỗi nhánh vốn là một khối riêng.

---

## 2.10 switch mũi tên

Từ **Java 14**, `case` có thể viết với `->` thay cho `:`. Đây là cú pháp nên dùng trong code mới:

```java
switch (day) {
    case SATURDAY, SUNDAY -> System.out.println("Nghỉ");
    case FRIDAY -> {
        System.out.println("Sắp nghỉ");
        planWeekend();
    }
    default -> System.out.println("Đi làm");
}
```

| Đặc điểm | `case ... :` | `case ... ->` |
|---|---|---|
| Fall-through | Có, phải nhớ `break` | **Không bao giờ** |
| Gộp case | Viết nhiều `case` liền nhau | Dấu phẩy: `case 1, 2, 3 ->` |
| Nội dung mỗi nhánh | Nhiều câu lệnh, không cần ngoặc | Một biểu thức, một lệnh `throw`, hoặc một khối `{ }` |
| Phạm vi biến | Chung cho cả `switch` | Riêng cho từng nhánh |

Viết lại ví dụ số ngày trong tháng:

```java
switch (month) {
    case 4, 6, 9, 11 -> days = 30;
    case 2 -> days = isLeap ? 29 : 28;
    default -> days = 31;
}
```

Không được trộn `:` và `->` trong cùng một `switch`.

Cú pháp mũi tên còn cho phép `switch` **trả về giá trị**, tức switch expression, là nội dung của ghi chú tiếp theo.

---

## 2.11 Câu hỏi ôn tập

1. Khi nào nên dùng `switch` thay cho chuỗi `else if`? Khi nào không dùng được?
2. Fall-through là gì? Cho `n = 1` và các `case` thiếu `break`, chương trình in ra gì?
3. Ngoài `break`, những lệnh nào kết thúc một `case`?
4. Làm thế nào để nhiều giá trị dùng chung một xử lý trong `switch` cổ điển và `switch` mũi tên?
5. `switch` có dùng được với `long`, `double`, `boolean` không? Vì sao?
6. Giá trị `case` phải thỏa mãn điều kiện gì? `case max:` với `max` là biến thường có hợp lệ không?
7. `switch` với `String` có phân biệt chữ hoa chữ thường không?
8. Trong `case` của `enum`, viết `case PAID` hay `case OrderStatus.PAID`?
9. Vì sao khai báo cùng tên biến trong hai `case` khác nhau bị lỗi?
10. `switch` mũi tên khác `switch` cổ điển ở những điểm nào?
