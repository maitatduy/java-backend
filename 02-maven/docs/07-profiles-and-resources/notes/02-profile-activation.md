# 2. Kích hoạt profile

## Mục lục

1. [Các cách kích hoạt](#21-các-cách-kích-hoạt)
2. [activeByDefault và cái bẫy](#22-activebydefault-và-cái-bẫy)
3. [Theo property](#23-theo-property)
4. [Theo biến môi trường](#24-theo-biến-môi-trường)
5. [Theo JDK và hệ điều hành](#25-theo-jdk-và-hệ-điều-hành)
6. [Theo sự tồn tại của file](#26-theo-sự-tồn-tại-của-file)
7. [activeProfiles trong settings.xml](#27-activeprofiles-trong-settingsxml)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Các cách kích hoạt

| Cách | Khai báo | Ví dụ |
|---|---|---|
| Dòng lệnh | `-Pid` | `mvn package -Pprod` |
| Mặc định | `activeByDefault` | Profile `dev` bật khi không chỉ định gì |
| Property | `property` | `-Dfast` bật profile `fast` |
| Biến môi trường | `property` với tên `env.X` | CI đặt biến `CI` |
| JDK | `jdk` | Cấu hình riêng cho Java 21 |
| Hệ điều hành | `os` | Lệnh riêng cho Windows |
| File | `file` | Bật khi có hoặc thiếu một file |
| `settings.xml` | `activeProfiles` | Luôn bật trên máy này |

Trong một thẻ `activation` có nhiều điều kiện, từ Maven 3.2.2 trở đi profile chỉ bật khi **mọi** điều kiện đều thỏa.

---

## 2.2 activeByDefault và cái bẫy

```xml
<profile>
    <id>dev</id>
    <activation>
        <activeByDefault>true</activeByDefault>
    </activation>
    <properties>
        <app.env>dev</app.env>
    </properties>
</profile>
```

Ý định: `dev` bật khi không chỉ định profile nào. Nhưng quy tắc thật là: `activeByDefault` bị **tắt** khi **bất kỳ** profile nào khác trong cùng POM được bật, **kể cả profile tự kích hoạt** theo JDK, hệ điều hành, file.

Kết quả thật trên dự án có `dev` mặc định cùng ba profile tự kích hoạt `jdk17`, `win`, `nolocal`:

```text
mvn help:active-profiles
 - jdk17 (source: com.backend:prof:1.0)
 - win (source: com.backend:prof:1.0)
 - nolocal (source: com.backend:prof:1.0)

app.properties:   env=none
```

`dev` **không** được bật, `app.env` giữ giá trị `none` của POM chính. Bỏ ba profile tự kích hoạt đi thì `dev` mới bật và `env=dev`.

Cách an toàn hơn:

- Đặt giá trị mặc định ngay trong `properties` của POM chính, profile chỉ dùng để **ghi đè**.
- Hoặc kích hoạt bằng **property vắng mặt**, xem mục 2.3.

---

## 2.3 Theo property

```xml
<!-- bật khi có -Dfast, bất kể giá trị -->
<activation>
    <property>
        <name>fast</name>
    </property>
</activation>

<!-- bật khi -Denv=prod -->
<activation>
    <property>
        <name>env</name>
        <value>prod</value>
    </property>
</activation>

<!-- bật khi KHÔNG có -Dfast -->
<activation>
    <property>
        <name>!fast</name>
    </property>
</activation>
```

Kết quả thật của `-Dfast`:

```text
mvn help:active-profiles -Dfast
 - fast (source: com.backend:prof:1.0)
```

Cách thứ ba là thay thế tốt cho `activeByDefault`: profile bật khi không ai yêu cầu chế độ khác, và không bị profile tự kích hoạt khác tắt mất.

Property ở đây là **system property** từ `-D`. Property khai báo trong `properties` của POM **không** kích hoạt được profile.

---

## 2.4 Theo biến môi trường

Biến môi trường được tham chiếu bằng tiền tố `env.`:

```xml
<profile>
    <id>ci</id>
    <activation>
        <property>
            <name>env.CI</name>
        </property>
    </activation>
    <properties>
        <ci.on>yes</ci.on>
    </properties>
</profile>
```

GitHub Actions, GitLab CI đều tự đặt biến `CI` là `true`. Kết quả thật khi đặt biến:

```text
CI=true mvn help:active-profiles
 - ci (source: com.backend:prof:1.0)
```

Profile `ci` tự bật trong CI mà không cần sửa script.

---

## 2.5 Theo JDK và hệ điều hành

```xml
<!-- JDK 17 trở lên -->
<activation>
    <jdk>[17,)</jdk>
</activation>

<!-- đúng dòng JDK 21 -->
<activation>
    <jdk>21</jdk>
</activation>

<!-- Windows -->
<activation>
    <os>
        <family>windows</family>
    </os>
</activation>
```

| Thẻ `os` | Giá trị |
|---|---|
| `family` | `windows`, `unix`, `mac` |
| `name` | Tên đầy đủ, ví dụ `Windows 10` |
| `arch` | `amd64`, `aarch64` |

Dùng khi plugin gọi công cụ bên ngoài, ví dụ `npm.cmd` trên Windows và `npm` trên Linux.

---

## 2.6 Theo sự tồn tại của file

```xml
<!-- bật khi có file -->
<activation>
    <file>
        <exists>${basedir}/local.properties</exists>
    </file>
</activation>

<!-- bật khi thiếu file -->
<activation>
    <file>
        <missing>local.properties</missing>
    </file>
</activation>
```

Kết quả thật: khi chưa có `local.properties`, profile `nolocal` bật. Tạo file xong, `nolocal` biến mất khỏi `help:active-profiles`.

Ví dụ thực tế: bật profile chạy Testcontainers chỉ khi có file `/var/run/docker.sock`.

---

## 2.7 activeProfiles trong settings.xml

```xml
<settings>
    <profiles>
        <profile>
            <id>company</id>
            <repositories>
                <repository>
                    <id>nexus</id>
                    <url>https://nexus.company.com/repository/maven-public/</url>
                </repository>
            </repositories>
        </profile>
    </profiles>

    <activeProfiles>
        <activeProfile>company</activeProfile>
    </activeProfiles>
</settings>
```

`activeProfiles` bật profile cho **mọi** lần build trên máy. Có thể bật cả profile khai báo trong POM, ví dụ ép mọi dự án trên máy CI bật profile `ci`.

Thứ tự ưu tiên khi cùng property được nhiều nguồn đặt: `-D` trên dòng lệnh thắng profile, profile thắng `properties` của POM chính.

---

## 2.8 Câu hỏi ôn tập

1. Kể tám cách kích hoạt profile.
2. `activeByDefault` bị tắt khi nào? Mô tả cái bẫy với profile tự kích hoạt.
3. Hai cách thay thế an toàn cho `activeByDefault` là gì?
4. Kích hoạt profile khi có, khi bằng một giá trị, khi không có property viết thế nào?
5. Property trong `properties` của POM có kích hoạt được profile không?
6. Tự bật profile trong CI mà không sửa script bằng cách nào?
7. Viết `activation` theo JDK từ 17 trở lên, theo Windows, theo file thiếu.
8. `activeProfiles` trong `settings.xml` dùng để làm gì?
