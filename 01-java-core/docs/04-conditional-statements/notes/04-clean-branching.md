# 4. Viết rẽ nhánh gọn gàng

## Mục lục

1. [Vì sao cần quan tâm](#41-vì-sao-cần-quan-tâm)
2. [Guard clause và return sớm](#42-guard-clause-và-return-sớm)
3. [Gộp và đặt tên cho điều kiện](#43-gộp-và-đặt-tên-cho-điều-kiện)
4. [Bỏ else thừa](#44-bỏ-else-thừa)
5. [Trả về boolean trực tiếp](#45-trả-về-boolean-trực-tiếp)
6. [Chọn if hay switch](#46-chọn-if-hay-switch)
7. [Thay switch bằng dữ liệu](#47-thay-switch-bằng-dữ-liệu)
8. [Bảng lỗi thường gặp](#48-bảng-lỗi-thường-gặp)
9. [Câu hỏi ôn tập](#49-câu-hỏi-ôn-tập)

---

## 4.1 Vì sao cần quan tâm

Trong code backend, phần lớn logic nghiệp vụ là rẽ nhánh: kiểm tra dữ liệu đầu vào, kiểm tra quyền, xử lý theo trạng thái đơn hàng. Rẽ nhánh viết rối sẽ dẫn tới:

- Khó đọc: phải giữ trong đầu nhiều tầng điều kiện cùng lúc.
- Dễ sai: bỏ sót trường hợp, nhánh `else` gắn nhầm chỗ.
- Khó sửa: thêm một điều kiện mới phải sửa nhiều chỗ.

Các kỹ thuật dưới đây không thay đổi kết quả chương trình, chỉ làm code **phẳng hơn và rõ ý hơn**.

---

## 4.2 Guard clause và return sớm

**Guard clause** là các câu lệnh kiểm tra đặt ở **đầu method**, loại bỏ trường hợp không hợp lệ bằng `return` hoặc `throw` ngay lập tức. Sau đó, phần còn lại của method chỉ còn xử lý trường hợp chính.

Trước khi áp dụng, code lồng nhiều tầng:

```java
void pay(Order order) {
    if (order != null) {
        if (!order.isPaid()) {
            if (order.total() > 0) {
                charge(order);
                sendReceipt(order);
            } else {
                throw new IllegalArgumentException("Tổng tiền không hợp lệ");
            }
        }
    }
}
```

Sau khi áp dụng guard clause:

```java
void pay(Order order) {
    if (order == null) return;
    if (order.isPaid()) return;
    if (order.total() <= 0) {
        throw new IllegalArgumentException("Tổng tiền không hợp lệ");
    }

    charge(order);
    sendReceipt(order);
}
```

Lợi ích:

- Luồng chính nằm ở **mức thụt lề ngoài cùng**, dễ thấy nhất.
- Mỗi điều kiện lỗi nằm **ngay cạnh** cách xử lý của nó, không bị đẩy xa xuống tận `else` cuối.
- Thêm một điều kiện kiểm tra mới chỉ cần thêm một dòng.

Kỹ thuật này dùng rất nhiều trong Spring Boot service để kiểm tra đầu vào trước khi xử lý nghiệp vụ.

---

## 4.3 Gộp và đặt tên cho điều kiện

Khi điều kiện dài, tách nó ra thành **biến `boolean`** hoặc **method** có tên mô tả ý nghĩa:

```java
// khó đọc
if (user.getAge() >= 18 && user.getAge() <= 65
        && (user.hasLicense() || user.hasPermit())
        && !user.isBanned()) {
    allowRent(user);
}

// dễ đọc
boolean isEligibleAge = user.getAge() >= 18 && user.getAge() <= 65;
boolean hasDocument = user.hasLicense() || user.hasPermit();

if (isEligibleAge && hasDocument && !user.isBanned()) {
    allowRent(user);
}

// hoặc đưa vào method
if (canRent(user)) {
    allowRent(user);
}
```

Tên tốt giúp người đọc hiểu **ý nghĩa nghiệp vụ** của điều kiện mà không cần đọc từng phép so sánh.

Hạn chế điều kiện phủ định kép vì khó hiểu:

```java
if (!isNotValid) { }        // khó đọc
if (isValid) { }            // dễ đọc
```

---

## 4.4 Bỏ else thừa

Khi nhánh `if` kết thúc bằng `return`, `throw`, `break` hoặc `continue`, nhánh `else` là **thừa**:

```java
// có else thừa
String classify(int n) {
    if (n < 0) {
        return "Âm";
    } else {
        if (n == 0) {
            return "Không";
        } else {
            return "Dương";
        }
    }
}

// bỏ else
String classify(int n) {
    if (n < 0) return "Âm";
    if (n == 0) return "Không";
    return "Dương";
}
```

Code ngắn hơn, ít tầng hơn, và kết quả giống hệt.

---

## 4.5 Trả về boolean trực tiếp

Một mẫu dư thừa hay gặp ở người mới học:

```java
// dư thừa
boolean isAdult(int age) {
    if (age >= 18) {
        return true;
    } else {
        return false;
    }
}

// gọn
boolean isAdult(int age) {
    return age >= 18;
}
```

Tương tự khi gán:

```java
boolean ok = score >= 5 ? true : false;     // dư thừa
boolean ok = score >= 5;                    // gọn
```

Biểu thức so sánh **đã là `boolean`**, không cần bọc trong `if` hay toán tử ba ngôi.

---

## 4.6 Chọn if hay switch

| Tình huống | Nên dùng | Lý do |
|---|---|---|
| So sánh khoảng giá trị như `score >= 8` | `if else` | `switch` không hỗ trợ khoảng |
| Điều kiện kết hợp nhiều biến | `if else` | `switch` chỉ xét một giá trị |
| Một biến so với nhiều hằng | `switch` | Gọn, rõ ý |
| Xử lý theo từng hằng của `enum` | switch expression | Trình biên dịch kiểm tra đầy đủ |
| Chọn một giá trị để gán hoặc trả về | switch expression hoặc ba ngôi | Có giá trị, không cần biến tạm |
| Phân loại theo kiểu object | Pattern matching, Java 21 | Gọn hơn chuỗi `instanceof` |
| Chỉ hai trường hợp | `if else` hoặc ba ngôi | `switch` hai nhánh là thừa |

---

## 4.7 Thay switch bằng dữ liệu

Khi `switch` chỉ dùng để **ánh xạ một giá trị sang một giá trị khác**, có thể thay bằng một cấu trúc dữ liệu như `Map`:

```java
// switch
double rate = switch (country) {
    case "VN" -> 0.10;
    case "US" -> 0.07;
    case "JP" -> 0.08;
    default -> 0.0;
};

// Map
Map<String, Double> TAX_RATES = Map.of(
        "VN", 0.10,
        "US", 0.07,
        "JP", 0.08);

double rate = TAX_RATES.getOrDefault(country, 0.0);
```

Ưu điểm của `Map` là dữ liệu có thể đọc từ file cấu hình hoặc database mà không cần sửa code. `Map` sẽ được học ở phần Collection.

Khi mỗi trường hợp có **hành vi** khác nhau phức tạp, cách làm trong OOP là dùng **đa hình**: mỗi loại là một class có method riêng, thay cho một `switch` lớn. Phần này sẽ gặp ở bài OOP.

---

## 4.8 Bảng lỗi thường gặp

| Lỗi | Hậu quả | Cách tránh |
|---|---|---|
| `if (x > 0);` | Khối phía sau luôn chạy | Không đặt `;` sau điều kiện, để ý cảnh báo IDE |
| `if` không có ngoặc nhọn, thêm dòng thứ hai | Dòng thứ hai luôn chạy | Luôn dùng ngoặc nhọn |
| Dangling else | `else` gắn nhầm `if` | Dùng ngoặc nhọn với `if` lồng nhau |
| Sai thứ tự `else if` | Nhánh sau không bao giờ chạy | Điều kiện hẹp đặt trước |
| `if (ok = true)` | Luôn đúng | Viết `if (ok)` |
| `if (s == "yes")` | So địa chỉ, có thể sai | `"yes".equals(s)` |
| Quên `break` trong `case :` | Chạy tràn sang `case` dưới | Dùng `case ->` |
| `switch` trên giá trị `null` | `NullPointerException` | Kiểm tra `null` trước, hoặc `case null` với Java 21 |
| Thiếu `default` trong switch expression trên `int` | Lỗi biên dịch | Thêm `default` |
| Dùng `default` cho `enum` | Thêm hằng mới không bị phát hiện | Liệt kê đủ các hằng |
| Biến trùng tên giữa các `case :` | Lỗi biên dịch | Bọc `case` trong `{ }` hoặc dùng `case ->` |
| `if` lồng nhiều tầng | Khó đọc, dễ sai | Guard clause, gộp điều kiện |

---

## 4.9 Câu hỏi ôn tập

1. Guard clause là gì? Viết lại một đoạn `if` lồng ba tầng bằng guard clause.
2. Vì sao nên đặt tên cho các điều kiện dài?
3. Khi nào nhánh `else` là thừa?
4. Viết lại `if (age >= 18) return true; else return false;` cho gọn.
5. Khi nào chọn `if else`, khi nào chọn `switch`?
6. Vì sao với `enum` nên dùng switch expression liệt kê đủ hằng?
7. Khi nào có thể thay `switch` bằng `Map`? Ưu điểm là gì?
8. Kể ba lỗi thường gặp với `if` và ba lỗi thường gặp với `switch`.
