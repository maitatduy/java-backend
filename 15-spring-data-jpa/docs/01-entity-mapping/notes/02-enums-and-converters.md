# 2. Enum và converter

## Mục lục

1. [Hai cách lưu enum](#21-hai-cách-lưu-enum)
2. [Thêm một giá trị vào giữa enum](#22-thêm-một-giá-trị-vào-giữa-enum)
3. [Đổi tên giá trị với STRING](#23-đổi-tên-giá-trị-với-string)
4. [AttributeConverter](#24-attributeconverter)
5. [Converter cho mã nghiệp vụ](#25-converter-cho-mã-nghiệp-vụ)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Hai cách lưu enum

```java
public enum Priority { LOW, HIGH }

Priority priorityOrdinal;                                   // không annotation
@Enumerated(EnumType.STRING) @Column(length = 20)
Priority priorityString;
```

Lưu một ticket với `Priority.HIGH`, đọc thẳng bằng `JdbcClient`. Kết quả thật:

```text
{PRIORITY_ORDINAL=1, PRIORITY_STRING=HIGH, ...}
```

| | `ORDINAL`, mặc định | `STRING` |
|---|---|---|
| Lưu | Vị trí trong enum: `0`, `1` | Tên: `LOW`, `HIGH` |
| Đọc bằng mắt trong CSDL | Không biết `1` là gì | Rõ ràng |
| Dung lượng | Nhỏ | Lớn hơn một chút |
| Thêm giá trị vào giữa | **Dữ liệu cũ đổi nghĩa** | Không sao |
| Đổi tên giá trị | Không sao | Dữ liệu cũ không đọc được |

---

## 2.2 Thêm một giá trị vào giữa enum

Sau một thời gian, nghiệp vụ cần thêm mức `MEDIUM`. Lập trình viên viết theo thứ tự tự nhiên:

```java
public enum PriorityV2 { LOW, MEDIUM, HIGH }
```

Thí nghiệm: một entity `TicketV2` ánh xạ cùng bảng nhưng dùng `PriorityV2`, đọc lại ticket đã lưu với `HIGH`. Kết quả thật:

```text
TicketV2[Sửa lỗi đăng nhập, ordinal=MEDIUM, string=HIGH]
```

Cột `ORDINAL` vẫn là `1`, nhưng vị trí `1` giờ là `MEDIUM`. Mọi ticket ưu tiên cao **âm thầm** thành ưu tiên trung bình. Không có lỗi, không có cảnh báo. Cột `STRING` vẫn đúng là `HIGH`.

Đây là lý do gần như mọi hướng dẫn khuyên **luôn** dùng `@Enumerated(EnumType.STRING)`.

Ghi chú về DDL: Hibernate tự sinh ràng buộc `check (priority_ordinal between 0 and 1)` theo số giá trị enum lúc tạo bảng. Trên CSDL thật với migration, ràng buộc này phải được sửa tay khi thêm giá trị.

---

## 2.3 Đổi tên giá trị với STRING

`STRING` có điểm yếu ngược lại: đổi `HIGH` thành `URGENT` thì dữ liệu cũ chứa chữ `HIGH` không ánh xạ được nữa. Theo tài liệu Hibernate, đọc sẽ lỗi vì không có hằng số tương ứng.

Đổi tên cần một migration cập nhật dữ liệu: `update tickets set priority = 'URGENT' where priority = 'HIGH'`. Ít nhất lỗi này lộ ra ngay, không âm thầm như `ORDINAL`.

---

## 2.4 AttributeConverter

Khi cách lưu mặc định không phù hợp, viết một converter:

```java
@Converter
public class YesNoConverter implements AttributeConverter<Boolean, String> {
    @Override
    public String convertToDatabaseColumn(Boolean b) {
        return b == null ? null : (b ? "Y" : "N");
    }
    @Override
    public Boolean convertToEntityAttribute(String s) {
        return s == null ? null : s.equals("Y");
    }
}

@Convert(converter = YesNoConverter.class)
Boolean urgent;
```

Kết quả thật: cột `urgent` lưu `Y`, DDL là `urgent varchar(255) check (urgent in ('N','Y'))`.

Hai chiều phải là nghịch đảo của nhau và phải xử lý `null`. `@Converter(autoApply = true)` áp dụng cho mọi trường có kiểu `Boolean` trong ứng dụng, theo tài liệu Jakarta Persistence. Dùng cẩn thận vì nó đổi cả những entity bạn không định đổi.

---

## 2.5 Converter cho mã nghiệp vụ

Cách thường gặp nhất: enum có mã riêng, ổn định, không phụ thuộc tên hay vị trí.

```java
public enum OrderStatus {
    NEW("N"), PAID("P"), SHIPPED("S"), CANCELLED("C");

    private final String code;
    OrderStatus(String code) { this.code = code; }
    public String code() { return code; }

    public static OrderStatus fromCode(String code) {
        for (OrderStatus s : values()) if (s.code.equals(code)) return s;
        throw new IllegalArgumentException("Mã trạng thái không hợp lệ: " + code);
    }
}

@Converter(autoApply = true)
public class OrderStatusConverter implements AttributeConverter<OrderStatus, String> {
    public String convertToDatabaseColumn(OrderStatus s) { return s == null ? null : s.code(); }
    public OrderStatus convertToEntityAttribute(String c) { return c == null ? null : OrderStatus.fromCode(c); }
}
```

Thêm, đổi tên, sắp xếp lại hằng số đều an toàn, miễn là mã không đổi. Mã lạ trong CSDL ném lỗi rõ ràng thay vì im lặng.

| Cách | Thêm vào giữa | Đổi tên | Đọc trong CSDL |
|---|---|---|---|
| `ORDINAL` | Sai âm thầm | An toàn | Khó |
| `STRING` | An toàn | Lỗi khi đọc | Rõ |
| Converter với mã | An toàn | An toàn | Cần bảng tra mã |

---

## 2.6 Câu hỏi ôn tập

1. Enum không có annotation được lưu thế nào?
2. Kể lại thí nghiệm thêm `MEDIUM` vào giữa enum. Vì sao nó nguy hiểm hơn một lỗi thông thường?
3. Điểm yếu của `STRING` là gì?
4. Viết một `AttributeConverter` lưu `Boolean` thành `Y` và `N`. Cần chú ý gì?
5. `autoApply = true` làm gì? Rủi ro của nó?
6. So sánh ba cách lưu enum.
