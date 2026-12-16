# 1. Cơ bản về lambda

## Mục lục

1. [Vì sao cần lambda](#11-vì-sao-cần-lambda)
2. [Cú pháp lambda](#12-cú-pháp-lambda)
3. [Lambda và functional interface](#13-lambda-và-functional-interface)
4. [Suy luận kiểu](#14-suy-luận-kiểu)
5. [Bắt biến từ bên ngoài](#15-bắt-biến-từ-bên-ngoài)
6. [this trong lambda](#16-this-trong-lambda)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao cần lambda

Trước Java 8, muốn truyền **một đoạn hành vi** vào method phải viết anonymous class:

```java
Collections.sort(names, new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return Integer.compare(a.length(), b.length());
    }
});
```

Năm dòng, nhưng ý thật chỉ là "so sánh theo độ dài". Từ Java 8, **lambda** viết lại thành:

```java
names.sort((a, b) -> Integer.compare(a.length(), b.length()));
```

**Lambda** là một **hàm không tên** có thể gán vào biến, truyền làm tham số, trả về từ method. Lambda mở đường cho phong cách **lập trình hàm** trong Java: Stream API, `Optional`, `CompletableFuture` đều dựa trên nó.

| Lợi ích | Giải thích |
|---|---|
| Ngắn gọn | Bỏ phần khai báo thừa |
| Truyền hành vi | Method nhận "cách làm" như một tham số |
| Đọc như mô tả | `filter(u -> u.isActive())` gần với câu nói thường |
| Nền tảng cho Stream | Xử lý collection theo kiểu khai báo |

---

## 1.2 Cú pháp lambda

```text
(tham số) -> thân
```

| Dạng | Ví dụ |
|---|---|
| Không tham số | `() -> System.out.println("Hi")` |
| Một tham số, bỏ được ngoặc | `x -> x * 2` |
| Nhiều tham số | `(a, b) -> a + b` |
| Ghi rõ kiểu | `(int a, int b) -> a + b` |
| Dùng `var`, Java 11 | `(var a, var b) -> a + b` |
| Thân là một biểu thức | `s -> s.length()`, tự trả về giá trị |
| Thân là khối lệnh | `s -> { log(s); return s.length(); }` |

Quy tắc:

- Thân là **biểu thức** thì không viết `return` và không có dấu chấm phẩy.
- Thân là **khối** `{ }` thì phải viết `return` nếu có giá trị trả về.
- Hoặc ghi kiểu cho mọi tham số, hoặc không ghi cho tham số nào.

```java
x -> { return x * 2; }      // đúng
x -> return x * 2;          // sai
x -> { x * 2 }              // sai: khối phải có câu lệnh
```

Lambda nên **ngắn**, một tới ba dòng. Dài hơn thì tách thành method có tên rồi dùng method reference.

---

## 1.3 Lambda và functional interface

Lambda không có kiểu riêng. Kiểu của lambda là một **functional interface**: interface có **đúng một** abstract method, như đã học ở phần 13.

```java
@FunctionalInterface
interface Calculator {
    int calc(int a, int b);
}

Calculator add = (a, b) -> a + b;
Calculator mul = (a, b) -> a * b;
add.calc(2, 3);     // 5
mul.calc(2, 3);     // 6
```

Lambda chính là **phần cài đặt** cho method trừu tượng duy nhất đó. Tham số và kiểu trả về của lambda phải khớp với method đó.

Cùng một lambda có thể gán cho các functional interface khác nhau nếu chữ ký khớp:

```java
Runnable r = () -> System.out.println("chạy");
Thread t = new Thread(() -> System.out.println("chạy"));    // tham số kiểu Runnable

Callable<String> c = () -> "kết quả";
Supplier<String> s = () -> "kết quả";
```

Không gán lambda cho biến không phải functional interface được:

```java
Object o = () -> {};    // lỗi: Object is not a functional interface
var f = x -> x * 2;     // lỗi: cannot infer type for local variable f
```

---

## 1.4 Suy luận kiểu

Trình biên dịch suy ra kiểu tham số của lambda từ **ngữ cảnh**, gọi là **target typing**:

```java
Comparator<String> byLength = (a, b) -> a.length() - b.length();
// a, b được suy ra là String từ Comparator<String>

List<User> users = ...;
users.removeIf(u -> u.getAge() < 18);
// u là User vì removeIf nhận Predicate<? super User>
```

Vì vậy hầu như không bao giờ phải ghi kiểu tham số. Chỉ ghi khi cần thêm annotation hoặc khi trình biên dịch không suy ra được trong trường hợp overload mơ hồ.

---

## 1.5 Bắt biến từ bên ngoài

Lambda dùng được biến local bên ngoài, gọi là **capture**, nếu biến đó **final hoặc effectively final**:

```java
String prefix = "Xin chào ";
names.forEach(n -> System.out.println(prefix + n));     // được

int count = 0;
names.forEach(n -> count++);
// lỗi: local variables referenced from a lambda expression must be final or effectively final
```

Lý do đã học ở phần 14: lambda có thể chạy **sau khi** method kết thúc, trên một thread khác. Java chép **giá trị** của biến vào lambda, nên giá trị phải không đổi để tránh nhầm lẫn và lỗi giữa các thread.

Field của object và biến `static` **không** bị ràng buộc này, vì chúng sống trên heap:

```java
class Counter {
    private int count;
    void countAll(List<String> items) {
        items.forEach(i -> count++);    // được: count là field, thật ra là this.count
    }
}
```

Được nhưng không nên: sửa trạng thái bên ngoài trong lambda gây lỗi khó thấy khi chạy song song. Dùng giá trị trả về thay vì sửa biến bên ngoài:

```java
long count = names.stream().filter(n -> n.startsWith("A")).count();
```

---

## 1.6 this trong lambda

| | Anonymous class | Lambda |
|---|---|---|
| `this` trỏ tới | Chính object anonymous | Object **bao bên ngoài** |
| Tạo class mới | Có, file `Outer$1.class` | Không, dùng `invokedynamic` |
| Có field, nhiều method | Được | Không |
| Che biến bên ngoài | Được khai báo biến trùng tên | Không được trùng tên biến local |

```java
class Greeter {
    String name = "outer";

    void test() {
        Runnable lambda = () -> System.out.println(this.name);      // "outer"

        Runnable anon = new Runnable() {
            String name = "anon";
            public void run() { System.out.println(this.name); }    // "anon"
        };
    }
}
```

Lambda không tạo phạm vi mới cho tên biến:

```java
int x = 1;
Function<Integer, Integer> f = x -> x + 1;     // lỗi: variable x is already defined
```

---

## 1.7 Câu hỏi ôn tập

1. Lambda giải quyết vấn đề gì của anonymous class?
2. Viết lambda nhận hai số nguyên và trả về tổng, ở dạng biểu thức và dạng khối.
3. Kiểu của một lambda là gì?
4. Vì sao `var f = x -> x * 2;` lỗi?
5. Target typing là gì?
6. Vì sao lambda chỉ bắt được biến local effectively final? Field thì sao?
7. `this` trong lambda và trong anonymous class khác nhau thế nào?
