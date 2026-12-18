# 1. Profile

## Mục lục

1. [Profile là gì](#11-profile-là-gì)
2. [Khai báo profile](#12-khai-báo-profile)
3. [Bật và tắt profile bằng -P](#13-bật-và-tắt-profile-bằng--p)
4. [Những gì đặt được trong profile](#14-những-gì-đặt-được-trong-profile)
5. [Xem profile đang bật](#15-xem-profile-đang-bật)
6. [Ba nơi khai báo profile](#16-ba-nơi-khai-báo-profile)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Profile là gì

**Profile** là một khối cấu hình **chỉ có hiệu lực khi được bật**. Khi bật, nội dung của nó được **gộp** vào POM.

Dùng khi cùng một dự án cần build khác nhau tùy hoàn cảnh:

| Hoàn cảnh | Khác biệt |
|---|---|
| Máy cá nhân và CI | CI bật thêm kiểm tra chất lượng, báo cáo độ phủ |
| Có và không có Docker | Chỉ chạy test tích hợp dùng Testcontainers khi có Docker |
| Build thường và phát hành | Phát hành thêm ký GPG, jar mã nguồn, javadoc |
| Windows và Linux | Lệnh gọi công cụ bên ngoài khác nhau |
| Build nhanh | Bỏ test, bỏ kiểm tra |

---

## 1.2 Khai báo profile

```xml
<properties>
    <app.env>none</app.env>
</properties>

<profiles>
    <profile>
        <id>prod</id>
        <properties>
            <app.env>prod</app.env>
            <db.url>jdbc:postgresql://db/prod</db.url>
        </properties>
    </profile>
    <profile>
        <id>fast</id>
        <properties>
            <skipTests>true</skipTests>
        </properties>
    </profile>
</profiles>
```

- `id` là tên dùng để bật profile, duy nhất trong POM.
- Giá trị trong profile **ghi đè** giá trị cùng tên ở POM chính khi profile được bật.

---

## 1.3 Bật và tắt profile bằng -P

```text
mvn package -Pprod                bật prod
mvn package -Pprod,fast           bật nhiều profile
mvn package -P '!jdk17'           tắt profile jdk17, kể cả khi nó tự kích hoạt
mvn package -P prod,'!jdk17'      bật và tắt cùng lúc
```

Trên Bash phải đặt `!` trong nháy đơn, nếu không shell hiểu `!` là lệnh lịch sử.

Gõ sai tên profile, Maven chỉ **cảnh báo** và build tiếp, kết quả thật:

```text
[WARNING] The requested profile "prodd" could not be activated because it does not exist.
```

Vì chỉ là cảnh báo, script CI gõ sai tên profile có thể build ra sản phẩm sai mà vẫn `BUILD SUCCESS`. Đọc kỹ log, hoặc dùng `help:active-profiles` để kiểm tra.

---

## 1.4 Những gì đặt được trong profile

Profile chứa được gần như mọi phần của POM:

| Phần | Ví dụ dùng |
|---|---|
| `properties` | Đổi giá trị biến theo môi trường |
| `dependencies` | Thêm driver database chỉ cho một môi trường |
| `dependencyManagement` | Hiếm dùng |
| `build`: `plugins`, `pluginManagement`, `resources`, `filters` | Bật plugin JaCoCo, ký GPG, đổi thư mục resources |
| `modules` | Chỉ build module chậm khi bật profile `all` |
| `repositories`, `pluginRepositories` | Kho riêng cho một hoàn cảnh |
| `distributionManagement` | Đẩy lên kho khác khi phát hành |
| `reporting` | Báo cáo cho site |

**Không** đặt được: `groupId`, `artifactId`, `version`, `packaging`, `parent`. Tọa độ dự án không được thay đổi theo profile.

Ví dụ thêm plugin chỉ khi phát hành:

```xml
<profile>
    <id>release</id>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-gpg-plugin</artifactId>
                <version>3.2.7</version>
                <executions>
                    <execution>
                        <phase>verify</phase>
                        <goals><goal>sign</goal></goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</profile>
```

---

## 1.5 Xem profile đang bật

```text
mvn help:active-profiles
mvn help:active-profiles -Pprod
```

Kết quả thật với `-Pprod` trên dự án thử:

```text
The following profiles are active:

 - prod (source: com.backend:prof:1.0)
 - jdk17 (source: com.backend:prof:1.0)
 - win (source: com.backend:prof:1.0)
 - nolocal (source: com.backend:prof:1.0)
```

`source` cho biết profile được khai báo ở đâu: POM nào, hay `settings.xml`.

Xem POM sau khi gộp các profile đang bật:

```text
mvn help:effective-pom -Pprod
```

Kiểm tra một giá trị cụ thể:

```text
mvn help:evaluate -Dexpression=app.env -q -DforceStdout -Pprod
```

---

## 1.6 Ba nơi khai báo profile

| Nơi | Phạm vi | Dùng cho |
|---|---|---|
| `pom.xml` | Dự án, commit cùng mã nguồn | Mọi thứ liên quan tới build dự án |
| `~/.m2/settings.xml` | Mọi dự án trên máy, một người | Kho riêng, mật khẩu, giá trị cá nhân |
| `${maven.home}/conf/settings.xml` | Mọi người dùng trên máy | Cấu hình chung của máy CI |

Profile trong `settings.xml` chỉ chứa được `properties`, `repositories`, `pluginRepositories` và `activation`. Không thêm được plugin hay dependency.

Profile trong POM con **không** kế thừa như các phần khác: thẻ `profiles` của parent không được chép sang con. Nhưng nếu profile được bật khi build parent, hiệu lực của nó, ví dụ property hay plugin, vẫn đi vào POM đã gộp mà con kế thừa.

---

## 1.7 Câu hỏi ôn tập

1. Profile là gì? Kể năm hoàn cảnh nên dùng profile.
2. Bật hai profile, tắt một profile tự kích hoạt bằng cú pháp nào?
3. Gõ sai tên profile thì Maven báo gì? Vì sao điều này nguy hiểm trong CI?
4. Profile chứa được những phần nào của POM? Phần nào không?
5. Xem danh sách profile đang bật và giá trị một property bằng lệnh nào?
6. Profile khai báo được ở những nơi nào? Profile trong `settings.xml` bị giới hạn gì?
