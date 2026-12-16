# 1. Thành viên static

## Mục lục

1. [static là gì](#11-static-là-gì)
2. [Field static](#12-field-static)
3. [Method static](#13-method-static)
4. [Khối static](#14-khối-static)
5. [Thứ tự khởi tạo](#15-thứ-tự-khởi-tạo)
6. [Khi nào class được nạp](#16-khi-nào-class-được-nạp)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 static là gì

`static` nghĩa là **thuộc về class**, không thuộc về từng object.

| | Thành viên instance | Thành viên static |
|---|---|---|
| Thuộc về | Từng object | Class |
| Số bản sao | Mỗi object một bản | Một bản duy nhất cho cả class |
| Truy cập qua | `object.member` | `ClassName.member` |
| Tồn tại khi | Có object | Class được nạp vào JVM |
| Lưu ở | Heap, trong object | Vùng nhớ của class |

Ví dụ đời thường: trong một lớp học, **tên** là của từng học sinh, còn **sĩ số lớp** là của cả lớp. Sĩ số là `static`.

---

## 1.2 Field static

```java
public class Student {
    private static int count = 0;       // chung cho mọi Student
    private final int id;               // riêng từng Student
    private final String name;

    public Student(String name) {
        this.name = name;
        this.id = ++count;              // mỗi object mới tăng biến chung
    }

    public static int getCount() { return count; }
}

new Student("An");
new Student("Bình");
System.out.println(Student.getCount());     // 2
```

```text
Vùng nhớ class Student:  count = 2
Heap:  Student{id=1, name="An"}   Student{id=2, name="Bình"}
```

Dùng field `static` cho:

- Bộ đếm chung, như số object đã tạo.
- Hằng số, kết hợp với `final`, xem [ghi chú 3](03-constants-and-utility-classes.md).
- Cache dùng chung, như bảng tra cứu.

Cẩn thận: field `static` thay đổi được là **trạng thái toàn cục**. Nó khó test, dễ lỗi khi nhiều thread cùng sửa, và tồn tại suốt vòng đời chương trình. Hạn chế dùng.

---

## 1.3 Method static

Method `static` gọi qua tên class, **không cần object**:

```java
Math.max(3, 5);
Integer.parseInt("42");
String.valueOf(3.14);
List.of(1, 2, 3);
```

Quy tắc quan trọng: method `static` **không có `this`**, nên không truy cập trực tiếp được thành viên instance:

```java
public class Counter {
    private int value;

    public static void reset() {
        value = 0;          // lỗi: non-static variable value cannot be referenced from a static context
        this.value = 0;     // lỗi: không có this
    }
}
```

| Từ | Gọi field, method instance | Gọi field, method static |
|---|---|---|
| Method instance | Được | Được |
| Method static | **Không**, trừ khi qua một object cụ thể | Được |

Đây là lý do `main` là `static`: JVM gọi `main` khi **chưa có object nào**. Muốn gọi method instance từ `main` phải tạo object trước.

Khi nào viết method `static`:

- Method không dùng trạng thái của object, chỉ dựa vào tham số: `Math.abs(x)`.
- Method tạo object, gọi là static factory: `List.of(...)`, `LocalDate.of(...)`.

Method `static` không bị override, chỉ bị che, như đã học ở phần 11. Luôn gọi qua tên class, không gọi qua biến object.

---

## 1.4 Khối static

**Khối static** chạy **một lần** khi class được nạp, dùng để khởi tạo field `static` phức tạp:

```java
public class CountryCodes {
    private static final Map<String, String> CODES = new HashMap<>();

    static {
        CODES.put("VN", "Việt Nam");
        CODES.put("JP", "Nhật Bản");
        CODES.put("US", "Hoa Kỳ");
        System.out.println("Đã nạp bảng mã quốc gia");
    }

    public static String nameOf(String code) {
        return CODES.getOrDefault(code, "Không rõ");
    }
}
```

So sánh với khối khởi tạo instance đã học ở phần 9:

| | Khối `static { }` | Khối `{ }` |
|---|---|---|
| Chạy khi | Class được nạp | Mỗi lần tạo object |
| Số lần | Một lần | Mỗi object một lần |
| Truy cập | Chỉ thành viên static | Cả instance lẫn static |

Nếu khối `static` ném exception, class không dùng được và JVM báo `ExceptionInInitializerError`.

---

## 1.5 Thứ tự khởi tạo

```java
class Init {
    static int a = log("static field");
    int b = log("instance field");

    static { log("static block"); }
    { log("instance block"); }

    Init() { log("constructor"); }

    static int log(String s) { System.out.println(s); return 0; }
}

new Init();
System.out.println("--");
new Init();
```

```text
static field
static block
instance field
instance block
constructor
--
instance field
instance block
constructor
```

Quy tắc:

1. Phần `static` chạy **một lần**, khi class được nạp, theo thứ tự viết trong code.
2. Phần instance chạy **mỗi lần** tạo object: field và khối khởi tạo theo thứ tự viết, rồi tới thân constructor.

Khi có kế thừa, toàn bộ phần `static` của class cha chạy trước phần `static` của class con, sau đó mới tới phần instance từ cha xuống con:

```text
static cha  ->  static con  ->  instance cha, constructor cha  ->  instance con, constructor con
```

---

## 1.6 Khi nào class được nạp

JVM nạp và khởi tạo class **lười**, chỉ khi lần đầu cần tới:

| Hành động | Có khởi tạo class không |
|---|---|
| `new MyClass()` | Có |
| Gọi method `static` | Có |
| Đọc hoặc gán field `static` bình thường | Có |
| Khởi tạo class con | Có, khởi tạo class cha trước |
| Đọc hằng số lúc biên dịch như `static final int C = 5` | **Không** |
| Khai báo biến `MyClass x;` | Không |

```java
class Lazy {
    static { System.out.println("Lazy loaded"); }
    static final int C = 5;
    static int v = 7;
}

System.out.println(Lazy.C);     // 5, KHÔNG in "Lazy loaded"
System.out.println(Lazy.v);     // in "Lazy loaded" rồi 7
```

`Lazy.C` là hằng số lúc biên dịch, trình biên dịch đã chép giá trị `5` thẳng vào chỗ dùng, nên không cần nạp class. Chi tiết về nạp class sẽ học ở phần 26.

---

## 1.7 Câu hỏi ôn tập

1. Thành viên `static` khác thành viên instance ở những điểm nào?
2. Vì sao method `static` không truy cập được field instance?
3. Vì sao `main` phải là `static`?
4. Khi nào nên viết method `static`?
5. Vì sao nên hạn chế field `static` thay đổi được?
6. Khối `static` chạy khi nào và mấy lần?
7. Viết thứ tự chạy khi tạo hai object của một class có đủ field static, khối static, field instance, khối instance, constructor.
8. Đọc `Lazy.C` với `C` là `static final int C = 5` có làm class được khởi tạo không? Vì sao?
