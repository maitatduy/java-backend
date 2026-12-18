# 3. Phụ thuộc bắc cầu và xung đột

## Mục lục

1. [Phụ thuộc bắc cầu](#31-phụ-thuộc-bắc-cầu)
2. [Đọc dependency:tree](#32-đọc-dependencytree)
3. [Xung đột phiên bản](#33-xung-đột-phiên-bản)
4. [Quy tắc nearest wins](#34-quy-tắc-nearest-wins)
5. [exclusions](#35-exclusions)
6. [optional](#36-optional)
7. [Lỗi do xung đột và cách chẩn đoán](#37-lỗi-do-xung-đột-và-cách-chẩn-đoán)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Phụ thuộc bắc cầu

Bạn khai báo A. A cần B. B cần C. Maven tự tải cả B và C:

```text
dự án ─> A ─> B ─> C
         trực tiếp   bắc cầu
```

Ví dụ thật: khai báo một dòng `junit-jupiter`, nhận về sáu thư viện:

```text
\- org.junit.jupiter:junit-jupiter:jar:5.11.0:test
   +- org.junit.jupiter:junit-jupiter-api:jar:5.11.0:test
   |  +- org.opentest4j:opentest4j:jar:1.3.0:test
   |  +- org.junit.platform:junit-platform-commons:jar:1.11.0:test
   |  \- org.apiguardian:apiguardian-api:jar:1.1.2:test
   +- org.junit.jupiter:junit-jupiter-params:jar:5.11.0:test
   \- org.junit.jupiter:junit-jupiter-engine:jar:5.11.0:test
      \- org.junit.platform:junit-platform-engine:jar:1.11.0:test
```

Maven biết A cần gì nhờ đọc file `.pom` của A trong kho.

---

## 3.2 Đọc dependency:tree

```text
mvn dependency:tree
```

| Ký hiệu | Ý nghĩa |
|---|---|
| `+-` | Phụ thuộc, còn anh em phía sau |
| `\-` | Phụ thuộc cuối cùng trong nhánh |
| `|` | Đường nối của nhánh cha |
| Độ thụt | Độ sâu: thụt một mức là phụ thuộc trực tiếp |
| Cột cuối | Scope |

Lệnh hữu ích:

| Lệnh | Dùng để |
|---|---|
| `mvn dependency:tree -Dverbose` | Hiện cả phiên bản **bị loại** và lý do |
| `mvn dependency:tree -Dincludes=org.opentest4j` | Chỉ hiện nhánh chứa thư viện cần tìm: ai kéo nó vào? |
| `mvn dependency:tree -Dscope=compile` | Chỉ phụ thuộc scope `compile` |
| `mvn dependency:list` | Danh sách phẳng đã giải quyết |
| `mvn dependency:tree -DoutputFile=tree.txt` | Ghi ra file để so sánh |

IntelliJ: cửa sổ Maven, mục **Dependencies**, hoặc chuột phải `pom.xml`, **Show Dependencies** để xem dạng sơ đồ.

---

## 3.3 Xung đột phiên bản

Hai thư viện cùng cần một thư viện thứ ba nhưng **khác phiên bản**:

```text
dự án
├── a:1.0 ──> log:1.0
└── b:1.0 ──> log:2.0
```

Classpath chỉ chứa được **một** bản `log`. Maven phải chọn, gọi là **dependency mediation**.

Maven **không** chọn bản mới nhất. Quy tắc là:

1. **Nearest wins**: bản ở **gần gốc** nhất trong cây thắng.
2. Cùng độ sâu thì **khai báo trước thắng**.

---

## 3.4 Quy tắc nearest wins

Kết quả đã chạy thử với các thư viện `demo.lib`:

**Cùng độ sâu, khai báo trước thắng**:

```text
khai báo a trước b:                 khai báo b trước a:
+- a:1.0                            +- b:1.0
|  \- log:1.0      <- chọn          |  \- log:2.0      <- chọn
\- b:1.0                            \- a:1.0
```

Chỉ đổi **thứ tự** khai báo mà phiên bản dùng thật đã khác.

**Gần hơn thắng**, dù cũ hơn:

```text
+- c:1.0
|  \- b:1.0
|     (log:2.0 ở độ sâu 3, bị loại)
\- a:1.0
   \- log:1.0      <- độ sâu 2, chọn
```

**Khai báo trực tiếp** luôn gần nhất, độ sâu 1, nên **luôn thắng**. Đây là cách đơn giản nhất để ép phiên bản:

```xml
<dependency>
    <groupId>demo.lib</groupId>
    <artifactId>log</artifactId>
    <version>2.0</version>
</dependency>
```

Cách tốt hơn là dùng `dependencyManagement`, xem ghi chú 4, vì nó ép phiên bản mà không thêm phụ thuộc trực tiếp.

Xem bản bị loại bằng `-Dverbose`:

```text
+- demo.lib:a:jar:1.0:compile
|  \- demo.lib:log:jar:1.0:compile
\- demo.lib:b:jar:1.0:compile
   \- (demo.lib:log:jar:2.0:compile - omitted for conflict with 1.0)
```

---

## 3.5 exclusions

Loại bỏ một phụ thuộc bắc cầu khỏi một nhánh:

```xml
<dependency>
    <groupId>demo.lib</groupId>
    <artifactId>a</artifactId>
    <version>1.0</version>
    <exclusions>
        <exclusion>
            <groupId>demo.lib</groupId>
            <artifactId>log</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

```text
\- demo.lib:a:jar:1.0:compile       log không còn
```

Trường hợp dùng thực tế:

| Tình huống | Loại bỏ |
|---|---|
| Spring Boot dùng Jetty thay Tomcat | `spring-boot-starter-tomcat` khỏi `spring-boot-starter-web` |
| Dùng Log4j2 thay Logback | `spring-boot-starter-logging` |
| Thư viện kéo theo bản logging cũ gây xung đột | `commons-logging`, `log4j` cũ |
| Thư viện kéo theo bản có lỗ hổng bảo mật | Bản lỗi, rồi khai báo bản đã vá |

`exclusion` không ghi `version`: nó loại mọi phiên bản. Dùng `*` cho `groupId` và `artifactId` để loại **toàn bộ** phụ thuộc bắc cầu của một thư viện.

---

## 3.6 optional

Khi viết **thư viện**, đánh dấu phụ thuộc chỉ cần cho tính năng phụ:

```xml
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.17.2</version>
    <optional>true</optional>
</dependency>
```

Thư viện của bạn biên dịch được với Jackson, nhưng dự án dùng thư viện của bạn **không tự nhận** Jackson. Muốn dùng tính năng JSON thì họ tự khai báo.

| | `optional` | `exclusions` |
|---|---|---|
| Ai quyết định | Tác giả thư viện | Người dùng thư viện |
| Khai báo ở | `pom.xml` của thư viện | `pom.xml` của dự án dùng |

Spring Boot dùng `optional` rất nhiều trong các module auto-configure.

---

## 3.7 Lỗi do xung đột và cách chẩn đoán

Xung đột phiên bản **không** gây lỗi build mà gây lỗi **lúc chạy**, thường khó hiểu:

| Lỗi | Nghĩa là |
|---|---|
| `NoSuchMethodError` | Code biên dịch với bản có method này, lúc chạy lại dùng bản không có |
| `NoClassDefFoundError`, `ClassNotFoundException` | Class có trong bản này, không có trong bản được chọn |
| `AbstractMethodError`, `IncompatibleClassChangeError` | Hai thư viện được biên dịch với hai bản khác nhau của cùng một API |
| Hành vi lạ, cấu hình không có tác dụng | Hai bản của cùng một thư viện cùng nằm trên classpath dưới hai `groupId` khác nhau |

Quy trình chẩn đoán:

```text
1. Đọc stack trace, lấy tên class hoặc package gây lỗi
2. mvn dependency:tree -Dverbose -Dincludes=<groupId>
3. Xem bản nào được chọn, bản nào bị omitted, ai kéo vào
4. Ép bản tương thích bằng dependencyManagement, hoặc exclusions
5. Chạy lại test
```

Phòng ngừa: plugin `maven-enforcer-plugin` với luật `dependencyConvergence` làm build **thất bại** khi có xung đột phiên bản, thay vì để lỗi lộ ra lúc chạy. Xem phần 08.

---

## 3.8 Câu hỏi ôn tập

1. Phụ thuộc bắc cầu là gì? Maven biết thư viện A cần gì bằng cách nào?
2. Đọc các ký hiệu `+-`, `\-`, `|` trong `dependency:tree`.
3. Tìm ai kéo một thư viện vào dự án bằng lệnh nào?
4. Maven chọn phiên bản thế nào khi xung đột? Có chọn bản mới nhất không?
5. Đổi thứ tự khai báo hai phụ thuộc có thể làm thay đổi gì?
6. `exclusions` và `optional` khác nhau thế nào? Ai khai báo mỗi loại?
7. Vì sao xung đột phiên bản thường gây `NoSuchMethodError` lúc chạy chứ không lỗi lúc build?
8. Mô tả quy trình chẩn đoán xung đột phiên bản.
