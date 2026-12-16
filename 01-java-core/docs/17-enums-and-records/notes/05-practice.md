# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với jshell](#54-thử-nhanh-với-jshell)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.javacore.enumsrecords`, chia thành hai package con:

```text
src/main/java/com/backend/javacore/
├── ...
├── wrappers/
└── enumsrecords/
    ├── theory/
    │   ├── EnumBasics.java
    │   ├── EnumAdvanced.java
    │   ├── EnumCollections.java
    │   ├── RecordBasics.java
    │   └── SealedResults.java
    └── exercises/
        ├── Ex01Weekdays.java
        ├── Ex02PaymentMethods.java
        ├── Ex03Calculator.java
        ├── Ex04OrderStateMachine.java
        ├── Ex05StatusReport.java
        ├── Ex06MoneyRecord.java
        ├── Ex07DefensiveRecord.java
        ├── Ex08CompositeKey.java
        ├── Ex09ShapeResults.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `EnumBasics.java` | Ghi chú 1 | `values`, `valueOf` thành công và thất bại, `ordinal`, so sánh `==`, `switch` biểu thức |
| `EnumAdvanced.java` | Ghi chú 2 | Enum có field và constructor, method riêng từng hằng, enum cài đặt interface, singleton enum |
| `EnumCollections.java` | Ghi chú 2 | `EnumMap` đếm theo trạng thái, các method tạo `EnumSet` |
| `RecordBasics.java` | Ghi chú 3 | Accessor, `equals`, `toString`, compact constructor kiểm tra và chuẩn hóa, bất biến nông và sao chép phòng thủ |
| `SealedResults.java` | Ghi chú 4 | Sealed interface với ba record, xử lý bằng pattern matching `instanceof` |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `No enum constant X.paid` | `valueOf` sai hoa thường hoặc sai tên | `toUpperCase()`, bắt `IllegalArgumentException` |
| `enum types may not be instantiated` | `new` một enum | Dùng hằng có sẵn |
| `modifier public not allowed here` | Constructor enum là `public` | Bỏ `public` |
| `';' expected` hoặc lỗi cú pháp | Thiếu dấu chấm phẩy sau danh sách hằng khi có field | Thêm `;` |
| `the switch expression does not cover all possible input values` | Thiếu `case` cho hằng mới | Thêm `case` |
| `an enum switch case label must be the unqualified name` | Viết `case OrderStatus.PAID` | Viết `case PAID` |
| `field declaration must be static` | Thêm field instance vào record | Đưa vào danh sách thành phần |
| `cannot assign a value to final variable` | Gán `this.x` trong compact constructor | Gán lại tham số |
| `cannot inherit from final` | `extends` record | Dùng interface |
| Dữ liệu cũ sai sau khi thêm hằng enum | Lưu bằng `ORDINAL` | `@Enumerated(EnumType.STRING)` |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> enum Status { PENDING, PAID, SHIPPED }
jshell> Status.values()
jshell> Status.PAID.ordinal()
jshell> Status.valueOf("PAID") == Status.PAID
jshell> Status.valueOf("paid")
jshell> new java.util.EnumMap<Status, Integer>(Status.class)
jshell> java.util.EnumSet.range(Status.PENDING, Status.PAID)
jshell> record Point(int x, int y) { Point { if (x < 0) throw new IllegalArgumentException("x âm"); } }
jshell> var p = new Point(3, 4)
jshell> p.x()
jshell> p.equals(new Point(3, 4))
jshell> new Point(-1, 0)
jshell> record Team(String name, java.util.List<String> members) { }
jshell> var list = new java.util.ArrayList<>(java.util.List.of("An"))
jshell> var t = new Team("A", list)
jshell> list.add("Bình")
jshell> t
```

---

## 5.5 Bài tập

1. **Ngày trong tuần**: enum `Day` có method `isWeekend()`, `next()` trả về ngày kế tiếp, vòng từ Chủ nhật về thứ Hai.

2. **Phương thức thanh toán**: enum `PaymentMethod` có tên hiển thị và phí phần trăm. Method `static` tìm theo mã không phân biệt hoa thường, trả `Optional`.

3. **Máy tính bằng enum**: enum `Operation` với bốn phép tính, mỗi hằng có thân riêng. Đọc chuỗi `"3 * 4"` và tính bằng cách tìm hằng theo ký hiệu.

4. **Máy trạng thái đơn hàng**: enum `OrderStatus` với `canMoveTo`. Class `Order` có method `moveTo` ném exception nếu chuyển không hợp lệ. Viết các trường hợp thử.

5. **Báo cáo theo trạng thái**: cho danh sách 20 đơn hàng ngẫu nhiên, dùng `EnumMap` đếm và tính tổng tiền theo từng trạng thái, in theo thứ tự khai báo.

6. **Money**: record `Money` với kiểm tra không âm, `plus`, `minus`, `times`. Viết test so sánh hai `Money` bằng `equals`.

7. **Record phòng thủ**: record `Classroom(String name, List<String> students)` không thể bị sửa từ bên ngoài. Chứng minh bằng code.

8. **Khóa ghép**: dùng record `SeatKey(String room, int row, int col)` làm khóa `Map` để quản lý ghế đã đặt trong rạp chiếu phim.

9. **Kết quả hình học**: sealed interface `Shape` với record `Circle`, `Rectangle`, `Triangle`. Method tính diện tích bằng pattern matching `instanceof`.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
public enum Role {
    ADMIN("Quản trị"), USER("Người dùng")
    private String label;
    public Role(String label) { this.label = label; }
}

public record Account(String username, Role role) {
    private int loginCount;
    public Account {
        this.username = username.toLowerCase();
    }
}

Role r = Role.valueOf("admin");
if (r.equals(Role.ADMIN)) { }
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Vì sao enum tốt hơn hằng số `int`.
- `values`, `valueOf`, `name`, `ordinal`, so sánh bằng `==`, enum trong `switch`.
- Enum có field, constructor, method, method riêng từng hằng, cài đặt interface.
- `EnumMap`, `EnumSet`, singleton enum, lưu enum vào database.
- Record tự sinh những gì, accessor, compact constructor.
- Giới hạn của record, bất biến nông và sao chép phòng thủ.
- Dùng record cho DTO, value object, khóa ghép.
- Sealed interface với record, máy trạng thái bằng enum.
