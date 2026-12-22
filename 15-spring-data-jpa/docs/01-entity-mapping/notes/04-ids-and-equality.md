# 4. Khóa và so sánh entity

## Mục lục

1. [SEQUENCE và allocationSize](#41-sequence-và-allocationsize)
2. [IDENTITY và ghi theo lô](#42-identity-và-ghi-theo-lô)
3. [Khóa tự nhiên và khóa đại diện](#43-khóa-tự-nhiên-và-khóa-đại-diện)
4. [equals và hashCode dựa trên id](#44-equals-và-hashcode-dựa-trên-id)
5. [Cách viết an toàn](#45-cách-viết-an-toàn)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 SEQUENCE và allocationSize

```java
@Id
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "tag_seq")
@SequenceGenerator(name = "tag_seq", sequenceName = "tag_seq", allocationSize = 50)
Long id;
```

Kết quả thật, DDL:

```sql
create sequence tag_seq start with 1 increment by 50
create table tags (id bigint not null, name varchar(255), primary key (id))
```

Lưu 3 tag liên tiếp, kết quả thật:

```text
select next value for tag_seq
insert into tags (name,id) values (?,?)
select next value for tag_seq
insert into tags (name,id) values (?,?)
insert into tags (name,id) values (?,?)
id: [1, 2, 3]
```

Hai lần hỏi sequence cho 3 dòng. Mỗi lần hỏi, Hibernate được cấp một khoảng 50 số và tự phát từng số trong khoảng đó mà không hỏi lại CSDL. Theo tài liệu Hibernate, lần hỏi thêm lúc đầu là để xác định giới hạn của khoảng. Với 1 000 dòng, số lần hỏi chỉ khoảng 20.

`allocationSize` trong entity phải bằng `increment by` của sequence trong CSDL. Lệch nhau, theo tài liệu Hibernate, có thể sinh khóa trùng hoặc báo lỗi lúc khởi động.

---

## 4.2 IDENTITY và ghi theo lô

Với `IDENTITY`, khóa chỉ có **sau** khi câu `insert` chạy. Hibernate phải chạy `insert` ngay khi `persist`, không thể gom nhiều câu thành một lô. Theo tài liệu Hibernate, ghi theo lô bị tắt với `IDENTITY`.

| | `IDENTITY` | `SEQUENCE` |
|---|---|---|
| Có khóa khi nào | Sau `insert` | Trước `insert` |
| Ghi theo lô | Không | Có, phần 05 |
| CSDL hỗ trợ | MySQL, PostgreSQL, H2 | PostgreSQL, Oracle, H2. MySQL không có sequence |

Với PostgreSQL và nhu cầu ghi nhiều, `SEQUENCE` là lựa chọn tốt hơn. Với MySQL, chỉ có `IDENTITY` hoặc tự sinh khóa như `UUID`.

---

## 4.3 Khóa tự nhiên và khóa đại diện

| | Khóa tự nhiên | Khóa đại diện |
|---|---|---|
| Ví dụ | Email, mã số thuế | `id` tự tăng, `UUID` |
| Có nghĩa nghiệp vụ | Có | Không |
| Có thể đổi | Có, email đổi được | Không bao giờ |
| Kích thước | Thường lớn | Nhỏ |

Dùng khóa đại diện làm khóa chính, và đặt ràng buộc `unique` cho khóa tự nhiên. Đổi email khi email là khóa chính nghĩa là sửa mọi khóa ngoại trỏ tới nó.

Hibernate có `@NaturalId` để đánh dấu khóa tự nhiên và tìm theo nó có bộ đệm, theo tài liệu Hibernate.

---

## 4.4 equals và hashCode dựa trên id

Cách viết hay gặp:

```java
@Override public boolean equals(Object o) { return o instanceof Tag t && Objects.equals(id, t.id); }
@Override public int hashCode() { return Objects.hash(id); }
```

Thí nghiệm: tạo tag mới, cho vào `HashSet`, lưu, rồi tìm lại trong set. Kết quả thật:

```text
trước khi lưu, contains : true
sau khi lưu, id         : 4
sau khi lưu, contains   : false
```

Trước khi lưu, `id` là `null` và `hashCode` tính từ `null`. Sau khi lưu, `id` là `4` và `hashCode` đổi. `HashSet` tìm ở ngăn của mã băm mới, không thấy đối tượng vẫn đang nằm ở ngăn cũ. Đối tượng **lạc** trong chính set chứa nó.

Chuyện này xảy ra thật khi thêm một `OrderItem` mới vào một `Set<OrderItem>` rồi lưu đơn hàng, phần 03.

Hai cách viết sai khác:

- Không ghi đè `equals` và `hashCode`: hai lần đọc cùng một dòng trong hai giao dịch cho hai đối tượng **không bằng nhau**.
- Dùng mọi trường: sửa một trường là `hashCode` đổi, cùng vấn đề.

---

## 4.5 Cách viết an toàn

Cách được nhiều tài liệu Hibernate khuyên khi khóa do CSDL sinh:

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    return o instanceof Label l && id != null && id.equals(l.id);
}

@Override
public int hashCode() {
    return getClass().hashCode();
}
```

Kết quả thật với entity `Label` viết như trên:

```text
sau khi lưu, contains     : true
hai Label mới cùng tên bằng nhau : false
```

- `hashCode` không đổi suốt đời đối tượng, nên không bao giờ lạc trong set.
- Hai entity chưa lưu chỉ bằng nhau khi là cùng một đối tượng.
- Hai entity đã lưu bằng nhau khi cùng `id`.
- Đổi lại, mọi `Label` cùng một ngăn băm. Set có hàng chục nghìn entity sẽ chậm. Thực tế collection trong entity hiếm khi lớn tới vậy.

Nếu có khóa tự nhiên không đổi như mã sản phẩm, dùng nó cho `equals` và `hashCode` là đơn giản nhất.

Không dùng `@Data` của Lombok cho entity: nó sinh `equals` và `hashCode` từ mọi trường, và `toString` có thể đi theo quan hệ và gây nạp dữ liệu lười, phần 03.

---

## 4.6 Câu hỏi ôn tập

1. Với `allocationSize = 50`, lưu 3 dòng hỏi sequence mấy lần? Lưu 1 000 dòng thì khoảng bao nhiêu?
2. Vì sao `IDENTITY` không ghi theo lô được?
3. Vì sao không dùng email làm khóa chính?
4. Kể lại thí nghiệm `HashSet` với `hashCode` dựa trên `id`. Vì sao đối tượng bị lạc?
5. Viết `equals` và `hashCode` an toàn. Đánh đổi của nó là gì?
6. Vì sao không dùng `@Data` của Lombok cho entity?
