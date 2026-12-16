# 2. Autoboxing và unboxing

## Mục lục

1. [Autoboxing và unboxing là gì](#21-autoboxing-và-unboxing-là-gì)
2. [Khi nào xảy ra](#22-khi-nào-xảy-ra)
3. [NullPointerException khi unboxing](#23-nullpointerexception-khi-unboxing)
4. [Bẫy toán tử ba ngôi](#24-bẫy-toán-tử-ba-ngôi)
5. [Bẫy remove của List](#25-bẫy-remove-của-list)
6. [Chi phí hiệu năng](#26-chi-phí-hiệu-năng)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Autoboxing và unboxing là gì

Từ Java 5, trình biên dịch **tự động** chuyển đổi giữa primitive và wrapper:

| Tên | Hướng | Trình biên dịch chèn |
|---|---|---|
| **Autoboxing** | primitive sang wrapper | `Integer.valueOf(x)` |
| **Unboxing** | wrapper sang primitive | `x.intValue()` |

```java
Integer a = 10;             // Integer a = Integer.valueOf(10);
int b = a;                  // int b = a.intValue();
Integer c = a + b;          // Integer c = Integer.valueOf(a.intValue() + b);
```

Tiện lợi, nhưng vì chuyển đổi **ngầm**, các lỗi liên quan rất khó nhìn thấy khi đọc code.

---

## 2.2 Khi nào xảy ra

| Tình huống | Ví dụ | Xảy ra |
|---|---|---|
| Gán | `Integer x = 5;` | Autoboxing |
| Gán ngược | `int y = x;` | Unboxing |
| Truyền tham số | `list.add(5)` | Autoboxing |
| Toán tử số học | `x + 1`, `x++` | Unboxing rồi autoboxing |
| So sánh `<`, `>` | `x > 3` | Unboxing |
| Điều kiện | `if (flag)` với `Boolean flag` | Unboxing |
| Vòng lặp for-each | `for (int n : list)` | Unboxing từng phần tử |
| Trả về | `return 5;` với kiểu trả về `Integer` | Autoboxing |

Chú ý: toán tử `==` giữa **hai wrapper** **không** unboxing, nó so sánh tham chiếu. Xem ghi chú 3.

---

## 2.3 NullPointerException khi unboxing

Unboxing một `null` gây NPE, và dòng code trông **hoàn toàn vô hại**:

```java
Map<String, Integer> stock = new HashMap<>();
int count = stock.get("iphone");            // NPE: get trả null, unboxing null
```

```java
Integer quantity = order.getQuantity();     // null nếu chưa nhập
if (quantity > 0) { ... }                   // NPE

Boolean active = user.getActive();          // null
if (active) { ... }                         // NPE

long total = 0;
for (Integer price : prices) {              // list có phần tử null
    total += price;                         // NPE
}
```

Cách phòng tránh:

```java
int count = stock.getOrDefault("iphone", 0);
if (quantity != null && quantity > 0) { ... }
if (Boolean.TRUE.equals(active)) { ... }    // an toàn với null
int q = Objects.requireNonNullElse(quantity, 0);
```

Từ Java 14, thông điệp NPE cho biết rõ: `Cannot invoke "java.lang.Integer.intValue()" because ... is null`. Thấy `intValue()`, `booleanValue()` trong thông điệp NPE là dấu hiệu lỗi unboxing.

---

## 2.4 Bẫy toán tử ba ngôi

```java
Integer x = null;
boolean flag = true;
Integer r = flag ? x : 0;       // NullPointerException!
```

Vì sao: một nhánh là `Integer`, nhánh kia là `int`. Theo quy tắc của Java, kết quả toán tử ba ngôi có kiểu **`int`**, nên `x` bị unboxing, dù kết quả cuối lại gán vào `Integer`.

```java
Integer r = flag ? x : Integer.valueOf(0);      // cả hai nhánh là Integer: r = null, không lỗi
```

Quy tắc: trong toán tử ba ngôi, cho hai nhánh **cùng kiểu**, đều wrapper hoặc đều primitive.

---

## 2.5 Bẫy remove của List

`List` có hai method `remove` **overload**:

| Method | Ý nghĩa |
|---|---|
| `remove(int index)` | Xóa phần tử **tại vị trí** |
| `remove(Object o)` | Xóa phần tử **có giá trị** |

```java
List<Integer> list = new ArrayList<>(List.of(1, 2, 3));
list.remove(1);                     // xóa TẠI VỊ TRÍ 1: [1, 3]
list.remove(Integer.valueOf(1));    // xóa GIÁ TRỊ 1:    [3]
```

`list.remove(1)` chọn `remove(int)` vì khớp chính xác không cần boxing. Overload ưu tiên khớp không boxing, như đã học ở phần 8.

Tương tự, `Set<Short>` với `set.remove(i)` khi `i` là `int` sẽ **không xóa được gì**, vì `i` được bọc thành `Integer`, không bao giờ `equals` một `Short`.

---

## 2.6 Chi phí hiệu năng

Mỗi lần autoboxing có thể **tạo object mới** trên heap:

```java
Long sum = 0L;                          // Long, không phải long!
for (long i = 0; i < 1_000_000; i++) {
    sum += i;                           // unbox, cộng, box: tạo khoảng một triệu object Long
}
```

Chỉ cần đổi `Long` thành `long`, đoạn code nhanh hơn nhiều lần và không tạo rác cho bộ gom rác.

Quy tắc:

- Biến tính toán, biến đếm, biến tổng: **luôn primitive**.
- Mảng số lớn: dùng `int[]`, `long[]` thay vì `List<Integer>` nếu hiệu năng quan trọng.
- Stream số: dùng `IntStream`, `mapToInt` thay vì `Stream<Integer>`, học ở phần 21.

```java
int total = list.stream().mapToInt(Integer::intValue).sum();
```

---

## 2.7 Câu hỏi ôn tập

1. Autoboxing và unboxing là gì? Trình biên dịch chèn method nào?
2. Kể năm tình huống xảy ra unboxing.
3. `int count = map.get("k");` có thể lỗi thế nào? Sửa ra sao?
4. Kiểm tra `Boolean active` an toàn với `null` thế nào?
5. Vì sao `Integer r = flag ? x : 0;` có thể NPE khi `x` là `null`?
6. `list.remove(1)` với `List<Integer>` xóa phần tử nào?
7. Vì sao `Long sum = 0L` trong vòng lặp lớn chậm?
