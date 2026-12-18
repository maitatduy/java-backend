# 2. Cài đặt Maven

## Mục lục

1. [Yêu cầu: JDK](#21-yêu-cầu-jdk)
2. [Tải và giải nén](#22-tải-và-giải-nén)
3. [Biến môi trường trên Windows](#23-biến-môi-trường-trên-windows)
4. [Cài trên Linux và macOS](#24-cài-trên-linux-và-macos)
5. [Kiểm tra cài đặt](#25-kiểm-tra-cài-đặt)
6. [Thư mục cài đặt và thư mục người dùng](#26-thư-mục-cài-đặt-và-thư-mục-người-dùng)
7. [Maven trong IntelliJ IDEA](#27-maven-trong-intellij-idea)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Yêu cầu: JDK

Maven là chương trình Java, cần **JDK**, không phải chỉ JRE, vì phải gọi trình biên dịch:

| Maven | JDK tối thiểu để chạy Maven |
|---|---|
| 3.9.x | Java 8 |
| 4.0 | Java 17 |

JDK chạy Maven cũng là JDK biên dịch dự án, trừ khi cấu hình toolchain. Tài liệu này dùng JDK 17.

Kiểm tra:

```text
java -version
javac -version
```

Maven tìm JDK theo thứ tự: biến `JAVA_HOME`, rồi lệnh `java` trong `PATH`. **Nên đặt `JAVA_HOME`** để tránh Maven dùng nhầm một JRE cũ.

---

## 2.2 Tải và giải nén

1. Vào trang chính thức `maven.apache.org`, mục Download.
2. Tải file **Binary zip archive**, ví dụ `apache-maven-3.9.9-bin.zip`. Không tải bản `src`.
3. Giải nén vào thư mục không có dấu cách và không có ký tự tiếng Việt, ví dụ:

```text
C:\tools\apache-maven-3.9.9
├── bin\          mvn, mvn.cmd, mvnDebug
├── boot\
├── conf\         settings.xml toàn cục
└── lib\          thư viện của chính Maven
```

Maven **không có trình cài đặt**: giải nén là xong, chỉ cần khai báo đường dẫn.

Có thể cài qua trình quản lý gói:

| Hệ điều hành | Lệnh |
|---|---|
| Windows | `winget install Apache.Maven` hoặc `choco install maven`, `scoop install maven` |
| macOS | `brew install maven` |
| Ubuntu, Debian | `sudo apt install maven`, phiên bản có thể cũ |
| Mọi nơi | SDKMAN: `sdk install maven` |

---

## 2.3 Biến môi trường trên Windows

Mở **Edit the system environment variables**, nút **Environment Variables**:

| Biến | Giá trị |
|---|---|
| `JAVA_HOME` | `C:\Program Files\Eclipse Adoptium\jdk-17...` thư mục gốc JDK, **không** có `\bin` |
| `MAVEN_HOME` | `C:\tools\apache-maven-3.9.9`, không bắt buộc nhưng tiện |
| `Path` | Thêm `%MAVEN_HOME%\bin` và `%JAVA_HOME%\bin` |

Sau khi sửa, **mở terminal mới**. Terminal đang mở không nhận biến môi trường mới.

Lỗi hay gặp:

| Lỗi | Nguyên nhân |
|---|---|
| `'mvn' is not recognized` | Chưa thêm `bin` vào `Path`, hoặc chưa mở terminal mới |
| `The JAVA_HOME environment variable is not defined correctly` | `JAVA_HOME` trỏ tới `...\bin` hoặc thư mục không tồn tại |
| `No compiler is provided in this environment` | `JAVA_HOME` trỏ tới JRE thay vì JDK |

---

## 2.4 Cài trên Linux và macOS

Giải nén vào `/opt` rồi thêm vào file cấu hình shell như `~/.bashrc` hoặc `~/.zshrc`:

```text
export JAVA_HOME=/usr/lib/jvm/temurin-17-jdk-amd64
export MAVEN_HOME=/opt/apache-maven-3.9.9
export PATH="$MAVEN_HOME/bin:$JAVA_HOME/bin:$PATH"
```

Nạp lại cấu hình: `source ~/.bashrc`.

Trên macOS, lấy đường dẫn JDK bằng `/usr/libexec/java_home -v 17`.

---

## 2.5 Kiểm tra cài đặt

```text
mvn -v
```

Kết quả mẫu:

```text
Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Maven home: C:\tools\apache-maven-3.9.9
Java version: 17.0.20.1, vendor: Eclipse Adoptium, runtime: C:\Program Files\Eclipse Adoptium\jdk-17.0.20.101-hotspot
Default locale: en_US, platform encoding: Cp1252
OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"
```

Đọc kỹ ba dòng:

| Dòng | Kiểm tra |
|---|---|
| `Maven home` | Đúng thư mục vừa giải nén |
| `Java version`, `runtime` | Đúng JDK mong muốn, không phải JRE cũ |
| `platform encoding` | Trên Windows thường là `Cp1252`, vì vậy `pom.xml` cần khai báo `UTF-8`, xem phần 01 |

---

## 2.6 Thư mục cài đặt và thư mục người dùng

Maven dùng hai nơi:

```text
C:\tools\apache-maven-3.9.9\        thư mục cài đặt, không sửa
└── conf\settings.xml               cấu hình toàn cục cho mọi người dùng máy

C:\Users\<tên>\.m2\                 thư mục người dùng, tạo tự động lần build đầu
├── repository\                     local repository: mọi thư viện đã tải
├── settings.xml                    cấu hình riêng người dùng, tự tạo khi cần
└── wrapper\                        bản Maven do Maven Wrapper tải về
```

- **Local repository** `~/.m2/repository` có thể lên tới vài GB. Xóa đi thì lần build sau Maven tải lại.
- Cấu hình cá nhân như mirror, mật khẩu kho riêng đặt ở `~/.m2/settings.xml`, **không** sửa file trong thư mục cài đặt. Xem phần 03-repositories.

---

## 2.7 Maven trong IntelliJ IDEA

IntelliJ có sẵn một bản Maven, **bundled Maven**, nên mở được dự án Maven ngay cả khi máy chưa cài Maven.

| Việc | Cách làm |
|---|---|
| Mở dự án | File, Open, chọn thư mục chứa `pom.xml`, chọn **Open as Project** |
| Cửa sổ Maven | View, Tool Windows, **Maven**: xem module, Lifecycle, Plugins, Dependencies |
| Chạy phase | Bấm đúp `package` trong mục Lifecycle |
| Nạp lại sau khi sửa `pom.xml` | Nút **Reload All Maven Projects**, hoặc biểu tượng chữ m nổi lên ở góc |
| Chọn bản Maven | Settings, Build Tools, Maven, mục **Maven home path**: Bundled, Wrapper, hoặc bản tự cài |
| Chọn JDK cho Maven | Settings, Build Tools, Maven, **Runner**, mục JRE |

Lưu ý: IntelliJ có thể dùng bản Maven và JDK **khác** với terminal. Build trong IDE chạy được mà terminal lỗi, hay ngược lại, thường do điểm này. Chọn **Use Maven wrapper** để mọi nơi dùng cùng một bản.

---

## 2.8 Câu hỏi ôn tập

1. Vì sao Maven cần JDK chứ không chỉ JRE?
2. Các bước cài Maven trên Windows là gì? Biến `JAVA_HOME` phải trỏ tới đâu?
3. Sửa biến môi trường xong mà `mvn` vẫn không nhận, nguyên nhân thường gặp là gì?
4. Đọc kết quả `mvn -v`: cần kiểm tra những dòng nào?
5. `~/.m2/repository` chứa gì? Xóa đi thì sao?
6. Vì sao build trong IntelliJ chạy được nhưng `mvn` trong terminal lại lỗi?
