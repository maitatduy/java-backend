# 3. Khóa tự sinh và NULL

## Mục lục

1. [Lấy id do cơ sở dữ liệu sinh ra](#31-lấy-id-do-cơ-sở-dữ-liệu-sinh-ra)
2. [setNull](#32-setnull)
3. [Cái bẫy WHERE cột = NULL](#33-cái-bẫy-where-cột--null)
4. [Tham số có thể NULL trong điều kiện](#34-tham-số-có-thể-null-trong-điều-kiện)
5. [Câu hỏi ôn tập](#35-câu-hỏi-ôn-tập)

---

## 3.1 Lấy id do cơ sở dữ liệu sinh ra

Cột `AUTO_INCREMENT` do cơ sở dữ liệu tự sinh giá trị. Sau khi thêm, ứng dụng thường cần id đó, ví dụ để trả về cho client hoặc thêm dòng ở bảng con:

```java
try (PreparedStatement ps = c.prepareStatement(
        "INSERT INTO app_user (username, password, note) VALUES (?, ?, ?)",
        Statement.RETURN_GENERATED_KEYS)) {
    ...
    ps.executeUpdate();
    try (ResultSet keys = ps.getGeneratedKeys()) {
        keys.next();
        long id = keys.getLong(1);
    }
}
```

Kết quả thật, bảng đã có hai dòng trước đó:

```text
inserted binh generated id=3
inserted chi generated id=4
```

Không dùng `SELECT MAX(id)` sau khi thêm: khi nhiều request chạy đồng thời, `MAX(id)` có thể là id của dòng do request khác vừa thêm.

---

## 3.2 setNull

`setInt`, `setLong` nhận kiểu nguyên thủy nên không truyền được `null`. Dùng `setNull` kèm kiểu SQL:

```java
ps.setNull(3, Types.VARCHAR);
```

Hoặc `setObject(i, value)` với `value` là `Integer`, `String`... có thể `null`.

---

## 3.3 Cái bẫy WHERE cột = NULL

Trong SQL, `NULL` nghĩa là "không biết". So sánh `= NULL` cho kết quả "không biết", không bao giờ đúng. Kết quả thật, bảng có 4 dòng với `note` là `NULL`:

```text
WHERE note = NULL found row: false
WHERE note IS NULL count: 4
```

Câu `WHERE note = ?` với `setNull` **không** tìm được dòng nào. Muốn tìm dòng `NULL` phải viết `IS NULL`.

---

## 3.4 Tham số có thể NULL trong điều kiện

Khi tham số lọc có thể là `null`, chọn câu SQL theo giá trị:

```java
String sql = note == null
        ? "SELECT username FROM app_user WHERE note IS NULL"
        : "SELECT username FROM app_user WHERE note = ?";
```

Hai câu SQL đều cố định, không ghép dữ liệu người dùng vào, nên vẫn an toàn.

---

## 3.5 Câu hỏi ôn tập

1. Lấy id tự sinh sau khi `INSERT` bằng cách nào?
2. Vì sao không dùng `SELECT MAX(id)` để lấy id vừa thêm?
3. Truyền `null` cho tham số số nguyên thế nào?
4. `WHERE note = ?` với `setNull` tìm được những dòng nào?
5. Viết câu SQL tìm các dòng có `note` là `NULL`.
6. Xử lý tham số lọc có thể `null` thế nào cho an toàn?
