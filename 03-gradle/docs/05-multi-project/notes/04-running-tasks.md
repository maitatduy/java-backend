# 4. Chạy task trong build nhiều project

## Mục lục

1. [Tên task và đường dẫn task](#41-tên-task-và-đường-dẫn-task)
2. [Chạy từ thư mục con](#42-chạy-từ-thư-mục-con)
3. [Chọn project từ thư mục gốc](#43-chọn-project-từ-thư-mục-gốc)
4. [Chạy song song](#44-chạy-song-song)
5. [So với reactor của Maven](#45-so-với-reactor-của-maven)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Tên task và đường dẫn task

| Lệnh ở thư mục gốc | Chạy |
|---|---|
| `gradle test` | Task `test` của **mọi** project có task đó |
| `gradle :shop-api:test` | Chỉ task `test` của `shop-api`, cùng các task nó cần |
| `gradle :test` | Task `test` của project gốc, nếu có |

Tên không có dấu hai chấm là **tên task**, áp cho mọi project. Có dấu hai chấm là **đường dẫn task**, chỉ một project.

Kết quả thật của `gradle test` ở thư mục gốc, trích:

```text
> Task :shop-common:test NO-SOURCE
> Task :shop-api:test UP-TO-DATE
```

Kết quả thật của `gradle :shop-api:test`, trích:

```text
> Task :shop-common:compileJava UP-TO-DATE
> Task :shop-api:compileJava UP-TO-DATE
> Task :shop-api:test UP-TO-DATE
```

Chỉ `shop-common:compileJava` chạy kèm vì `shop-api` cần, không có `shop-common:test`.

---

## 4.2 Chạy từ thư mục con

```text
cd shop-api
gradle test
```

Gradle đi ngược lên tìm `settings.gradle.kts`, nhận ra đây là project `:shop-api`, và chạy `test` **của project này**. Kết quả thật, trích:

```text
> Task :shop-common:compileJava UP-TO-DATE
> Task :shop-common:jar UP-TO-DATE
> Task :shop-api:compileJava UP-TO-DATE
> Task :shop-api:test UP-TO-DATE
```

Từ thư mục con, dùng wrapper ở thư mục gốc: `../gradlew test`.

---

## 4.3 Chọn project từ thư mục gốc

| Lệnh | Tác dụng |
|---|---|
| `gradle :shop-api:build` | Build `shop-api` và những gì nó cần |
| `gradle :shop-api:buildNeeded` | Build `shop-api` và **build đầy đủ** mọi project nó phụ thuộc, kể cả test |
| `gradle :shop-common:buildDependents` | Build `shop-common` và mọi project phụ thuộc vào nó |
| `gradle -p shop-api build` | Như chạy `gradle build` trong thư mục `shop-api` |
| `gradle :shop-api:tasks` | Liệt kê task của một project |
| `gradle :shop-api:dependencies` | Cây phụ thuộc của một project |

`buildNeeded` và `buildDependents` do plugin `java` tạo. Kết quả thật của `gradle :shop-api:buildNeeded` có cả `:shop-common:test`, `:shop-common:build`, `:shop-common:buildNeeded`.

---

## 4.4 Chạy song song

```properties
# gradle.properties
org.gradle.parallel=true
```

Hoặc từng lần: `gradle build --parallel`.

Gradle chạy song song các task của **các project khác nhau** khi chúng không phụ thuộc nhau. Số luồng mặc định bằng số nhân CPU, đổi bằng `--max-workers=4`.

Điều kiện để song song an toàn: các project không ghi chung file, không đọc trạng thái của nhau qua `project(":x").tasks...` trong build script. Convention plugin giúp đạt điều kiện này, `allprojects` thì không.

---

## 4.5 So với reactor của Maven

| Maven | Gradle |
|---|---|
| `mvn test` ở gốc | `gradle test` |
| `mvn -pl shop-api test` | `gradle :shop-api:test` |
| `mvn -pl shop-api -am install` | `gradle :shop-api:build`, tự build những gì cần |
| `mvn -pl shop-common -amd install` | `gradle :shop-common:buildDependents` |
| `mvn -rf :shop-api` | Không cần: task đã thành công là `UP-TO-DATE` |
| `mvn -T 4` | `--parallel --max-workers=4` |

Khác biệt lớn: Maven build theo **module**, mỗi module chạy hết lifecycle rồi mới sang module sau. Gradle build theo **task**, `shop-api:compileJava` có thể chạy ngay khi `shop-common:jar` xong mà không đợi `shop-common:test`.

---

## 4.6 Câu hỏi ôn tập

1. `gradle test` và `gradle :shop-api:test` khác nhau thế nào?
2. Chạy `gradle test` trong thư mục `shop-api` thì Gradle chạy những gì?
3. `buildNeeded` và `buildDependents` dùng khi nào?
4. Bật chạy song song thế nào? Điều kiện để song song an toàn?
5. Viết lệnh Gradle tương đương `mvn -pl shop-api -am install` và `mvn -rf :shop-api`.
6. Build theo module và build theo task khác nhau thế nào?
