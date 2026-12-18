# 2. Kế thừa và cấu hình dùng chung

## Mục lục

1. [Những gì được kế thừa](#21-những-gì-được-kế-thừa)
2. [dependencies ở parent](#22-dependencies-ở-parent)
3. [dependencyManagement ở parent](#23-dependencymanagement-ở-parent)
4. [plugins và pluginManagement ở parent](#24-plugins-và-pluginmanagement-ở-parent)
5. [Phụ thuộc giữa các module](#25-phụ-thuộc-giữa-các-module)
6. [Một phiên bản cho cả dự án: revision](#26-một-phiên-bản-cho-cả-dự-án-revision)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Những gì được kế thừa

| Được kế thừa | Không được kế thừa |
|---|---|
| `groupId`, `version` | `artifactId` |
| `properties` | `name` |
| `dependencies`, `dependencyManagement` | `prerequisites` |
| `build`: `plugins`, `pluginManagement`, `resources` | `profiles`, nhưng hiệu lực của profile đang bật ở parent vẫn áp dụng |
| `repositories`, `distributionManagement` | |
| `developers`, `licenses`, `url`, `scm` | |

Xem POM sau khi gộp kế thừa: `mvn help:effective-pom -pl shop-api`.

---

## 2.2 dependencies ở parent

Thư viện khai báo trong `dependencies` của parent được **mọi** module con nhận:

```xml
<!-- parent -->
<dependencies>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

Chỉ nên làm vậy với thư viện **thật sự** mọi module đều cần: JUnit, AssertJ, Lombok. Đặt thư viện như `spring-boot-starter-web` ở đây thì cả module `shop-common` cũng kéo theo Tomcat, phá vỡ ranh giới giữa các module.

---

## 2.3 dependencyManagement ở parent

Cách **đúng** để dùng chung phiên bản: khai báo phiên bản ở parent, module nào cần thì tự khai báo, không ghi phiên bản.

```xml
<!-- parent -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
            <version>3.14.0</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

```xml
<!-- shop-api -->
<dependencies>
    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-lang3</artifactId>
    </dependency>
</dependencies>
```

Kết quả thật: `shop-api` có `commons-lang3:3.14.0`, còn `shop-common` không khai báo nên không có:

```text
shop-api:     +- org.apache.commons:commons-lang3:jar:3.14.0:compile
shop-common:  com.shop:shop-common:jar:1.0.0-SNAPSHOT        không có phụ thuộc nào
```

Import BOM, ví dụ `spring-boot-dependencies`, cũng đặt trong `dependencyManagement` của parent.

---

## 2.4 plugins và pluginManagement ở parent

Plugin trong `build`, `plugins` của parent **chạy ở mọi module**, kể cả parent. Kết quả thật với một execution `antrun` có id `hi` gắn vào `validate`:

```text
[INFO] Building shop-parent 1.0.0-SNAPSHOT                                [1/3]
[INFO] --- antrun:3.1.0:run (hi) @ shop-parent ---
[INFO] Building shop-common 1.0.0-SNAPSHOT                                [2/3]
[INFO] --- antrun:3.1.0:run (hi) @ shop-common ---
[INFO] Building shop-api 1.0.0-SNAPSHOT                                   [3/3]
[INFO] --- antrun:3.1.0:run (hi) @ shop-api ---
```

Thêm `<inherited>false</inherited>` vào plugin thì chỉ parent chạy, module con không kế thừa:

```text
[INFO] --- antrun:3.1.0:run (hi) @ shop-parent ---
[INFO] Building shop-common 1.0.0-SNAPSHOT                                [2/3]
[INFO] Building shop-api 1.0.0-SNAPSHOT                                   [3/3]
```

Quy tắc chọn:

| Đặt ở | Khi nào | Ví dụ |
|---|---|---|
| `plugins` của parent | Mọi module cần | compiler, surefire, enforcer, JaCoCo |
| `pluginManagement` của parent | Chỉ vài module cần | `spring-boot-maven-plugin`, failsafe, shade |
| `plugins` của module | Riêng module đó | Sinh code OpenAPI chỉ cho module API |

---

## 2.5 Phụ thuộc giữa các module

Module này dùng class của module khác bằng cách khai báo như một thư viện bình thường:

```xml
<!-- shop-api/pom.xml -->
<dependency>
    <groupId>com.shop</groupId>
    <artifactId>shop-common</artifactId>
    <version>${project.version}</version>
</dependency>
```

- `${project.version}`: luôn trùng phiên bản dự án, không phải sửa khi nâng phiên bản.
- Hoặc đặt phiên bản module trong `dependencyManagement` của parent, module con bỏ trống `version`.

Khi build trong reactor, Maven lấy `shop-common` từ **`target/classes`** của module vừa build, không từ `~/.m2`. Ngoài reactor, ví dụ `cd shop-api` rồi `mvn compile`, Maven phải tìm `shop-common` trong `~/.m2` và báo lỗi nếu chưa `install`:

```text
[ERROR] Failed to execute goal on project shop-api: Could not resolve dependencies for project com.shop:shop-api:jar:1.0.0-SNAPSHOT
```

---

## 2.6 Một phiên bản cho cả dự án: revision

Mỗi module con lặp lại phiên bản trong thẻ `parent`. Nâng phiên bản phải sửa mọi file. Có hai cách giải quyết:

**Cách 1**: `versions-maven-plugin` sửa đồng loạt:

```text
mvn versions:set -DnewVersion=1.1.0-SNAPSHOT
mvn versions:commit
```

**Cách 2**: CI-friendly version với property `revision`:

```xml
<!-- parent -->
<version>${revision}</version>
<properties>
    <revision>1.0.0-SNAPSHOT</revision>
</properties>

<!-- module con -->
<parent>
    <groupId>com.shop</groupId>
    <artifactId>shop-parent</artifactId>
    <version>${revision}</version>
</parent>
```

Đổi phiên bản từ dòng lệnh, kết quả thật:

```text
mvn validate -Drevision=2.0.0
[INFO] Building shop-parent 2.0.0                                         [1/3]
[INFO] Building shop-common 2.0.0                                         [2/3]
[INFO] Building shop-api 2.0.0                                            [3/3]
```

Chỉ được dùng ba property đặc biệt: `revision`, `sha1`, `changelist`.

Bẫy quan trọng: POM được `install` hoặc `deploy` vẫn chứa nguyên `<version>${revision}</version>`, đã kiểm chứng trong `~/.m2`. Dự án khác dùng artifact này sẽ không phân giải được parent. Phải thêm `flatten-maven-plugin` để thay `${revision}` bằng giá trị thật trước khi cài:

```xml
<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>flatten-maven-plugin</artifactId>
    <version>1.6.0</version>
    <configuration>
        <flattenMode>resolveCiFriendliesOnly</flattenMode>
        <updatePomFile>true</updatePomFile>
    </configuration>
    <executions>
        <execution>
            <id>flatten</id>
            <phase>process-resources</phase>
            <goals><goal>flatten</goal></goals>
        </execution>
        <execution>
            <id>flatten-clean</id>
            <phase>clean</phase>
            <goals><goal>clean</goal></goals>
        </execution>
    </executions>
</plugin>
```

---

## 2.7 Câu hỏi ôn tập

1. Kể những phần được và không được kế thừa từ parent.
2. Vì sao không nên đặt `spring-boot-starter-web` trong `dependencies` của parent?
3. `dependencyManagement` ở parent giúp gì? Module không khai báo có nhận thư viện không?
4. Plugin trong `plugins` của parent chạy ở những module nào? Tắt kế thừa bằng gì?
5. Khi nào đặt plugin ở `plugins`, khi nào ở `pluginManagement`?
6. Khai báo phụ thuộc giữa hai module thế nào? Vì sao `cd shop-api` rồi build có thể lỗi?
7. `${revision}` là gì? Vì sao cần `flatten-maven-plugin`?
