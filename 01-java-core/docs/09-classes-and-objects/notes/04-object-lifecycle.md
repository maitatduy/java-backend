# 4. Object trong bộ nhớ và lớp Object

## Mục lục

1. [Biến tham chiếu và gán object](#41-biến-tham-chiếu-và-gán-object)
2. [null và NullPointerException](#42-null-và-nullpointerexception)
3. [Lớp Object](#43-lớp-object)
4. [toString](#44-tostring)
5. [equals và hashCode](#45-equals-và-hashcode)
6. [Object chứa object khác](#46-object-chứa-object-khác)
7. [Garbage collector](#47-garbage-collector)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Biến tham chiếu và gán object

Giống mảng, gán biến object chỉ **sao chép địa chỉ**, không tạo object mới:

```java
Student a = new Student("An", 20);
Student b = a;              // a và b cùng trỏ tới một object
b.age = 21;
System.out.println(a.age);  // 21
```

```text
a ----+
      +---->  Student { name = "An", age = 21 }
b ----+
```

Truyền object vào method cũng vậy: method sửa được field của object. Xem lại [truyền tham trị](../../08-methods/notes/02-parameters-and-pass-by-value.md).

Muốn có bản sao độc lập, phải tạo object mới và chép từng field, thường bằng một **copy constructor**:

```java
Student(Student other) {
    this(other.name, other.age);
}
Student c = new Student(a);     // object mới, cùng dữ liệu
```

---

## 4.2 null và NullPointerException

`null` nghĩa là biến **không trỏ tới object nào**. Gọi method hoặc truy cập field qua `null` gây `NullPointerException`, viết tắt NPE:

```java
Student s = null;
s.describe();               // NullPointerException
```

Từ Java 14, thông báo NPE chỉ rõ biến nào là `null`:

```text
Cannot invoke "Student.describe()" because "s" is null
```

Cách phòng tránh:

- Khởi tạo field trong constructor, đặc biệt field là collection: `courses = new ArrayList<>()`.
- Kiểm tra `null` ở đầu method nhận dữ liệu từ bên ngoài.
- Dùng `Objects.requireNonNull(name, "name")` để báo lỗi sớm và rõ ràng.
- Trả về collection rỗng thay vì `null`.
- Dùng `Optional` cho giá trị có thể vắng mặt, học ở phần 22-optional.

---

## 4.3 Lớp Object

Mọi class trong Java đều **ngầm kế thừa** `java.lang.Object`. Vì thế mọi object đều có các method sau:

| Method | Mặc định làm gì | Thường ghi đè |
|---|---|---|
| `toString()` | Trả về `TênClass@mãBăm` | Có |
| `equals(Object o)` | So sánh `==`, tức cùng object | Có |
| `hashCode()` | Số nguyên suy từ định danh object | Có, đi cùng `equals` |
| `getClass()` | Trả về thông tin class lúc chạy | Không, là `final` |
| `clone()` | Sao chép nông, cần `Cloneable` | Hiếm, nên dùng copy constructor |

Kế thừa và ghi đè, tiếng Anh là override, sẽ học kỹ ở phần 11-inheritance. Ở đây chỉ cần biết cú pháp `@Override`.

---

## 4.4 toString

```java
Student s = new Student("An", 20);
System.out.println(s);      // Student@1b6d3586
```

`println` và phép nối chuỗi tự gọi `toString()`. Ghi đè để in thông tin có ích:

```java
@Override
public String toString() {
    return "Student{name='" + name + "', age=" + age + "}";
}

System.out.println(s);      // Student{name='An', age=20}
```

`@Override` không bắt buộc nhưng **nên có**: trình biên dịch báo lỗi nếu bạn viết sai tên như `tostring`. IntelliJ sinh sẵn bằng Alt + Insert, chọn `toString()`.

---

## 4.5 equals và hashCode

### Vấn đề

```java
Student a = new Student("An", 20);
Student b = new Student("An", 20);
a == b              // false: hai object khác nhau
a.equals(b)         // false: equals mặc định chính là ==
```

Với nhiều class, hai object **cùng dữ liệu** nên được coi là bằng nhau, ví dụ hai `Money` cùng số tiền, hai `Point` cùng tọa độ.

### Ghi đè equals

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;                         // cùng object
    if (o == null || getClass() != o.getClass()) return false;
    Student other = (Student) o;
    return age == other.age && Objects.equals(name, other.name);
}
```

### Ghi đè hashCode cùng lúc

```java
@Override
public int hashCode() {
    return Objects.hash(name, age);
}
```

**Hợp đồng** giữa hai method: nếu `a.equals(b)` là `true` thì `a.hashCode() == b.hashCode()` **bắt buộc** phải đúng. Chiều ngược lại không bắt buộc.

Ghi đè `equals` mà quên `hashCode` sẽ làm `HashSet`, `HashMap` hoạt động sai:

```java
Set<Student> set = new HashSet<>();
set.add(new Student("An", 20));
set.contains(new Student("An", 20));    // false nếu thiếu hashCode
```

Chi tiết về hợp đồng này sẽ học lại ở phần 19-collections. Trong thực tế dùng IDE sinh code, hoặc dùng `record` từ Java 16, học ở phần 17-enums-and-records, vì record tự có `equals`, `hashCode`, `toString`.

---

## 4.6 Object chứa object khác

Field có thể có kiểu là một class khác. Quan hệ này gọi là **has-a**, có một:

```java
class Address {
    String city;
    String street;
}

class Customer {
    String name;
    Address address;                    // Customer có một Address
    List<Order> orders = new ArrayList<>();     // Customer có nhiều Order
}

Customer c = new Customer();
c.address = new Address();
c.address.city = "Hà Nội";
```

Dùng quan hệ has-a, gọi là **composition**, để ghép các class nhỏ thành class lớn. Đây là cách thiết kế được ưu tiên hơn kế thừa trong nhiều trường hợp.

Chú ý chuỗi dấu chấm `c.address.city`: nếu `c.address` là `null` thì ném NPE.

---

## 4.7 Garbage collector

Java không có lệnh xóa object. **Bộ thu gom rác**, tiếng Anh là garbage collector, viết tắt GC, tự động giải phóng object **không còn biến nào trỏ tới**.

```java
Student s = new Student("An", 20);
s = new Student("Bình", 21);    // object "An" không còn ai trỏ tới, đủ điều kiện bị thu gom
s = null;                       // object "Bình" cũng vậy
```

- Object đủ điều kiện thu gom khi **không thể truy cập** từ bất kỳ biến đang sống nào.
- GC chạy khi JVM thấy cần, bạn không điều khiển được chính xác thời điểm.
- `System.gc()` chỉ là gợi ý, JVM có thể bỏ qua.
- Method `finalize()` đã bị đánh dấu lỗi thời từ Java 9, không nên dùng.
- Rò rỉ bộ nhớ vẫn xảy ra trong Java khi bạn **vô tình giữ tham chiếu**, ví dụ thêm object vào một `static List` mà không bao giờ xóa.

Cách GC hoạt động chi tiết sẽ học ở phần 26-jvm-memory-and-gc.

---

## 4.8 Câu hỏi ôn tập

1. Sau `Student b = a; b.age = 30;` thì `a.age` bằng bao nhiêu?
2. Copy constructor là gì? Viết một ví dụ.
3. Nêu bốn cách phòng tránh `NullPointerException`.
4. Mọi class đều kế thừa class nào? Kể tên ba method có sẵn.
5. `toString` mặc định trả về gì? Vì sao nên có `@Override`?
6. Vì sao `a.equals(b)` trả về `false` dù hai object cùng dữ liệu?
7. Hợp đồng giữa `equals` và `hashCode` là gì? Quên `hashCode` gây lỗi gì?
8. Composition là gì?
9. Khi nào một object đủ điều kiện bị garbage collector thu gom?
