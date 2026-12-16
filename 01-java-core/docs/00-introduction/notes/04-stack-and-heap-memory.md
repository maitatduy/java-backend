# 4. Bộ nhớ Stack và Heap

## Mục lục

1. [Vì sao cần hiểu Stack và Heap](#41-vì-sao-cần-hiểu-stack-và-heap)
2. [Stack và stack frame](#42-stack-và-stack-frame)
3. [Heap](#43-heap)
4. [Phân tích một ví dụ](#44-phân-tích-một-ví-dụ)
5. [String Pool](#45-string-pool)
6. [So sánh Stack và Heap](#46-so-sánh-stack-và-heap)
7. [Java luôn truyền tham trị](#47-java-luôn-truyền-tham-trị)
8. [Các lỗi bộ nhớ thường gặp](#48-các-lỗi-bộ-nhớ-thường-gặp)
9. [Câu hỏi ôn tập](#49-câu-hỏi-ôn-tập)

---

## 4.1 Vì sao cần hiểu Stack và Heap

Hiểu nơi dữ liệu được lưu giúp trả lời nhiều câu hỏi thực tế:

- Vì sao sửa object trong method lại ảnh hưởng tới biến bên ngoài, còn sửa số nguyên thì không?
- Vì sao `==` giữa hai chuỗi đôi khi đúng, đôi khi sai?
- Vì sao đệ quy quá sâu gây `StackOverflowError`?
- Vì sao biến cục bộ an toàn khi dùng đa luồng, còn object dùng chung thì không?

---

## 4.2 Stack và stack frame

Mỗi thread có một **JVM Stack** riêng. Stack hoạt động theo nguyên tắc **LIFO**: vào sau, ra trước.

Mỗi lần gọi method, JVM tạo một **stack frame** và đẩy lên đỉnh stack. Một stack frame gồm:

| Thành phần | Nội dung |
|---|---|
| **Local variable array** | Tham số của method và các biến cục bộ |
| **Operand stack** | Vùng làm việc tạm để tính toán, ví dụ cộng hai số |
| **Frame data** | Thông tin để trả về nơi gọi và tham chiếu tới constant pool |

Khi method kết thúc, dù trả về bình thường hay ném exception, frame của nó bị lấy ra khỏi stack và toàn bộ biến cục bộ biến mất ngay lập tức. Stack **không cần GC** dọn dẹp.

Những gì nằm trên Stack:

- Biến cục bộ kiểu **primitive**: `int`, `long`, `double`, `boolean`, `char`, `byte`, `short`, `float`. Giá trị nằm trực tiếp trong frame.
- Biến cục bộ kiểu **tham chiếu**: chỉ có **địa chỉ** nằm trên Stack, còn object thật nằm trên Heap.

Vì mỗi thread có stack riêng, biến cục bộ **không bao giờ bị thread khác truy cập**. Đây là lý do biến cục bộ luôn an toàn trong môi trường đa luồng.

---

## 4.3 Heap

**Heap** là vùng nhớ dùng chung, nơi mọi object được tạo ra.

- Mọi biểu thức `new` đều cấp phát trên Heap.
- Mảng cũng là object, nên cũng nằm trên Heap, kể cả mảng số nguyên.
- Field của object, kể cả field kiểu primitive, nằm **bên trong object** trên Heap.
- Object tồn tại cho đến khi không còn tham chiếu nào tới nó và GC thu hồi.
- Nhiều thread có thể cùng truy cập một object, nên cần đồng bộ khi sửa dữ liệu dùng chung.

Một nhầm lẫn phổ biến: "primitive luôn nằm trên Stack". Thực tế:

- Primitive là **biến cục bộ** thì nằm trên Stack.
- Primitive là **field của object** thì nằm trên Heap cùng object đó.
- Primitive là **biến static** thì nằm trong vùng lưu dữ liệu class.

---

## 4.4 Phân tích một ví dụ

```java
public class StackHeapDemo {
    public static void main(String[] args) {
        int age = 20;
        String name = "Duy";
        Person p = new Person(name, age);
        greet(p);
    }

    static void greet(Person person) {
        String msg = "Hello " + person.name;
        System.out.println(msg);
    }
}
```

Diễn biến bộ nhớ từng bước:

1. **Bắt đầu `main`:** frame `main` được đẩy lên stack của thread main.
2. **`int age = 20`:** giá trị 20 nằm trực tiếp trong frame `main`.
3. **`String name = "Duy"`:** chuỗi `"Duy"` là literal nên nằm trong **String Pool** trên Heap. Biến `name` trong frame chỉ giữ địa chỉ của chuỗi này.
4. **`new Person`:** một object `Person` được tạo trên Heap. Field `name` của object trỏ tới cùng chuỗi `"Duy"`, field `age` chứa giá trị 20. Biến `p` trong frame `main` giữ địa chỉ object.
5. **Gọi `greet`:** frame `greet` được đẩy lên đỉnh stack. Tham số `person` nhận **bản sao địa chỉ** từ `p`, nên `person` và `p` cùng trỏ tới một object.
6. **Tạo `msg`:** phép nối chuỗi tạo một object `String` mới `"Hello Duy"` trên Heap. Biến `msg` giữ địa chỉ của nó.
7. **`greet` kết thúc:** frame `greet` bị lấy ra. Biến `person` và `msg` biến mất. Chuỗi `"Hello Duy"` không còn ai tham chiếu và sẽ bị GC thu hồi.
8. **`main` kết thúc:** frame `main` bị lấy ra. Object `Person` không còn tham chiếu, cũng trở thành rác.

---

## 4.5 String Pool

**String Pool** là vùng đặc biệt trong Heap, lưu các chuỗi để dùng lại.

- Mọi **string literal** viết trong mã, ví dụ `"Duy"`, đều được đưa vào pool.
- Hai literal giống nhau dùng **chung một object** trong pool.
- Chuỗi tạo bằng `new String` hoặc sinh ra lúc chạy như phép nối với biến **không** tự động vào pool.
- Method `intern` đưa một chuỗi vào pool và trả về bản trong pool.
- Việc dùng chung an toàn vì `String` là **bất biến**: không thể sửa nội dung sau khi tạo.

Hệ quả với phép so sánh:

```java
String a = "Java";
String b = "Java";
String c = new String("Java");

a == b;        // true: cùng một object trong pool
a == c;        // false: c là object khác trên Heap
a.equals(c);   // true: so sánh nội dung
```

Quy tắc: **luôn dùng `equals` để so sánh nội dung chuỗi**. Toán tử `==` chỉ so sánh địa chỉ.

---

## 4.6 So sánh Stack và Heap

| Tiêu chí | Stack | Heap |
|---|---|---|
| **Lưu gì** | Stack frame, biến cục bộ, tham số, địa chỉ tham chiếu | Object, mảng, String Pool |
| **Phạm vi** | Riêng từng thread | Dùng chung cho mọi thread |
| **Vòng đời** | Theo method, hủy khi method kết thúc | Đến khi không còn tham chiếu và GC thu hồi |
| **Quản lý** | Tự động theo cơ chế LIFO | Garbage Collector |
| **Tốc độ cấp phát** | Rất nhanh | Chậm hơn |
| **Kích thước** | Nhỏ, chỉnh bằng `-Xss` | Lớn, chỉnh bằng `-Xms` và `-Xmx` |
| **An toàn đa luồng** | Có, vì mỗi thread riêng | Không, cần đồng bộ khi dùng chung |
| **Lỗi khi đầy** | `StackOverflowError` | `OutOfMemoryError` |

---

## 4.7 Java luôn truyền tham trị

Java **chỉ có truyền tham trị**, tiếng Anh là pass-by-value. Khi gọi method, giá trị của đối số được **sao chép** vào tham số.

- Với **primitive**, giá trị được sao chép là chính con số. Sửa tham số không ảnh hưởng biến gốc.
- Với **object**, giá trị được sao chép là **địa chỉ**. Tham số và biến gốc trỏ cùng một object.

Từ đó có hai tình huống khác nhau:

```java
static void rename(Person person) {
    person.name = "An";            // sửa object chung
}

static void replace(Person person) {
    person = new Person("Binh", 30); // chỉ đổi bản sao địa chỉ
}
```

- Gọi `rename` thì object bị sửa, biến bên ngoài **thấy** tên mới, vì cả hai cùng trỏ một object.
- Gọi `replace` thì tham số `person` trỏ sang object mới, nhưng biến bên ngoài vẫn trỏ object cũ, nên **không thấy** thay đổi.

Nếu Java truyền tham chiếu thật sự, `replace` sẽ làm biến bên ngoài trỏ sang object mới. Điều đó không xảy ra, chứng tỏ Java truyền tham trị.

---

## 4.8 Các lỗi bộ nhớ thường gặp

### StackOverflowError

- **Nguyên nhân:** stack của thread bị đầy, thường do đệ quy không có điểm dừng hoặc đệ quy quá sâu.
- **Ví dụ:** method gọi lại chính nó mà quên điều kiện dừng.
- **Cách xử lý:** kiểm tra điều kiện dừng, chuyển đệ quy thành vòng lặp, hoặc tăng kích thước stack bằng `-Xss` nếu thật sự cần đệ quy sâu.

### OutOfMemoryError

- **Java heap space:** Heap đầy. Nguyên nhân thường là giữ quá nhiều object, rò rỉ bộ nhớ, hoặc Heap cấu hình quá nhỏ.
- **Metaspace:** nạp quá nhiều class, thường gặp khi sinh class động liên tục.
- **Cách xử lý:** tìm nơi giữ tham chiếu không cần thiết, phân tích heap dump, tăng `-Xmx` nếu ứng dụng thật sự cần nhiều bộ nhớ hơn.

### NullPointerException

- **Nguyên nhân:** biến tham chiếu đang mang giá trị `null`, tức không trỏ tới object nào, nhưng vẫn được dùng để gọi method hoặc truy cập field.
- **Ghi chú:** từ Java 14, thông báo lỗi chỉ rõ biến nào là `null`, giúp tìm lỗi nhanh hơn.
- **Cách phòng tránh:** khởi tạo biến đầy đủ, kiểm tra `null` ở biên dữ liệu, dùng `Optional` cho giá trị có thể vắng mặt.

---

## 4.9 Câu hỏi ôn tập

1. Một stack frame gồm những thành phần nào?
2. Field kiểu `int` của một object nằm trên Stack hay Heap?
3. Vì sao biến cục bộ an toàn khi dùng đa luồng?
4. Trong ví dụ ở mục 4.4, khi `greet` kết thúc, object nào trở thành rác?
5. Vì sao `"Java" == "Java"` cho kết quả true nhưng so với `new String` lại false?
6. Java truyền tham trị hay tham chiếu? Chứng minh bằng ví dụ.
7. Phân biệt `StackOverflowError` và `OutOfMemoryError`.
8. Các tham số `-Xss`, `-Xms`, `-Xmx` dùng để làm gì?
