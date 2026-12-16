# 2. Từ khóa final

## Mục lục

1. [final ở ba vị trí](#21-final-ở-ba-vị-trí)
2. [Biến final](#22-biến-final)
3. [Tham chiếu final không phải object bất biến](#23-tham-chiếu-final-không-phải-object-bất-biến)
4. [Field final và blank final](#24-field-final-và-blank-final)
5. [Effectively final](#25-effectively-final)
6. [Method final và class final](#26-method-final-và-class-final)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 final ở ba vị trí

| Vị trí | Ý nghĩa |
|---|---|
| Biến: local, tham số, field | **Chỉ gán một lần** |
| Method | Class con **không override** được |
| Class | **Không** ai `extends` được |

Ý chung của `final`: "đây là bản cuối cùng, không thay đổi nữa".

---

## 2.2 Biến final

```java
final int max = 100;
max = 200;              // lỗi: cannot assign a value to final variable max

final double rate;      // khai báo trước, gán sau
if (vip) rate = 0.2;
else rate = 0.1;        // đúng: mỗi nhánh gán đúng một lần
rate = 0.3;             // lỗi: variable rate might already have been assigned
```

Tham số `final`:

```java
void process(final String input) {
    input = input.trim();       // lỗi
}
```

Vì sao nên dùng `final` cho biến:

- Người đọc biết ngay giá trị không đổi, đỡ phải dò cả method.
- Trình biên dịch bắt lỗi vô tình gán lại.
- Biến `final` dùng được trong lambda và class lồng.

Nhiều đội để IDE tự thêm `final` cho field. Với biến local, phổ biến hơn là viết method ngắn và không gán lại biến thay vì ghi `final` khắp nơi.

---

## 2.3 Tham chiếu final không phải object bất biến

Đây là điểm hay nhầm nhất:

```java
final List<String> names = new ArrayList<>();
names.add("An");                    // ĐƯỢC: sửa nội dung object
names.add("Bình");
names = new ArrayList<>();          // LỖI: gán lại tham chiếu

final int[] arr = {1, 2, 3};
arr[0] = 99;                        // ĐƯỢC
arr = new int[5];                   // LỖI
```

```text
names (final) ───────> [ "An", "Bình" ]
       không trỏ sang chỗ khác được      nội dung vẫn sửa được
```

`final` chỉ khóa **biến**, không khóa **object** mà biến trỏ tới. Muốn object không đổi phải dùng kiểu bất biến:

```java
final List<String> names = List.of("An", "Bình");
names.add("Chi");       // UnsupportedOperationException lúc chạy
```

Hoặc thiết kế class bất biến như đã học ở phần 10.

---

## 2.4 Field final và blank final

Field `final` phải được gán **đúng một lần** trước khi constructor kết thúc. Có ba chỗ gán:

```java
public class Order {
    private final String id = UUID.randomUUID().toString();    // tại khai báo
    private final LocalDateTime createdAt;
    private final List<Item> items;

    {
        createdAt = LocalDateTime.now();                        // trong khối khởi tạo
    }

    public Order(List<Item> items) {
        this.items = List.copyOf(items);                        // trong constructor
    }
}
```

Field `final` không gán tại khai báo gọi là **blank final**. Nếu có constructor nào **quên** gán, trình biên dịch báo lỗi:

```text
variable items not initialized in the default constructor
```

Field `static final` phải gán tại khai báo hoặc trong khối `static`.

Lợi ích của field `final`:

- Object không thể ở trạng thái "nửa vời" thiếu dữ liệu.
- Là bước đầu tiên để làm class bất biến.
- An toàn hơn khi chia sẻ giữa các thread: JVM đảm bảo thread khác thấy giá trị đã gán xong sau khi constructor kết thúc.

Field được tiêm qua constructor trong Spring thường khai báo `private final`.

---

## 2.5 Effectively final

Biến **effectively final** là biến không ghi `final` nhưng **không bao giờ bị gán lại** sau lần gán đầu. Trình biên dịch coi nó như `final`.

Lambda và class lồng chỉ dùng được biến local `final` hoặc effectively final:

```java
String prefix = "Xin chào ";            // effectively final
names.forEach(n -> System.out.println(prefix + n));     // được

int count = 0;
names.forEach(n -> count++);
// lỗi: local variables referenced from a lambda expression must be final or effectively final
```

Lý do: lambda có thể chạy sau khi method đã kết thúc, khi biến local không còn. Java chép **giá trị** vào lambda, nên giá trị đó phải không đổi để tránh hiểu nhầm.

Cách sửa thường gặp:

```java
long count = names.stream().filter(n -> n.startsWith("A")).count();    // dùng stream
int[] counter = {0};                                                    // mẹo mảng một phần tử, hạn chế dùng
AtomicInteger counter = new AtomicInteger();                            // an toàn với nhiều thread
```

---

## 2.6 Method final và class final

Đã học ở phần 11, nhắc lại:

```java
public class Account {
    public final double getBalance() { return balance; }   // class con không ghi đè
}

public final class Money { ... }                            // không ai extends được
```

| Dùng `final` cho | Khi nào |
|---|---|
| Method | Logic quan trọng không cho class con thay đổi, method khung trong template method |
| Class | Class bất biến như `String`, class tiện ích như `Math`, class không thiết kế để kế thừa |

Method `private` và `static` vốn không override được, nên ghi thêm `final` là thừa.

---

## 2.7 Câu hỏi ôn tập

1. `final` có ý nghĩa gì với biến, method, class?
2. `final List<String> names` có thêm phần tử được không? Gán lại được không?
3. Làm sao để danh sách thật sự không đổi?
4. Blank final là gì? Có những chỗ nào gán được field `final`?
5. Nêu ba lợi ích của field `final`.
6. Effectively final là gì?
7. Vì sao lambda chỉ dùng được biến local effectively final?
8. Ghi `final` cho method `private` có tác dụng gì không?
