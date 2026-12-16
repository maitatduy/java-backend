# 4. final, sealed và thiết kế kế thừa

## Mục lục

1. [final với class và method](#41-final-với-class-và-method)
2. [Sealed class](#42-sealed-class)
3. [Vấn đề của kế thừa](#43-vấn-đề-của-kế-thừa)
4. [Ưu tiên composition](#44-ưu-tiên-composition)
5. [Nguyên tắc thay thế Liskov](#45-nguyên-tắc-thay-thế-liskov)
6. [Khi nào dùng kế thừa](#46-khi-nào-dùng-kế-thừa)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 final với class và method

| Áp dụng cho | Ý nghĩa |
|---|---|
| Biến | Không gán lại được |
| Method | **Không override được** |
| Class | **Không kế thừa được** |

```java
public final class String { ... }          // không ai extends String được

class Account {
    public final double getBalance() { ... }    // class con không ghi đè được
}

class MyString extends String { }          // lỗi: cannot inherit from final String
```

Khi nào dùng `final`:

- Class bất biến như `String`, `Integer`, `LocalDate`: nếu cho kế thừa, class con có thể thêm trạng thái thay đổi được.
- Class tiện ích chỉ có method `static` như `Math`.
- Method chứa logic quan trọng không muốn class con thay đổi, như kiểm tra bảo mật.
- Mọi class không được **thiết kế** để kế thừa.

Effective Java khuyên: **thiết kế và viết tài liệu cho việc kế thừa, nếu không thì cấm nó**.

---

## 4.2 Sealed class

Từ Java 17, **sealed class** cho phép class cha **chỉ định chính xác** những class con được phép:

```java
public sealed class Shape permits Circle, Rectangle, Triangle { }

public final class Circle extends Shape { }
public final class Rectangle extends Shape { }
public non-sealed class Triangle extends Shape { }   // mở cho kế thừa tiếp

public class Hexagon extends Shape { }   // lỗi: class is not allowed to extend sealed class
```

Mỗi class con của sealed class phải khai báo một trong ba:

| Modifier | Ý nghĩa |
|---|---|
| `final` | Dừng kế thừa tại đây |
| `sealed ... permits ...` | Tiếp tục giới hạn class con của nó |
| `non-sealed` | Mở lại, ai cũng kế thừa được |

Lợi ích: trình biên dịch biết **đủ mọi trường hợp**. Từ Java 21, `switch` với pattern matching kiểm tra được đã xử lý hết các class con mà không cần `default`. Sealed class rất hợp để mô hình hóa tập trạng thái cố định như kết quả thanh toán: thành công, thất bại, đang chờ.

---

## 4.3 Vấn đề của kế thừa

Kế thừa tạo **liên kết chặt** giữa class con và class cha:

| Vấn đề | Giải thích |
|---|---|
| Class cha dễ vỡ | Sửa class cha có thể làm hỏng class con mà không biết, gọi là fragile base class |
| Lộ chi tiết cài đặt | Class con phụ thuộc vào cách class cha làm việc bên trong |
| Cố định lúc biên dịch | Không đổi được class cha lúc chạy |
| Nhận cả thứ không cần | Class con mang theo mọi method public của cha |
| Cây sâu khó hiểu | Phải đọc năm tầng class để biết một method làm gì |

Ví dụ kinh điển trong Effective Java:

```java
class CountingSet<E> extends HashSet<E> {
    int addCount = 0;
    @Override public boolean add(E e) { addCount++; return super.add(e); }
    @Override public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return super.addAll(c);
    }
}

CountingSet<String> s = new CountingSet<>();
s.addAll(List.of("a", "b", "c"));
System.out.println(s.addCount);     // 6, không phải 3
```

Kết quả sai vì `HashSet.addAll` bên trong gọi `add` cho từng phần tử, và `add` đã bị ghi đè nên đếm thêm lần nữa. Class con phụ thuộc vào chi tiết bên trong của class cha mà không hề biết.

---

## 4.4 Ưu tiên composition

**Composition**: thay vì **là một** class khác, class **chứa** một object của class đó và chuyển tiếp lời gọi:

```java
class CountingSet<E> {
    private final Set<E> inner = new HashSet<>();
    private int addCount = 0;

    public boolean add(E e) { addCount++; return inner.add(e); }
    public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return inner.addAll(c);     // inner không gọi ngược lại add của ta
    }
    public int getAddCount() { return addCount; }
}
```

| | Kế thừa | Composition |
|---|---|---|
| Quan hệ | is-a | has-a |
| Liên kết | Chặt | Lỏng |
| Đổi lúc chạy | Không | Được, thay object bên trong |
| Lộ API | Mọi method của cha | Chỉ những gì tự khai báo |

Nguyên tắc nổi tiếng trong sách Design Patterns: **ưu tiên composition hơn kế thừa**.

Spring áp dụng tư tưởng này xuyên suốt: `OrderService` **chứa** `OrderRepository` và `PaymentClient` qua dependency injection, không `extends` chúng.

---

## 4.5 Nguyên tắc thay thế Liskov

**Liskov Substitution Principle**, chữ L trong SOLID: object của class con phải **thay thế được** object của class cha mà chương trình vẫn đúng.

Ví dụ vi phạm kinh điển:

```java
class Rectangle {
    protected int width, height;
    void setWidth(int w) { width = w; }
    void setHeight(int h) { height = h; }
    int area() { return width * height; }
}

class Square extends Rectangle {
    @Override void setWidth(int w) { width = w; height = w; }
    @Override void setHeight(int h) { width = h; height = h; }
}

static void resize(Rectangle r) {
    r.setWidth(5);
    r.setHeight(4);
    assert r.area() == 20;      // sai với Square: area là 16
}
```

Về toán học hình vuông là hình chữ nhật, nhưng về **hành vi** thì `Square` không thay thế được `Rectangle`. Đây là dấu hiệu không nên dùng kế thừa.

Dấu hiệu vi phạm Liskov:

- Class con ném `UnsupportedOperationException` cho method của cha.
- Class con ghi đè method thành rỗng.
- Code phải kiểm tra `if (x instanceof Square)` để xử lý riêng.

---

## 4.6 Khi nào dùng kế thừa

Dùng kế thừa khi **đủ** các điều kiện:

1. Quan hệ is-a đúng về cả ý nghĩa lẫn hành vi.
2. Class con thay thế được class cha ở mọi nơi.
3. Class cha được thiết kế để kế thừa, có tài liệu rõ method nào được ghi đè.
4. Cây kế thừa nông, thường không quá hai tới ba tầng.

Ngược lại, dùng composition hoặc interface.

Các trường hợp kế thừa phổ biến và hợp lý trong backend:

- Class cha trừu tượng chứa field chung như `BaseEntity`.
- Exception tự định nghĩa: `class OrderNotFoundException extends RuntimeException`.
- Mẫu template method: class cha định nghĩa các bước, class con điền chi tiết, học ở phần 13.

---

## 4.7 Câu hỏi ôn tập

1. `final` có ý nghĩa gì với biến, method và class?
2. Vì sao `String` là `final`?
3. Sealed class là gì? Class con của nó phải khai báo gì?
4. Fragile base class là gì? Giải thích ví dụ `CountingSet`.
5. Composition khác kế thừa thế nào? Vì sao nên ưu tiên composition?
6. Nguyên tắc Liskov là gì? Vì sao `Square extends Rectangle` vi phạm?
7. Nêu ba dấu hiệu vi phạm Liskov.
8. Khi nào nên dùng kế thừa?
