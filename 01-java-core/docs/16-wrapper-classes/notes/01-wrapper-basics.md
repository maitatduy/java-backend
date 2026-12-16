# 1. Cơ bản về wrapper class

## Mục lục

1. [Tám wrapper class](#11-tám-wrapper-class)
2. [Vì sao cần wrapper](#12-vì-sao-cần-wrapper)
3. [Tạo object wrapper](#13-tạo-object-wrapper)
4. [Wrapper là bất biến](#14-wrapper-là-bất-biến)
5. [Wrapper có thể null](#15-wrapper-có-thể-null)
6. [Primitive hay wrapper](#16-primitive-hay-wrapper)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Tám wrapper class

Mỗi kiểu primitive có một **wrapper class** tương ứng trong `java.lang`, "bọc" giá trị primitive thành object:

| Primitive | Wrapper | Kích thước | Class cha |
|---|---|---|---|
| `byte` | `Byte` | 8 bit | `Number` |
| `short` | `Short` | 16 bit | `Number` |
| `int` | **`Integer`** | 32 bit | `Number` |
| `long` | `Long` | 64 bit | `Number` |
| `float` | `Float` | 32 bit | `Number` |
| `double` | `Double` | 64 bit | `Number` |
| `char` | **`Character`** | 16 bit | `Object` |
| `boolean` | `Boolean` | | `Object` |

Hai tên khác quy luật là `Integer` và `Character`. Sáu kiểu số đều kế thừa `Number`, nên có các method `intValue()`, `longValue()`, `doubleValue()`.

Mọi wrapper class đều:

- Là `final`, không kế thừa được.
- Bất biến.
- Cài đặt `Comparable`.
- Ghi đè `equals`, `hashCode`, `toString`.

---

## 1.2 Vì sao cần wrapper

### Collection và generics chỉ chứa object

```java
List<int> nums = new ArrayList<>();         // lỗi: unexpected type, required: reference, found: int
List<Integer> nums = new ArrayList<>();     // đúng
Map<String, Integer> stock = new HashMap<>();
Optional<Double> price = Optional.of(9.5);
```

Generics, học ở phần 18, chỉ làm việc với kiểu tham chiếu. Đây là lý do chính wrapper tồn tại.

### Biểu diễn "không có giá trị"

```java
int age = 0;            // 0 tuổi hay chưa nhập?
Integer age = null;     // rõ ràng: chưa có dữ liệu
```

Rất phổ biến khi đọc dữ liệu từ database: cột `NULL` trong SQL ánh xạ thành `null` trong Java.

### Chứa method tiện ích

```java
Integer.parseInt("42");
Integer.MAX_VALUE;
Character.isDigit('5');
Double.isNaN(x);
```

### Dùng với API nhận Object

```java
Object o = 5;                           // tự bọc thành Integer
System.out.printf("%d%n", 5);           // printf nhận Object...
```

---

## 1.3 Tạo object wrapper

```java
Integer a = Integer.valueOf(42);        // cách chuẩn
Integer b = 42;                         // autoboxing, gọi valueOf ngầm
Integer c = Integer.valueOf("42");      // từ chuỗi
Integer d = new Integer(42);            // KHÔNG dùng: deprecated từ Java 9, sẽ bị xóa
```

Vì sao dùng `valueOf` thay vì `new`:

- `valueOf` **dùng lại** object đã cache cho giá trị nhỏ, tiết kiệm bộ nhớ, xem ghi chú 3.
- `new` luôn tạo object mới.
- Constructor của wrapper đã bị đánh dấu `@Deprecated(forRemoval = true)`.

Lấy lại giá trị primitive:

```java
Integer boxed = 42;
int x = boxed.intValue();       // tường minh
int y = boxed;                  // unboxing tự động
double z = boxed.doubleValue(); // chuyển sang kiểu số khác
```

---

## 1.4 Wrapper là bất biến

Object wrapper **không thay đổi được** giá trị bên trong:

```java
Integer count = 5;
count++;                // tạo object MỚI có giá trị 6, gán cho count
```

Thực chất `count++` là:

```java
count = Integer.valueOf(count.intValue() + 1);
```

Hệ quả: truyền `Integer` vào method rồi tăng nó **không ảnh hưởng** bên ngoài, giống hệt `String`:

```java
static void increase(Integer n) {
    n++;                // n trỏ sang object mới, biến bên ngoài không đổi
}

Integer x = 10;
increase(x);
System.out.println(x);  // 10
```

---

## 1.5 Wrapper có thể null

Đây vừa là lợi thế vừa là nguồn lỗi lớn nhất:

```java
Integer score = null;           // hợp lệ
int s = score;                  // NullPointerException khi unboxing
```

Giá trị mặc định khi là field:

| Field | Giá trị mặc định |
|---|---|
| `int count;` | `0` |
| `Integer count;` | `null` |
| `boolean active;` | `false` |
| `Boolean active;` | `null` |

Một field `Boolean` có **ba** trạng thái: `true`, `false`, `null`. Hữu ích khi cần phân biệt "chưa trả lời", nhưng dễ gây NPE trong `if (user.getActive())`.

---

## 1.6 Primitive hay wrapper

| Tình huống | Dùng |
|---|---|
| Biến local, vòng lặp, tính toán | **Primitive** |
| Phần tử collection, tham số generic | Wrapper, bắt buộc |
| Giá trị có thể "không có" | Wrapper, hoặc `Optional` |
| Field entity ánh xạ cột cho phép `NULL` | Wrapper |
| Khóa chính entity JPA | `Long id`, vì entity chưa lưu có id `null` |
| Field DTO nhận từ JSON có thể thiếu | Wrapper để phân biệt thiếu và bằng `0` |
| Mảng lớn số liệu | Primitive `int[]`, tiết kiệm bộ nhớ nhiều lần |

So sánh chi phí:

| | `int` | `Integer` |
|---|---|---|
| Bộ nhớ | 4 byte | Khoảng 16 byte object cộng 4 hoặc 8 byte tham chiếu |
| Lưu ở | Stack hoặc trong object | Heap |
| Có thể `null` | Không | Có |
| Tốc độ tính toán | Nhanh | Chậm hơn do boxing |

Mặc định: **dùng primitive**, chỉ dùng wrapper khi có lý do.

---

## 1.7 Câu hỏi ôn tập

1. Kể tên tám wrapper class. Hai tên nào khác quy luật?
2. Nêu ba lý do cần wrapper class.
3. Vì sao dùng `Integer.valueOf(42)` thay vì `new Integer(42)`?
4. `count++` với `Integer count` thực chất làm gì?
5. Truyền `Integer` vào method rồi tăng nó, biến bên ngoài có đổi không?
6. Giá trị mặc định của field `Integer` và field `int` là gì?
7. Vì sao khóa chính entity thường là `Long` thay vì `long`?
8. Khi nào nên dùng primitive, khi nào dùng wrapper?
