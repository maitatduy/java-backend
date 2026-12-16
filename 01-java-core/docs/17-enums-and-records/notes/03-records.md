# 3. Record

## Mục lục

1. [Vì sao cần record](#31-vì-sao-cần-record)
2. [Khai báo record](#32-khai-báo-record)
3. [Thành phần tự sinh](#33-thành-phần-tự-sinh)
4. [Compact constructor](#34-compact-constructor)
5. [Thêm constructor và method](#35-thêm-constructor-và-method)
6. [Giới hạn của record](#36-giới-hạn-của-record)
7. [Bất biến nông](#37-bất-biến-nông)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Vì sao cần record

Một class bất biến chỉ để chứa dữ liệu, viết đúng cách, rất dài:

```java
public final class Point {
    private final int x;
    private final int y;

    public Point(int x, int y) { this.x = x; this.y = y; }

    public int getX() { return x; }
    public int getY() { return y; }

    @Override public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Point)) return false;
        Point p = (Point) o;
        return x == p.x && y == p.y;
    }
    @Override public int hashCode() { return Objects.hash(x, y); }
    @Override public String toString() { return "Point[x=" + x + ", y=" + y + "]"; }
}
```

Từ Java 16, **record** viết lại toàn bộ đoạn trên bằng **một dòng**:

```java
public record Point(int x, int y) { }
```

Record là class dành cho **dữ liệu bất biến**, còn gọi là data carrier.

---

## 3.2 Khai báo record

```java
public record User(long id, String name, String email) { }

User u = new User(1, "An", "an@mail.com");
u.name();                   // "An", không có tiền tố get
u.email();
System.out.println(u);      // User[id=1, name=An, email=an@mail.com]
```

Phần trong ngoặc sau tên gọi là **danh sách thành phần**, component list.

---

## 3.3 Thành phần tự sinh

Với `record Point(int x, int y)`, trình biên dịch tự sinh:

| Thành phần | Chi tiết |
|---|---|
| Field `private final` | `x`, `y` |
| Constructor chuẩn | `Point(int x, int y)`, gán mọi field |
| Accessor | `x()`, `y()`, **không** có `getX()` |
| `equals` | Bằng nhau khi mọi thành phần bằng nhau |
| `hashCode` | Tính từ mọi thành phần |
| `toString` | `Point[x=3, y=4]` |

```java
new Point(3, 4).equals(new Point(3, 4))     // true
Set<Point> set = new HashSet<>();
set.add(new Point(1, 2));
set.contains(new Point(1, 2))               // true
```

Record ngầm là `final` và ngầm `extends java.lang.Record`.

---

## 3.4 Compact constructor

**Compact constructor** dùng để kiểm tra hoặc chuẩn hóa dữ liệu, **không** ghi lại danh sách tham số:

```java
public record Email(String value) {
    public Email {                                  // không có ngoặc tham số
        Objects.requireNonNull(value, "email null");
        value = value.strip().toLowerCase();        // chuẩn hóa: gán lại THAM SỐ
        if (!value.contains("@")) {
            throw new IllegalArgumentException("Email sai: " + value);
        }
        // trình biên dịch tự gán this.value = value ở cuối
    }
}

new Email("  An@Mail.COM ").value();    // "an@mail.com"
new Email("abc");                       // IllegalArgumentException
```

Quy tắc:

- Không ghi `this.value = ...` trong compact constructor, trình biên dịch tự làm ở cuối.
- Gán lại **tham số** để chuẩn hóa.

Ví dụ khoảng giá trị:

```java
public record Range(int min, int max) {
    public Range {
        if (min > max) throw new IllegalArgumentException(min + " > " + max);
    }
}
```

---

## 3.5 Thêm constructor và method

Record có thể có:

```java
public record Point(int x, int y) {

    public static final Point ORIGIN = new Point(0, 0);    // field static: được

    public Point(int v) {                                  // constructor phụ
        this(v, v);                                        // phải gọi constructor chuẩn
    }

    public double distanceTo(Point other) {                // method instance
        int dx = x - other.x, dy = y - other.y;
        return Math.sqrt(dx * dx + dy * dy);
    }

    public Point withX(int newX) {                         // "wither": trả object mới
        return new Point(newX, y);
    }

    public static Point of(int x, int y) {                 // static factory
        return new Point(x, y);
    }

    @Override public String toString() {                   // ghi đè được
        return "(" + x + ", " + y + ")";
    }
}
```

Có thể ghi đè accessor, nhưng phải giữ đúng ý nghĩa: `x()` vẫn phải trả về giá trị của `x`.

Record cài đặt được interface:

```java
public record Money(BigDecimal amount, String currency) implements Comparable<Money> {
    @Override public int compareTo(Money o) { return amount.compareTo(o.amount); }
}
```

---

## 3.6 Giới hạn của record

| Không được | Lý do |
|---|---|
| `extends` class khác | Đã ngầm `extends Record` |
| Bị class khác kế thừa | Ngầm `final` |
| Khai báo field instance thêm | Trạng thái chỉ nằm trong danh sách thành phần |
| Gán lại field | Field là `final` |
| Constructor phụ không gọi `this(...)` | Mọi đường tạo object phải qua constructor chuẩn |

```java
public record User(String name) {
    private int loginCount;     // lỗi: field declaration must be static
}
```

Record **có thể**: cài đặt interface, có field `static`, method `static`, class lồng, dùng generics `record Pair<A, B>(A first, B second)`.

---

## 3.7 Bất biến nông

Record chỉ bất biến **nông**: field `final` không gán lại được, nhưng object mà field trỏ tới vẫn có thể bị sửa:

```java
public record Team(String name, List<String> members) { }

List<String> list = new ArrayList<>(List.of("An"));
Team t = new Team("A", list);
list.add("Bình");               // sửa list bên ngoài
System.out.println(t);          // Team[name=A, members=[An, Bình]]: record bị đổi!
t.members().add("Chi");         // cũng sửa được qua accessor
```

Sửa bằng **sao chép phòng thủ** trong compact constructor:

```java
public record Team(String name, List<String> members) {
    public Team {
        members = List.copyOf(members);     // bản bất biến, tách khỏi list gốc
    }
}
```

Tương tự cho `Date` cũ, mảng, `Map`. Đây là nguyên tắc đã học ở phần 10 về class bất biến.

---

## 3.8 Câu hỏi ôn tập

1. Record giải quyết vấn đề gì?
2. Với `record Point(int x, int y)`, trình biên dịch tự sinh những gì?
3. Accessor của record khác getter thông thường thế nào?
4. Compact constructor là gì? Chuẩn hóa dữ liệu trong đó thế nào?
5. Constructor phụ của record có ràng buộc gì?
6. Record có `extends` được không? Có thêm field instance được không?
7. Bất biến nông là gì? Sửa vấn đề `List` trong record thế nào?
