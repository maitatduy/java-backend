# 3. Bẫy của proxy

## Mục lục

1. [Gọi method trong cùng lớp](#31-gọi-method-trong-cùng-lớp)
2. [Cách sửa gọi trong cùng lớp](#32-cách-sửa-gọi-trong-cùng-lớp)
3. [Method private và method package-private](#33-method-private-và-method-package-private)
4. [readOnly không chặn ghi trên H2](#34-readonly-không-chặn-ghi-trên-h2)
5. [timeout](#35-timeout)
6. [Kết nối lấy ngoài giao dịch](#36-kết-nối-lấy-ngoài-giao-dịch)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Gọi method trong cùng lớp

```java
public void outerCallsThis(String a, String b) {
    this.innerTx(a, b);
}

@Transactional
public void innerTx(String a, String b) {
    add(a);
    // in trạng thái giao dịch ở đây
    add(b);
    throw new IllegalStateException("boom");
}
```

Gọi `writer.outerCallsThis(...)` từ bên ngoài. Kết quả thật:

```text
trạng thái trong innerTx : active=false name=null
ngoại lệ                 : IllegalStateException: boom
dòng còn lại             : [f1@x.com, f2@x.com]
```

`innerTx` có `@Transactional` nhưng **không có giao dịch**, cả hai dòng được lưu.

Lý do nằm ở ghi chú 1 mục 1.3. Lời gọi từ ngoài đi vào proxy ở `outerCallsThis`, method này không có `@Transactional` nên proxy không làm gì và chuyển vào đối tượng thật. Bên trong đối tượng thật, `this` là chính nó, **không phải proxy**. Lời gọi `this.innerTx` đi thẳng, không qua proxy nào.

Bẫy này không có lỗi, không có cảnh báo. Chỉ log của transaction manager, ở đây là không có dòng `Creating new transaction`, mới cho biết.

---

## 3.2 Cách sửa gọi trong cùng lớp

| Cách | Mô tả |
|---|---|
| Đặt `@Transactional` ở method được gọi từ ngoài | Đơn giản nhất. Ở ví dụ trên, đặt lên `outerCallsThis` |
| Tách sang một bean khác | `innerTx` nằm trong một service riêng, lời gọi đi qua proxy của service đó |
| Dùng `TransactionTemplate` | Bao đoạn code cần giao dịch bằng code, ghi chú 4 |
| Tự tiêm chính mình | Được, nhưng khó hiểu, thường là dấu hiệu nên tách lớp |

Theo tài liệu Spring, chế độ AspectJ dệt code lúc biên dịch không có giới hạn này, nhưng ít dự án dùng.

---

## 3.3 Method private và method package-private

Kết quả thật, gọi từ bên ngoài qua proxy:

| Method có `@Transactional` | Trạng thái bên trong |
|---|---|
| `private`, gọi từ một method public cùng lớp | `active=false` |
| package-private, gọi qua tham chiếu tới proxy | `active=true`, có dòng `Creating new transaction` |

Method `private` không bao giờ có giao dịch: proxy là lớp con, không ghi đè được method `private`, và mọi lời gọi tới nó đều từ bên trong lớp.

Theo tài liệu Spring 6.0, proxy dạng lớp con hỗ trợ `@Transactional` trên method `protected` và package-private, trước đó chỉ method `public`. Dù vậy, đặt `@Transactional` trên method `public` của service vẫn là quy ước rõ ràng nhất.

---

## 3.4 readOnly không chặn ghi trên H2

```java
@Transactional(readOnly = true)
public String readOnlyWrite(String a) {
    add(a);
    ...
}
```

Kết quả thật:

```text
trạng thái   : active=true readOnly=true
dòng còn lại : [i1@x.com]
```

Giao dịch đúng là chỉ đọc, nhưng câu `INSERT` vẫn chạy và được commit. `readOnly = true` là một **gợi ý** truyền xuống kết nối qua `Connection.setReadOnly(true)`. Driver và CSDL tự quyết định làm gì với gợi ý đó. H2 bỏ qua.

Theo tài liệu từng CSDL:

- PostgreSQL từ chối ghi với lỗi `cannot execute INSERT in a read-only transaction`.
- MySQL cũng từ chối ghi trong giao dịch chỉ đọc.
- Với JPA, `readOnly` còn tắt việc kiểm tra thay đổi của Hibernate, giảm việc phải làm, module Spring Data JPA.

Vì vậy `readOnly = true` có ích cho hiệu năng và cho việc định tuyến tới bản sao chỉ đọc, nhưng **không** phải cơ chế bảo vệ dữ liệu. Test chạy trên H2 sẽ không phát hiện một method chỉ đọc lỡ ghi dữ liệu.

---

## 3.5 timeout

```java
@Transactional(timeout = 1)
public void slow() throws InterruptedException {
    add("slow1@x.com");
    Thread.sleep(1500);
    add("slow2@x.com");
}
```

Kết quả thật:

```text
TransactionTimedOutException: Transaction timed out: deadline was Tue Dec 22 23:48:54 ICT 2026
dòng còn lại : []
```

`timeout` tính bằng giây từ lúc giao dịch bắt đầu. Spring kiểm tra hạn chót **mỗi khi một câu lệnh mới được chuẩn bị**, và đặt `queryTimeout` cho câu lệnh đó bằng thời gian còn lại. Ở đây câu `INSERT` thứ hai phát hiện đã quá hạn và ném lỗi, giao dịch rollback.

Hệ quả: nếu sau khi quá hạn không còn câu lệnh nào thì không có lỗi. Kết quả thật với method thêm một dòng, ngủ 1,5 giây rồi kết thúc, cùng `timeout = 1`: method trả về bình thường và dòng được commit. `timeout` chỉ giới hạn công việc với CSDL, không giới hạn code Java.

---

## 3.6 Kết nối lấy ngoài giao dịch

```java
@Transactional
public void mixed() throws SQLException {
    db.sql("insert ...").update();                    // trong giao dịch
    try (Connection c = dataSource.getConnection()) {  // kết nối khác, auto-commit
        c.createStatement().executeUpdate("insert ...");
    }
    throw new IllegalStateException("boom");
}
```

Kết quả thật: ngoại lệ `boom`, dòng thêm qua `JdbcClient` bị rollback, chỉ còn lại dòng thêm qua `dataSource.getConnection()`, vì nó đi trên một kết nối khác ở chế độ auto-commit.

Mọi code truy cập CSDL trong ứng dụng Spring nên đi qua `JdbcTemplate`, `JdbcClient`, hoặc `DataSourceUtils.getConnection(dataSource)` để tham gia giao dịch đang có.

---

## 3.7 Câu hỏi ôn tập

1. Vì sao `this.innerTx()` không có giao dịch dù `innerTx` có `@Transactional`?
2. Nêu bốn cách sửa bẫy gọi trong cùng lớp.
3. `@Transactional` trên method `private` có tác dụng không? Trên method package-private trong Spring 6 thì sao?
4. `readOnly = true` trên H2 cư xử thế nào khi có câu `INSERT`? Trên PostgreSQL thì sao?
5. `timeout = 1` có dừng một method đang ngủ 10 giây không? Khi nào thì lỗi được ném?
6. Vì sao không nên gọi `dataSource.getConnection()` trực tiếp trong method `@Transactional`?
