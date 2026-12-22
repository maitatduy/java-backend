# 2. Quy tắc rollback

## Mục lục

1. [Mặc định chỉ rollback với ngoại lệ unchecked](#21-mặc-định-chỉ-rollback-với-ngoại-lệ-unchecked)
2. [Checked exception vẫn commit](#22-checked-exception-vẫn-commit)
3. [rollbackFor và noRollbackFor](#23-rollbackfor-và-norollbackfor)
4. [Lỗi từ CSDL](#24-lỗi-từ-csdl)
5. [Bắt ngoại lệ của method bên trong](#25-bắt-ngoại-lệ-của-method-bên-trong)
6. [Bắt ngoại lệ trong cùng method](#26-bắt-ngoại-lệ-trong-cùng-method)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Mặc định chỉ rollback với ngoại lệ unchecked

| Ngoại lệ ném ra khỏi method | Mặc định |
|---|---|
| `RuntimeException` và lớp con | Rollback |
| `Error` và lớp con | Rollback |
| Checked exception, lớp con của `Exception` không phải `RuntimeException` | **Commit** |

Quy tắc này có từ thời EJB: checked exception được coi là một kết quả nghiệp vụ dự kiến trước, còn runtime exception là lỗi không lường được.

---

## 2.2 Checked exception vẫn commit

```java
public static class BusinessException extends Exception { ... }

@Transactional
public void checked(String a, String b) throws BusinessException {
    add(a);
    add(b);
    throw new BusinessException("business");
}
```

Kết quả thật:

```text
ngoại lệ        : BusinessException: business
dòng còn lại    : [c1@x.com, c2@x.com]
log             : Initiating transaction commit
                  Committing JDBC transaction on Connection [...]
```

Method ném lỗi nhưng dữ liệu **vẫn được lưu**. Đây là một trong những bất ngờ phổ biến nhất với Spring. Người gọi nhận ngoại lệ và nghĩ thao tác đã thất bại, trong khi CSDL đã có dữ liệu dở dang.

---

## 2.3 rollbackFor và noRollbackFor

```java
@Transactional(rollbackFor = Exception.class)
public void checkedRollback(String a, String b) throws BusinessException { ... }
```

Kết quả thật: ngoại lệ `BusinessException`, **không còn dòng nào**. Dòng log đầu tiên ghi rõ quy tắc mới:

```text
Creating new transaction with name [...Writer.checkedRollback]: PROPAGATION_REQUIRED,ISOLATION_DEFAULT,-java.lang.Exception
```

Dấu `-` trước tên lớp nghĩa là rollback khi gặp lớp đó.

Ba cách xử lý cho cả dự án:

| Cách | Ưu | Nhược |
|---|---|---|
| Ngoại lệ nghiệp vụ kế thừa `RuntimeException` | Không phải nhớ gì | Không còn được trình biên dịch nhắc xử lý |
| `rollbackFor = Exception.class` ở mọi chỗ | Giữ checked exception | Dễ quên ở một method |
| Annotation riêng gộp `@Transactional(rollbackFor = Exception.class)` | Không quên | Thêm một annotation phải biết |

Phần lớn dự án Spring chọn cách thứ nhất. `noRollbackFor` làm điều ngược lại: commit dù gặp một runtime exception cụ thể, hiếm khi cần.

---

## 2.4 Lỗi từ CSDL

Thêm `e1@x.com` rồi thêm một email đã tồn tại, trong một method `@Transactional`. Kết quả thật:

```text
ngoại lệ     : DuplicateKeyException ... Unique index or primary key violation
dòng còn lại : []
```

`DuplicateKeyException` là `DataAccessException`, là `RuntimeException`, nên giao dịch rollback và dòng hợp lệ trước đó cũng bị hủy. Đây là lợi ích của việc Spring chuyển `SQLException` checked thành ngoại lệ unchecked: lỗi CSDL tự động gây rollback.

---

## 2.5 Bắt ngoại lệ của method bên trong

Service `Orders` gọi `Audit.required`, cả hai có `@Transactional`. `Audit.required` ném lỗi, `Orders` bắt lỗi đó và cho rằng mọi việc vẫn ổn:

```java
@Transactional
public void outerCatchesRequired(String e) {
    add(e);
    try {
        audit.required("inner-" + e);
    } catch (IllegalStateException ex) {
        // bỏ qua, coi như không sao
    }
}
```

Kết quả thật:

```text
caught inside : inner boom
ngoại lệ      : UnexpectedRollbackException: Transaction rolled back because it has been marked as rollback-only
dòng còn lại  : []
```

Log giải thích từng bước:

```text
Participating in existing transaction
Participating transaction failed - marking existing transaction as rollback-only
Setting JDBC transaction [...] rollback-only
Global transaction is marked as rollback-only but transactional code requested commit
```

`Audit.required` không tạo giao dịch mới mà **tham gia** giao dịch của `Orders`. Khi nó ném lỗi, proxy của nó không thể rollback một mình, vì giao dịch không thuộc về nó. Proxy đánh dấu cả giao dịch là **chỉ được rollback**. Bắt ngoại lệ không xóa được dấu đó. Khi `Orders` kết thúc và xin commit, transaction manager phát hiện dấu và ném `UnexpectedRollbackException`.

Cách sửa tùy ý định:

- Muốn cả nghiệp vụ thất bại: đừng bắt, để ngoại lệ đi ra ngoài.
- Muốn phần bên trong thất bại riêng mà phần ngoài vẫn commit: dùng `NESTED` hoặc `REQUIRES_NEW`, ghi chú 4.
- Muốn bỏ qua một lỗi dự kiến: kiểm tra trước để không ném, thay vì ném rồi bắt.

---

## 2.6 Bắt ngoại lệ trong cùng method

Nếu ngoại lệ được ném và bắt **trong cùng một method**, không đi qua proxy nào, thì giao dịch không bị đánh dấu:

```java
@Transactional
public void importOne(Row r) {
    try {
        jdbc.update(...);          // ném DuplicateKeyException
    } catch (DuplicateKeyException e) {
        log.warn("trùng, bỏ qua");
    }
    jdbc.update(...);              // vẫn chạy và được commit
}
```

Kết quả thật: bắt được `DuplicateKeyException`, method kết thúc bình thường, dòng `q1@x.com` được commit. Chỉ proxy giao dịch mới đánh dấu rollback. `JdbcTemplate` không phải proxy giao dịch nên lỗi của nó không đánh dấu gì.

Tuy nhiên có một bẫy khác ở tầng CSDL: theo tài liệu PostgreSQL, sau khi một câu lệnh lỗi trong giao dịch, mọi câu lệnh tiếp theo đều bị từ chối với `current transaction is aborted` cho tới khi rollback. H2 và MySQL không có hành vi này. Cách an toàn trên mọi CSDL là kiểm tra trước hoặc dùng savepoint.

---

## 2.7 Câu hỏi ôn tập

1. Liệt kê loại ngoại lệ nào gây rollback, loại nào gây commit theo mặc định.
2. Method `@Transactional` ném một checked exception. Dữ liệu còn không? Đọc dòng log nào để biết?
3. `-java.lang.Exception` trong log nghĩa là gì?
4. Vì sao `DuplicateKeyException` tự động gây rollback?
5. Giải thích `UnexpectedRollbackException` bằng bốn dòng log ở mục 2.5.
6. Ném và bắt ngoại lệ trong cùng một method có đánh dấu rollback không? PostgreSQL thêm vấn đề gì?
