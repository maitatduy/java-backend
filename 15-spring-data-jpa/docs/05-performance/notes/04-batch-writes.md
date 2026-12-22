# 4. Ghi theo lô

## Mục lục

1. [JDBC batch](#41-jdbc-batch)
2. [SEQUENCE gom được lô](#42-sequence-gom-được-lô)
3. [IDENTITY không gom được](#43-identity-không-gom-được)
4. [flush và clear theo lô](#44-flush-và-clear-theo-lô)
5. [Khi nào bỏ qua entity](#45-khi-nào-bỏ-qua-entity)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 JDBC batch

Module 07 JDBC giới thiệu `addBatch` và `executeBatch`: gửi nhiều câu `insert` trong một lượt đi về. Hibernate làm được việc đó nếu được bật:

```properties
spring.jpa.properties.hibernate.jdbc.batch_size=20
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true
```

Mặc định không bật. `order_inserts` và `order_updates`, theo tài liệu Hibernate, sắp các câu cùng bảng đứng cạnh nhau để gom được lô dài hơn.

---

## 4.2 SEQUENCE gom được lô

Lưu 100 thẻ `Tag`, khóa sinh bằng `SEQUENCE` với `allocationSize = 50`, kích thước lô 20. Kết quả thật, thống kê Hibernate:

```text
preparing 4 JDBC statements;
executing 3 JDBC statements;
executing 5 JDBC batches;
câu phân biệt: select next value for tag_seq ; insert into tags (name,id) values (?,?)
```

Ba câu `select next value` lấy khóa, mỗi câu cho 50 giá trị. Một câu `insert` được chuẩn bị một lần, thực thi trong 5 lô, mỗi lô 20 dòng. Hibernate biết khóa **trước** khi `insert`, nên giữ được các câu lại để gửi cùng lúc.

---

## 4.3 IDENTITY không gom được

Lưu 100 `Review`, khóa `IDENTITY`, cùng cấu hình. Kết quả thật:

```text
preparing 100 JDBC statements;
executing 100 JDBC statements;
executing 0 JDBC batches;
```

Với `IDENTITY`, khóa chỉ có **sau** khi `insert` chạy. Hibernate cần khóa ngay khi `persist` để đặt đối tượng vào persistence context, nên phải chạy từng câu một. Theo tài liệu Hibernate, batch insert bị tắt im lặng với `IDENTITY`.

| Chiến lược | Batch insert |
|---|---|
| `SEQUENCE` | Được |
| `IDENTITY` | Không |

PostgreSQL, Oracle, SQL Server, H2 đều có sequence. MySQL không có, nên với MySQL và ghi số lượng lớn, thường dùng `JdbcClient` hoặc `JdbcTemplate.batchUpdate` thay cho JPA.

---

## 4.4 flush và clear theo lô

Lưu 100 000 dòng trong một giao dịch, persistence context giữ 100 000 entity, phần 04 ghi chú 2. Theo tài liệu Hibernate, mẫu chuẩn:

```java
@Transactional
public void importAll(List<TagRow> rows) {
    for (int i = 0; i < rows.size(); i++) {
        entityManager.persist(new Tag(rows.get(i).name()));
        if (i % 20 == 19) {
            entityManager.flush();
            entityManager.clear();
        }
    }
}
```

Kích thước chu kỳ `flush` bằng `jdbc.batch_size`. Sau `clear`, mọi entity trước đó thành tách rời, không dùng tiếp chúng.

`saveAll` của Spring Data gọi `save` cho từng phần tử, không tự `flush` và `clear`.

---

## 4.5 Khi nào bỏ qua entity

| Việc | Công cụ hợp hơn |
|---|---|
| Sửa nhiều dòng theo một điều kiện | `@Modifying @Query("update ...")`, phần 02 ghi chú 4 |
| Nhập hàng trăm nghìn dòng | `JdbcTemplate.batchUpdate`, `JdbcClient`, module 14 |
| Báo cáo tổng hợp | Projection hoặc SQL thuần |
| Chỉ đọc để hiển thị | Projection, `@Transactional(readOnly = true)` |

JPA tối ưu cho việc nạp vài entity, sửa, và để dirty checking ghi xuống. Với thao tác hàng loạt, dùng đúng công cụ thay vì ép JPA.

---

## 4.6 Câu hỏi ôn tập

1. Cần cấu hình gì để Hibernate gửi `insert` theo lô?
2. Kể lại thí nghiệm 100 dòng với `SEQUENCE`. Có bao nhiêu lô?
3. Vì sao `IDENTITY` không gom lô được?
4. Viết vòng lặp nhập dữ liệu với `flush` và `clear` theo chu kỳ.
5. Kể các thao tác nên làm bằng SQL thay vì entity.
