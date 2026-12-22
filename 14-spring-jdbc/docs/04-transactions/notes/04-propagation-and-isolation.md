# 4. Propagation, isolation và TransactionTemplate

## Mục lục

1. [Propagation là gì](#41-propagation-là-gì)
2. [REQUIRED](#42-required)
3. [REQUIRES_NEW](#43-requires_new)
4. [REQUIRES_NEW cần thêm một kết nối](#44-requires_new-cần-thêm-một-kết-nối)
5. [NESTED](#45-nested)
6. [MANDATORY và các giá trị khác](#46-mandatory-và-các-giá-trị-khác)
7. [Isolation](#47-isolation)
8. [TransactionTemplate](#48-transactiontemplate)
9. [Câu hỏi ôn tập](#49-câu-hỏi-ôn-tập)

---

## 4.1 Propagation là gì

Một method `@Transactional` gọi một method `@Transactional` khác. Method thứ hai dùng chung giao dịch, tạo giao dịch riêng, hay làm gì khác? `propagation` trả lời câu hỏi đó.

Các thí nghiệm dùng hai service: `Orders` gọi `Audit`, cả hai là bean riêng nên lời gọi đi qua proxy.

---

## 4.2 REQUIRED

Mặc định. Có giao dịch thì tham gia, chưa có thì tạo mới.

Log khi `Audit.required` được gọi từ trong giao dịch của `Orders`, kết quả thật:

```text
Participating in existing transaction
```

Hai method là một giao dịch. Một bên lỗi thì cả hai cùng rollback, kể cả khi bên ngoài bắt ngoại lệ, ghi chú 2 mục 2.5.

---

## 4.3 REQUIRES_NEW

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void log(String email) { ... insert bản ghi audit ... }

@Transactional
public void outerRequiresNewThenFail(String e) {
    add(e);
    audit.log("audit-" + e);
    throw new IllegalStateException("outer boom");
}
```

Kết quả thật:

```text
ngoại lệ      : IllegalStateException: outer boom
dòng còn lại  : [audit-j1@x.com]
log           : Suspending current transaction, creating new transaction with name [...Audit.log]
                Resuming suspended transaction after completion of inner transaction
```

Giao dịch ngoài bị **tạm dừng**, một giao dịch hoàn toàn mới được tạo cho `log`, commit độc lập, rồi giao dịch ngoài được tiếp tục. Giao dịch ngoài rollback không ảnh hưởng tới bản ghi audit đã commit.

Dùng cho: ghi nhật ký audit, ghi lại lần thử thất bại, cấp số thứ tự, những việc phải còn lại dù nghiệp vụ chính thất bại.

---

## 4.4 REQUIRES_NEW cần thêm một kết nối

Giao dịch mới cần **kết nối riêng**, trong khi giao dịch ngoài vẫn giữ kết nối của nó. Thí nghiệm: pool 1 kết nối, chờ tối đa 500 ms, gọi một method `REQUIRED` bên trong gọi `REQUIRES_NEW`. Kết quả thật:

```text
sau 573 ms:
CannotCreateTransactionException: Could not open JDBC Connection for transaction
   cause SQLTransientConnectionException: HikariPool-1 - Connection is not available,
         request timed out after 506ms (total=1, active=1, idle=0, waiting=0)
```

Giao dịch ngoài giữ kết nối duy nhất và chờ giao dịch trong. Giao dịch trong chờ kết nối từ pool. Không bên nào xong được.

Với pool 10 kết nối, chỉ cần 10 yêu cầu đồng thời cùng đi vào đoạn `REQUIRES_NEW` là gặp đúng tình huống này. Hệ thống treo dưới tải dù lúc thử một mình thì chạy tốt. Quy tắc: mỗi tầng `REQUIRES_NEW` lồng nhau cần thêm một kết nối cho mỗi yêu cầu, hãy tính vào kích thước pool, và đừng lồng nhiều tầng.

---

## 4.5 NESTED

```java
@Transactional(propagation = Propagation.NESTED)
public void nested(String email) {
    ... insert ...
    throw new IllegalStateException("nested boom");
}

@Transactional
public void outerCatchesNested(String e) {
    add(e);
    try {
        audit.nested("nested-" + e);
    } catch (IllegalStateException ex) { ... }
}
```

Kết quả thật:

```text
caught nested : nested boom
outer         : kết thúc bình thường, không có ngoại lệ
dòng còn lại  : [l1@x.com]
log           : Rolling back transaction to savepoint
```

`NESTED` tạo một **savepoint** trong cùng giao dịch, cùng kết nối. Phần bên trong lỗi thì chỉ rollback về savepoint, phần bên ngoài vẫn commit được. So với `REQUIRED` ở ghi chú 2 mục 2.5, cùng cách bắt ngoại lệ nhưng không còn `UnexpectedRollbackException`.

| | `REQUIRES_NEW` | `NESTED` |
|---|---|---|
| Kết nối | Thêm một kết nối | Cùng kết nối |
| Bên trong commit khi bên ngoài rollback | Còn | Mất, vì chung giao dịch |
| Bên trong rollback, bên ngoài vẫn commit | Được | Được |
| Hỗ trợ | Mọi transaction manager | `JdbcTransactionManager` có, theo tài liệu Spring thì `JpaTransactionManager` chỉ hỗ trợ khi dùng savepoint của JDBC |

Module JDBC phần 03 đã dùng savepoint bằng tay. `NESTED` là cách viết khai báo của cùng ý tưởng.

---

## 4.6 MANDATORY và các giá trị khác

```java
@Transactional(propagation = Propagation.MANDATORY)
public void mandatory() { }
```

Gọi khi không có giao dịch, kết quả thật:

```text
IllegalTransactionStateException: No existing transaction found for transaction marked with propagation 'mandatory'
```

`MANDATORY` dùng cho method chỉ có nghĩa khi là một phần của nghiệp vụ lớn hơn, ví dụ một repository ghi nhiều bảng. Nó biến quên giao dịch thành lỗi rõ ràng.

Các giá trị còn lại, theo tài liệu Spring:

| Giá trị | Có giao dịch | Không có giao dịch |
|---|---|---|
| `SUPPORTS` | Tham gia | Chạy không giao dịch |
| `NOT_SUPPORTED` | Tạm dừng, chạy không giao dịch | Chạy không giao dịch |
| `NEVER` | Ném lỗi | Chạy không giao dịch |

---

## 4.7 Isolation

```java
@Transactional
public String isolation() { ... }

@Transactional(isolation = Isolation.SERIALIZABLE)
public String isolationSerializable() { ... }
```

Đọc mức isolation của phiên hiện tại từ `information_schema.sessions` của H2. Kết quả thật:

```text
mặc định        : READ COMMITTED
SERIALIZABLE    : SERIALIZABLE
```

`ISOLATION_DEFAULT` nghĩa là dùng mức mặc định của CSDL, với H2 và PostgreSQL là `READ COMMITTED`, với MySQL InnoDB là `REPEATABLE READ` theo tài liệu MySQL. Ý nghĩa từng mức và các hiện tượng đọc bẩn, đọc không lặp lại, đọc bóng ma đã có ở module JDBC phần 03 và module SQL phần 10.

Đổi isolation cho từng method là hợp lệ nhưng hiếm khi cần. Phần lớn vấn đề tranh chấp được giải quyết tốt hơn bằng câu `UPDATE` có điều kiện hoặc khóa lạc quan, phần 05.

---

## 4.8 TransactionTemplate

Khi chỉ một đoạn code cần giao dịch, hoặc cần giao dịch trong một method không qua proxy, dùng `TransactionTemplate` mà Spring Boot tạo sẵn:

```java
tx.execute(status -> {
    db.sql("insert into customers (email, full_name) values ('m1@x.com', 'M')").update();
    status.setRollbackOnly();
    return "set rollback only";
});
```

Kết quả thật: trả `set rollback only`, không có ngoại lệ, **không còn dòng nào**. `setRollbackOnly` cho phép rollback mà không cần ném ngoại lệ.

| | `@Transactional` | `TransactionTemplate` |
|---|---|---|
| Phạm vi | Cả method | Một đoạn code tùy ý |
| Cần proxy | Có | Không |
| Bẫy gọi trong cùng lớp | Có | Không |
| Rollback không ném lỗi | Không trực tiếp | `status.setRollbackOnly()` |
| Đọc code | Gọn | Dài hơn |

Có `executeWithoutResult` khi không cần trả giá trị, phần 02 ghi chú 3 đã dùng để bọc batch.

---

## 4.9 Câu hỏi ôn tập

1. `REQUIRED` cư xử thế nào khi đã có giao dịch, khi chưa có?
2. Bản ghi audit với `REQUIRES_NEW` có còn không khi giao dịch ngoài rollback? Đọc hai dòng log nào để thấy?
3. Vì sao `REQUIRES_NEW` có thể làm hệ thống treo dưới tải? Mô tả thí nghiệm với pool 1 kết nối.
4. So sánh `REQUIRES_NEW` và `NESTED` về kết nối và về kết quả khi bên ngoài rollback.
5. `MANDATORY` dùng để làm gì?
6. `ISOLATION_DEFAULT` là mức nào trên H2, PostgreSQL, MySQL?
7. Khi nào chọn `TransactionTemplate` thay vì `@Transactional`?
