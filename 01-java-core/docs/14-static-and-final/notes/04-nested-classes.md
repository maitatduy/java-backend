# 4. Class lồng nhau

## Mục lục

1. [Bốn loại class lồng](#41-bốn-loại-class-lồng)
2. [Static nested class](#42-static-nested-class)
3. [Inner class](#43-inner-class)
4. [Local class](#44-local-class)
5. [Anonymous class](#45-anonymous-class)
6. [Chọn loại nào](#46-chọn-loại-nào)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Bốn loại class lồng

Class khai báo **bên trong** class khác gọi là **class lồng**, nested class:

| Loại | Khai báo ở | Có `static` | Gắn với object bên ngoài |
|---|---|---|---|
| Static nested class | Thân class | Có | Không |
| Inner class | Thân class | Không | **Có** |
| Local class | Trong method | Không | Có, nếu method là instance |
| Anonymous class | Trong biểu thức `new` | Không | Có, nếu ở ngữ cảnh instance |

Lý do dùng class lồng:

- Gom các class chỉ phục vụ một class bên ngoài vào cùng chỗ.
- Tăng đóng gói: class lồng `private` không lộ ra ngoài.
- Class lồng truy cập được cả thành viên `private` của class bên ngoài.

---

## 4.2 Static nested class

Giống class bình thường, chỉ là **đặt bên trong** class khác để gom nhóm. Không gắn với object nào của class bên ngoài.

```java
public class Order {
    private final List<Line> lines = new ArrayList<>();

    public static class Line {                  // static nested class
        private final String product;
        private final int quantity;
        public Line(String product, int quantity) { ... }
    }

    public void add(Line line) { lines.add(line); }
}

Order.Line line = new Order.Line("Bút", 3);     // không cần object Order
```

Ứng dụng phổ biến nhất là **Builder**:

```java
public class User {
    private final String name;
    private final String email;
    private final int age;

    private User(Builder b) {
        this.name = b.name;
        this.email = b.email;
        this.age = b.age;
    }

    public static Builder builder() { return new Builder(); }

    public static class Builder {
        private String name;
        private String email;
        private int age;

        public Builder name(String name) { this.name = name; return this; }
        public Builder email(String email) { this.email = email; return this; }
        public Builder age(int age) { this.age = age; return this; }
        public User build() { return new User(this); }
    }
}

User u = User.builder().name("An").email("an@mail.com").age(20).build();
```

Builder giúp tạo object có nhiều field mà không cần constructor dài nhiều tham số. Lombok `@Builder` sinh đúng đoạn code này.

Ví dụ trong JDK: `Map.Entry`, `AbstractMap.SimpleEntry`.

---

## 4.3 Inner class

Inner class **không có `static`**, mỗi object inner **gắn với một object** của class bên ngoài và truy cập được field instance của nó:

```java
public class Playlist {
    private final List<String> songs = new ArrayList<>();

    public class Cursor {                       // inner class
        private int index = 0;
        public boolean hasNext() { return index < songs.size(); }    // dùng songs của Playlist
        public String next() { return songs.get(index++); }
    }

    public Cursor cursor() { return new Cursor(); }
}

Playlist p = new Playlist();
Playlist.Cursor c = p.cursor();
Playlist.Cursor c2 = p.new Cursor();            // cú pháp hiếm gặp
```

Truy cập object bên ngoài khi trùng tên: `Playlist.this.songs`.

**Bẫy rò rỉ bộ nhớ**: object inner giữ một tham chiếu ngầm tới object bên ngoài. Nếu object inner sống lâu, như được lưu vào cache, object bên ngoài cũng không được thu gom.

Quy tắc Effective Java: **nếu class lồng không cần truy cập object bên ngoài, hãy luôn để `static`**.

---

## 4.4 Local class

Class khai báo **bên trong method**, chỉ dùng trong method đó:

```java
public List<String> validate(User user) {
    class Rule {
        final String message;
        final boolean ok;
        Rule(String message, boolean ok) { this.message = message; this.ok = ok; }
    }

    List<Rule> rules = List.of(
        new Rule("Thiếu tên", user.getName() != null),
        new Rule("Email sai", user.getEmail().contains("@"))
    );
    ...
}
```

Local class dùng được biến local của method nếu biến đó effectively final. Ít gặp trong thực tế. Từ Java 16 có thể khai báo **local record** gọn hơn.

---

## 4.5 Anonymous class

**Anonymous class** là class **không tên**, khai báo và tạo object **cùng lúc**, thường để cài đặt nhanh một interface hoặc ghi đè method của class:

```java
Comparator<String> byLength = new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return Integer.compare(a.length(), b.length());
    }
};

names.sort(byLength);
```

Trước Java 8 đây là cách duy nhất để truyền "một đoạn hành vi". Từ Java 8, với **functional interface** thì dùng **lambda** ngắn hơn nhiều:

```java
names.sort((a, b) -> Integer.compare(a.length(), b.length()));
names.sort(Comparator.comparingInt(String::length));
```

Anonymous class vẫn cần khi:

- Interface có nhiều hơn một abstract method.
- Cần ghi đè method của một abstract class.
- Cần field riêng bên trong.

Khác biệt quan trọng: trong anonymous class, `this` trỏ tới **chính object anonymous**. Trong lambda, `this` trỏ tới **object bên ngoài**.

---

## 4.6 Chọn loại nào

```text
Class lồng có cần truy cập object bên ngoài không?
  ├── Không  ->  static nested class
  └── Có
        ├── Dùng ở nhiều method       ->  inner class
        ├── Chỉ trong một method, cần tên  ->  local class hoặc local record
        └── Dùng một lần, cài đặt nhanh
              ├── Functional interface  ->  lambda
              └── Còn lại               ->  anonymous class
```

Trong code backend hiện đại, gặp nhiều nhất là static nested class cho Builder và DTO lồng, cùng lambda. Inner class, local class và anonymous class ít gặp hơn.

---

## 4.7 Câu hỏi ôn tập

1. Kể tên bốn loại class lồng và khác nhau chính giữa chúng.
2. Tạo object static nested class `Order.Line` thế nào?
3. Inner class khác static nested class thế nào? Bẫy bộ nhớ là gì?
4. Vì sao Effective Java khuyên để class lồng là `static` khi có thể?
5. Viết một Builder đơn giản bằng static nested class.
6. Anonymous class dùng khi nào? Vì sao từ Java 8 ít dùng hơn?
7. `this` trong anonymous class và trong lambda khác nhau thế nào?
