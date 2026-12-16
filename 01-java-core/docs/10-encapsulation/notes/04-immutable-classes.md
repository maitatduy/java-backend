# 4. Class bất biến

## Mục lục

1. [Class bất biến là gì](#41-class-bất-biến-là-gì)
2. [Cách viết class bất biến](#42-cách-viết-class-bất-biến)
3. [Sao chép phòng vệ](#43-sao-chép-phòng-vệ)
4. [Thay đổi bằng cách tạo object mới](#44-thay-đổi-bằng-cách-tạo-object-mới)
5. [Lợi ích và chi phí](#45-lợi-ích-và-chi-phí)
6. [Record là class bất biến viết ngắn](#46-record-là-class-bất-biến-viết-ngắn)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Class bất biến là gì

**Class bất biến**, tiếng Anh là immutable class, là class mà object của nó **không thể thay đổi trạng thái** sau khi tạo.

Ví dụ trong JDK:

| Class | Bất biến |
|---|---|
| `String` | Có |
| `Integer`, `Long`, `Double` và các wrapper | Có |
| `LocalDate`, `LocalDateTime`, `Duration` | Có |
| `BigDecimal`, `BigInteger` | Có |
| `List.of(...)`, `Map.of(...)` | Có |
| `StringBuilder`, `ArrayList`, `Date` cũ | Không |

Đây là mức đóng gói **mạnh nhất**: không chỉ giấu dữ liệu mà còn không cho đổi dữ liệu.

---

## 4.2 Cách viết class bất biến

Năm quy tắc:

1. Mọi field là `private final`.
2. Không có setter hay method nào thay đổi field.
3. Class là `final` để không ai tạo class con làm thay đổi hành vi.
4. Gán mọi field trong constructor.
5. Với field là object thay đổi được như `List`, `Date`: **sao chép phòng vệ** khi nhận vào và khi trả ra.

```java
public final class Money {
    private final long amount;
    private final String currency;

    public Money(long amount, String currency) {
        if (amount < 0) throw new IllegalArgumentException("amount < 0");
        this.amount = amount;
        this.currency = Objects.requireNonNull(currency);
    }

    public long getAmount() { return amount; }
    public String getCurrency() { return currency; }
}
```

### Từ khóa final với field

- Field `final` phải được gán **đúng một lần**, tại khai báo hoặc trong constructor.
- Quên gán trong một constructor nào đó là lỗi biên dịch `variable might not have been initialized`.
- `final` chỉ ngăn **gán lại biến**, không ngăn sửa nội dung object mà biến trỏ tới:

```java
private final List<String> tags = new ArrayList<>();
tags = new ArrayList<>();       // lỗi
tags.add("x");                  // vẫn được: list bên trong vẫn thay đổi được
```

Vì vậy chỉ `final` thôi là **chưa đủ** để bất biến khi field là object thay đổi được.

---

## 4.3 Sao chép phòng vệ

**Sao chép phòng vệ**, tiếng Anh là defensive copy, là tạo bản sao khi nhận và khi trả dữ liệu thay đổi được, để bên ngoài không giữ được tham chiếu tới dữ liệu bên trong.

### Lỗ hổng khi không sao chép

```java
public final class Team {
    private final List<String> members;
    public Team(List<String> members) {
        this.members = members;             // giữ chung tham chiếu với bên ngoài
    }
    public List<String> getMembers() { return members; }
}

List<String> list = new ArrayList<>(List.of("An"));
Team team = new Team(list);
list.add("Kẻ lạ");                          // team bị đổi từ bên ngoài
team.getMembers().clear();                  // team bị xóa sạch
```

### Sửa bằng sao chép

```java
public Team(List<String> members) {
    this.members = List.copyOf(members);    // bản sao chỉ đọc, Java 10
}

public List<String> getMembers() {
    return members;                         // đã chỉ đọc nên trả thẳng được
}
```

`List.copyOf` vừa sao chép vừa trả về list không sửa được, và ném `NullPointerException` nếu có phần tử `null`.

Với mảng, luôn trả về bản sao:

```java
public int[] getScores() {
    return scores.clone();
}
```

---

## 4.4 Thay đổi bằng cách tạo object mới

Object bất biến không sửa được, nên method "thay đổi" **trả về object mới**, giống `String.toUpperCase`:

```java
public Money add(Money other) {
    if (!currency.equals(other.currency)) {
        throw new IllegalArgumentException("Khác loại tiền");
    }
    return new Money(amount + other.amount, currency);
}

Money a = new Money(100, "VND");
Money b = a.add(new Money(50, "VND"));      // a vẫn là 100, b là 150
```

Method kiểu này thường đặt tên `withX`, `plusX`, `add`: `LocalDate.plusDays(1)`, `date.withYear(2025)`.

Bẫy thường gặp: gọi mà quên gán lại.

```java
LocalDate d = LocalDate.of(2024, 1, 1);
d.plusDays(1);                  // kết quả bị bỏ đi
d = d.plusDays(1);              // đúng
```

---

## 4.5 Lợi ích và chi phí

| Lợi ích | Giải thích |
|---|---|
| An toàn đa luồng | Không ai sửa được nên nhiều thread đọc cùng lúc không cần khóa |
| Dễ hiểu | Object tạo ra thế nào thì giữ nguyên như vậy |
| Dùng làm khóa `HashMap` an toàn | `hashCode` không đổi sau khi đưa vào map |
| Chia sẻ thoải mái | Truyền đi đâu cũng không lo bị sửa, không cần sao chép |
| Cache được | Như `Integer.valueOf` cache số từ -128 tới 127 |

| Chi phí | Giải thích |
|---|---|
| Tạo nhiều object | Mỗi lần thay đổi là một object mới |
| Cần class đổi được đi kèm khi xây dựng dần | Như `String` có `StringBuilder` |

Lời khuyên của Joshua Bloch trong Effective Java: **class nên bất biến trừ khi có lý do tốt để thay đổi được**. Value object như tiền, tọa độ, khoảng thời gian, địa chỉ email rất phù hợp để bất biến.

---

## 4.6 Record là class bất biến viết ngắn

Từ Java 16, **record** tạo class bất biến chỉ bằng một dòng:

```java
public record Money(long amount, String currency) {
    public Money {                                  // compact constructor để kiểm tra
        if (amount < 0) throw new IllegalArgumentException("amount < 0");
        Objects.requireNonNull(currency);
    }

    public Money add(Money other) {
        return new Money(amount + other.amount, currency);
    }
}

Money m = new Money(100, "VND");
m.amount();             // getter tên là amount(), không phải getAmount()
```

Record tự có: field `private final`, constructor, getter, `equals`, `hashCode`, `toString`, và class là `final`.

Record vẫn cần sao chép phòng vệ với field kiểu `List`. Chi tiết ở phần 17-enums-and-records.

---

## 4.7 Câu hỏi ôn tập

1. Class bất biến là gì? Kể bốn class bất biến trong JDK.
2. Nêu năm quy tắc viết class bất biến.
3. Field `private final List<String> tags` có làm object bất biến không? Vì sao?
4. Sao chép phòng vệ là gì? Cần sao chép ở những chỗ nào?
5. Object bất biến "thay đổi" giá trị bằng cách nào?
6. `d.plusDays(1);` không gán lại thì `d` có đổi không?
7. Vì sao object bất biến an toàn đa luồng?
8. Record khác class thường ở những điểm nào?
