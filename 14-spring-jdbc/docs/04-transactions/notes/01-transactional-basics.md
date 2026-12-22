# 1. @Transactional cơ bản

## Mục lục

1. [Không có giao dịch](#11-không-có-giao-dịch)
2. [Thêm @Transactional](#12-thêm-transactional)
3. [Proxy làm gì](#13-proxy-làm-gì)
4. [Một kết nối cho cả giao dịch](#14-một-kết-nối-cho-cả-giao-dịch)
5. [Đọc log của transaction manager](#15-đọc-log-của-transaction-manager)
6. [Đặt @Transactional ở đâu](#16-đặt-transactional-ở-đâu)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Không có giao dịch

Một method thêm hai khách hàng rồi gặp lỗi:

```java
public void noTx(String a, String b) {
    add(a);
    add(b);
    throw new IllegalStateException("boom");
}
```

Kết quả thật: ngoại lệ `boom` được ném ra, **cả hai khách hàng đều đã được lưu**.

Không có giao dịch thì kết nối ở chế độ auto-commit, phần 00 ghi chú 2. Mỗi câu `INSERT` được commit ngay khi chạy xong. Ngoại lệ sau đó không thể lấy lại những gì đã commit.

---

## 1.2 Thêm @Transactional

```java
@Transactional
public void runtime(String a, String b) {
    add(a);
    add(b);
    throw new IllegalStateException("boom");
}
```

Kết quả thật: ngoại lệ `boom` được ném ra, **không khách hàng nào được lưu**.

Cùng code, chỉ thêm một annotation. Mọi câu lệnh bên trong method trở thành một đơn vị: tất cả được commit khi method kết thúc bình thường, hoặc tất cả bị rollback khi method ném ngoại lệ runtime.

Không cần `@EnableTransactionManagement`: Spring Boot bật sẵn khi có transaction manager.

---

## 1.3 Proxy làm gì

Kết quả thật khi in lớp của bean `Writer`:

```text
com.backend.springjdbc.tx.TxServices$Writer$$SpringCGLIB$$0
```

Thứ được tiêm vào không phải `Writer` của bạn mà là một **lớp con do Spring sinh ra**. Khi bạn gọi `writer.runtime(...)`, lời gọi đi qua proxy trước:

```text
caller -> proxy.runtime()
            1. mượn kết nối, tắt auto-commit
            2. gọi Writer.runtime() thật
            3a. trả bình thường      -> commit
            3b. ném RuntimeException -> rollback
            4. bật lại auto-commit, trả kết nối về pool
```

Hiểu điều này là hiểu gần hết các bẫy ở ghi chú 3: giao dịch chỉ có khi lời gọi **đi qua proxy**.

---

## 1.4 Một kết nối cho cả giao dịch

Code bên trong method gọi `JdbcClient` nhiều lần. Làm sao các lần gọi đó cùng nằm trong một giao dịch?

Transaction manager mượn một kết nối và gắn nó vào **luồng hiện tại**. Mỗi lần `JdbcTemplate` cần kết nối, nó hỏi `DataSourceUtils` trước. Nếu luồng đang có kết nối của giao dịch thì dùng lại kết nối đó, nếu không thì mượn mới từ pool.

Kết quả thật: trong một method `@Transactional`, ba lần gọi `select session_id()` trả `3,3,3`, và `TransactionSynchronizationManager.isActualTransactionActive()` là `true`.

Hệ quả quan trọng:

- Giao dịch gắn với **luồng**. Code chạy trên luồng khác, ví dụ trong `CompletableFuture.supplyAsync`, không thuộc giao dịch đó, theo tài liệu Spring.
- Tự lấy `dataSource.getConnection()` trong method `@Transactional` thì nhận một kết nối **khác**, nằm ngoài giao dịch, kết quả thật ở ghi chú 3 mục 3.6. Luôn đi qua `JdbcTemplate`, `JdbcClient` hoặc `DataSourceUtils.getConnection`.

---

## 1.5 Đọc log của transaction manager

```properties
logging.level.org.springframework.jdbc.support.JdbcTransactionManager=DEBUG
```

Kết quả thật cho method `runtime`, rút gọn tên kết nối:

```text
Creating new transaction with name [...Writer.runtime]: PROPAGATION_REQUIRED,ISOLATION_DEFAULT
Acquired Connection [HikariProxyConnection@1003521077 wrapping conn10 ...] for JDBC transaction
Switching JDBC Connection [...] to manual commit
Initiating transaction rollback
Rolling back JDBC transaction on Connection [...]
Releasing JDBC Connection [...] after transaction
```

| Dòng | Nghĩa |
|---|---|
| `Creating new transaction with name [...]` | Proxy bắt đầu giao dịch, tên là lớp và method |
| `PROPAGATION_REQUIRED,ISOLATION_DEFAULT` | Các thuộc tính đang dùng, ghi chú 4 |
| `Acquired Connection` | Mượn kết nối từ pool |
| `Switching ... to manual commit` | Tắt auto-commit |
| `Rolling back` hoặc `Committing` | Kết thúc giao dịch |
| `Releasing JDBC Connection` | Trả kết nối về pool |

Khi nghi ngờ "method này có giao dịch không", bật log này là cách trả lời nhanh nhất. Không thấy dòng `Creating new transaction` nghĩa là không có giao dịch.

---

## 1.6 Đặt @Transactional ở đâu

| Vị trí | Nên không |
|---|---|
| Method public của service | Nên. Một method service là một nghiệp vụ |
| Cả lớp service | Được, áp dụng cho mọi method public |
| Repository | Thường không cần. Giao dịch nên bao trùm cả nghiệp vụ, không chỉ một câu lệnh |
| Controller | Không nên. Giao dịch kéo dài cả thời gian xử lý HTTP |
| Interface | Theo tài liệu Spring, đặt ở lớp cụ thể thì rõ ràng hơn |

Ví dụ đặt hàng gồm trừ tồn kho, tạo đơn, tạo các dòng chi tiết. Ba repository khác nhau, một method service `@Transactional` bao cả ba. Lỗi ở dòng chi tiết thứ hai thì tồn kho cũng được hoàn lại.

---

## 1.7 Câu hỏi ôn tập

1. Không có `@Transactional`, method thêm hai dòng rồi ném lỗi thì còn lại bao nhiêu dòng? Vì sao?
2. Lớp của bean được tiêm vào có tên dạng `...$$SpringCGLIB$$0`. Nó là gì và làm gì?
3. Vì sao nhiều lần gọi `JdbcClient` trong một method lại dùng chung một kết nối?
4. Code chạy trong `CompletableFuture.supplyAsync` bên trong method `@Transactional` có thuộc giao dịch không?
5. Kể sáu dòng log của một giao dịch bị rollback và nghĩa của từng dòng.
6. Vì sao nên đặt `@Transactional` ở service thay vì ở repository hay controller?
