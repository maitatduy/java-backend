# 1. Cây DataAccessException

## Mục lục

1. [Từ SQLException tới DataAccessException](#11-từ-sqlexception-tới-dataaccessexception)
2. [Mỗi lỗi thành ngoại lệ nào](#12-mỗi-lỗi-thành-ngoại-lệ-nào)
3. [Cây lớp cha](#13-cây-lớp-cha)
4. [Transient và non-transient](#14-transient-và-non-transient)
5. [Spring dịch lỗi bằng cách nào](#15-spring-dịch-lỗi-bằng-cách-nào)
6. [Nên bắt ngoại lệ nào](#16-nên-bắt-ngoại-lệ-nào)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Từ SQLException tới DataAccessException

Với JDBC thuần, mọi lỗi đều là `SQLException`, một checked exception. Muốn biết lỗi gì phải đọc `getSQLState()` hoặc `getErrorCode()`, và mỗi CSDL có mã riêng.

Spring đổi mỗi `SQLException` thành một lớp con của `DataAccessException`:

- **Unchecked**: không phải khai báo `throws`, và tự gây rollback, phần 04 ghi chú 2.
- **Theo ý nghĩa**: `DuplicateKeyException` thay vì mã `23505`.
- **Không phụ thuộc CSDL**: code bắt `DuplicateKeyException` chạy đúng trên H2, PostgreSQL, MySQL.
- **Giữ nguyên nhân**: `getCause()` vẫn là `SQLException` gốc của driver.

---

## 1.2 Mỗi lỗi thành ngoại lệ nào

Kết quả thật trên H2:

| Lỗi gây ra | Ngoại lệ Spring | Gốc, SQLState |
|---|---|---|
| Thêm email đã tồn tại | `DuplicateKeyException` | `23505` |
| `full_name` là `null` với cột `NOT NULL` | `DataIntegrityViolationException` | `23502` |
| Giá âm, vi phạm `CHECK` | `DataIntegrityViolationException` | `23513` |
| Đơn hàng của khách không tồn tại | `DataIntegrityViolationException` | `23506` |
| Xóa khách đang có đơn hàng | `DataIntegrityViolationException` | `23503` |
| Email dài 300 ký tự | `DataIntegrityViolationException` | `22001`, `JdbcSQLDataException` |
| Truyền `"abc"` cho cột số | `DataIntegrityViolationException` | gốc là `NumberFormatException` |
| Tên cột sai | `BadSqlGrammarException` | `42S22` |
| `single()` hoặc `queryForObject` không có dòng | `EmptyResultDataAccessException` | Spring tự ném, không có `SQLException` |

Hai điểm đáng chú ý:

- Chỉ vi phạm khóa duy nhất có lớp riêng. Khóa ngoại, `NOT NULL`, `CHECK` đều chung `DataIntegrityViolationException`. Muốn phân biệt phải đọc SQLState hoặc tên ràng buộc trong thông báo.
- Dữ liệu sai kiểu hoặc quá dài cũng được xếp vào `DataIntegrityViolationException` trên H2. Kiểm tra đầu vào ở tầng trên vẫn tốt hơn là chờ CSDL báo.

---

## 1.3 Cây lớp cha

Kết quả thật khi in chuỗi lớp cha:

```text
DuplicateKeyException
 > DataIntegrityViolationException
 > NonTransientDataAccessException
 > DataAccessException
 > NestedRuntimeException
 > RuntimeException

BadSqlGrammarException
 > InvalidDataAccessResourceUsageException
 > NonTransientDataAccessException

EmptyResultDataAccessException
 > IncorrectResultSizeDataAccessException
 > DataRetrievalFailureException
 > NonTransientDataAccessException

OptimisticLockingFailureException
 > ConcurrencyFailureException
 > TransientDataAccessException

CannotAcquireLockException
 > PessimisticLockingFailureException
 > ConcurrencyFailureException
 > TransientDataAccessException
```

Hình dung gọn:

```text
DataAccessException
├── NonTransientDataAccessException        thử lại vẫn lỗi
│   ├── DataIntegrityViolationException
│   │   └── DuplicateKeyException
│   ├── InvalidDataAccessResourceUsageException
│   │   └── BadSqlGrammarException
│   └── DataRetrievalFailureException
│       └── IncorrectResultSizeDataAccessException
│           └── EmptyResultDataAccessException
└── TransientDataAccessException           thử lại có thể được
    └── ConcurrencyFailureException
        ├── OptimisticLockingFailureException
        └── PessimisticLockingFailureException
            └── CannotAcquireLockException
```

---

## 1.4 Transient và non-transient

| Nhánh | Ý nghĩa | Ví dụ | Nên làm |
|---|---|---|---|
| `NonTransientDataAccessException` | Lỗi do dữ liệu hoặc code, thử lại y hệt vẫn lỗi | Trùng khóa, SQL sai | Báo người dùng hoặc sửa code |
| `TransientDataAccessException` | Lỗi do thời điểm, thử lại có thể thành công | Xung đột phiên bản, deadlock, hết thời gian chờ khóa | Thử lại vài lần |
| `RecoverableDataAccessException` | Theo tài liệu Spring: thử lại sau khi khôi phục, ví dụ kết nối lại | Mất kết nối | Hiếm khi xử lý trực tiếp |

Sự phân nhánh này cho phép viết một cơ chế thử lại chung: chỉ thử lại khi ngoại lệ là `TransientDataAccessException`, ghi chú 3 mục 3.5.

---

## 1.5 Spring dịch lỗi bằng cách nào

`JdbcTemplate` bắt mọi `SQLException` và đưa cho một `SQLExceptionTranslator`. Theo tài liệu Spring 6:

1. `SQLErrorCodeSQLExceptionTranslator` dùng bảng mã lỗi riêng của từng CSDL trong file `sql-error-codes.xml` đi kèm Spring, khi file đó có mặt.
2. Nếu không khớp, `SQLExceptionSubclassTranslator` dựa vào lớp con chuẩn của JDBC 4, ví dụ `SQLIntegrityConstraintViolationException`.
3. Cuối cùng là `SQLStateSQLExceptionTranslator` dựa vào hai ký tự đầu của SQLState: `23` là vi phạm toàn vẹn, `42` là lỗi cú pháp, `40` là xung đột giao dịch.

`JdbcClient` và `NamedParameterJdbcTemplate` đi qua `JdbcTemplate` nên dùng chung cơ chế. Code tự gọi JDBC thuần thì không được dịch.

`@Repository` còn có một vai trò: theo tài liệu Spring, bean có annotation này được bọc bởi `PersistenceExceptionTranslationPostProcessor` để dịch ngoại lệ của JPA hoặc Hibernate. Với `JdbcTemplate`, lỗi đã được dịch sẵn, nên `@Repository` ở đây chủ yếu đánh dấu vai trò của lớp.

---

## 1.6 Nên bắt ngoại lệ nào

| Tình huống | Bắt |
|---|---|
| Email đã được dùng, báo người dùng | `DuplicateKeyException`, ngay quanh câu `INSERT` |
| Không tìm thấy | Dùng `optional()` thay vì bắt `EmptyResultDataAccessException` |
| Xung đột cập nhật đồng thời | `OptimisticLockingFailureException`, rồi thử lại hoặc báo `409` |
| Mọi lỗi CSDL khác | Đừng bắt trong repository hay service. Để tầng web trả `500` và ghi log |

Không bắt `DataAccessException` chung chung rồi trả về `null` hay `false`: lỗi thật bị che, giao dịch có thể commit dữ liệu dở dang.

---

## 1.7 Câu hỏi ôn tập

1. Bốn lợi ích khi Spring đổi `SQLException` thành `DataAccessException` là gì?
2. Vi phạm khóa ngoại, `NOT NULL`, `CHECK` thành ngoại lệ nào? Làm sao phân biệt chúng?
3. `EmptyResultDataAccessException` có `SQLException` gốc không? Vì sao?
4. Khác nhau giữa `TransientDataAccessException` và `NonTransientDataAccessException`? Cho ví dụ mỗi loại.
5. Ba bước dịch lỗi của `JdbcTemplate` là gì?
6. Vì sao không nên bắt `DataAccessException` rồi trả `null`?
