# 3. Kiểm soát chất lượng build

## Mục lục

1. [maven-enforcer-plugin](#31-maven-enforcer-plugin)
2. [Các luật thường dùng](#32-các-luật-thường-dùng)
3. [dependencyConvergence](#33-dependencyconvergence)
4. [dependency:analyze](#34-dependencyanalyze)
5. [Quét lỗ hổng bảo mật](#35-quét-lỗ-hổng-bảo-mật)
6. [Build tái lập được](#36-build-tái-lập-được)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 maven-enforcer-plugin

Enforcer kiểm tra **luật** về môi trường và cấu hình build, làm build **thất bại** nếu vi phạm. Goal `enforce` mặc định gắn vào `validate`, nên lỗi được phát hiện ngay từ đầu.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-enforcer-plugin</artifactId>
    <version>3.5.0</version>
    <executions>
        <execution>
            <id>enforce</id>
            <goals><goal>enforce</goal></goals>
            <configuration>
                <rules>
                    <requireMavenVersion>
                        <version>[3.9.0,)</version>
                    </requireMavenVersion>
                    <requireJavaVersion>
                        <version>[21,)</version>
                    </requireJavaVersion>
                    <requireReleaseDeps/>
                    <dependencyConvergence/>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Kết quả thật khi chạy bằng JDK 17:

```text
[INFO] --- enforcer:3.5.0:enforce (enforce) @ mini ---
[INFO] Rule 0: org.apache.maven.enforcer.rules.version.RequireMavenVersion passed
[INFO] Rule 2: org.apache.maven.enforcer.rules.dependency.RequireReleaseDeps passed
[INFO] Rule 3: org.apache.maven.enforcer.rules.dependency.DependencyConvergence passed
[ERROR] Rule 1: org.apache.maven.enforcer.rules.version.RequireJavaVersion failed with message:
[ERROR] Detected JDK version 17.0.20-1 (JAVA_HOME=...) is not in the allowed range [21,).
```

Thay vì lỗi biên dịch khó hiểu ở giữa chừng, người dùng biết ngay phải cài JDK 21.

---

## 3.2 Các luật thường dùng

| Luật | Kiểm tra |
|---|---|
| `requireMavenVersion` | Phiên bản Maven tối thiểu |
| `requireJavaVersion` | Phiên bản JDK |
| `requireReleaseDeps` | Không có phụ thuộc SNAPSHOT, dùng khi phát hành |
| `requirePluginVersions` | Mọi plugin đều khóa phiên bản |
| `dependencyConvergence` | Mọi đường dẫn tới một thư viện đều cùng phiên bản |
| `banDuplicatePomDependencyVersions` | Không khai báo trùng phụ thuộc |
| `bannedDependencies` | Cấm thư viện cụ thể, ví dụ `commons-logging`, `log4j` 1.x |
| `requireUpperBoundDeps` | Không dùng phiên bản thấp hơn phiên bản mà thư viện khác yêu cầu |

Ví dụ cấm thư viện:

```xml
<bannedDependencies>
    <excludes>
        <exclude>commons-logging:commons-logging</exclude>
        <exclude>log4j:log4j</exclude>
    </excludes>
</bannedDependencies>
```

Đặt enforcer trong parent POM để mọi module, mọi dự án cùng tuân thủ.

---

## 3.3 dependencyConvergence

Phần 02 đã thấy: hai thư viện kéo hai phiên bản khác nhau của cùng một thư viện, Maven **lặng lẽ** chọn một bản theo quy tắc gần nhất. `dependencyConvergence` biến việc lặng lẽ đó thành **lỗi**. Kết quả thật khi `a` kéo `log:1.0`, `b` kéo `log:2.0`:

```text
[ERROR] Rule 0: org.apache.maven.enforcer.rules.dependency.DependencyConvergence failed with message:
[ERROR] Dependency convergence error for demo.lib:log:jar:1.0 paths to dependency are:
[ERROR] +-com.backend:mini:jar:1.0-SNAPSHOT
[ERROR]   +-demo.lib:a:jar:1.0:compile
[ERROR]     +-demo.lib:log:jar:1.0:compile
[ERROR] +-com.backend:mini:jar:1.0-SNAPSHOT
[ERROR]   +-demo.lib:b:jar:1.0:compile
[ERROR]     +-demo.lib:log:jar:2.0:compile
```

Sửa bằng cách chốt phiên bản trong `dependencyManagement`. Luật này khắt khe, dự án Spring Boot lớn thường vi phạm rất nhiều; nhiều đội chọn `requireUpperBoundDeps` nhẹ hơn.

---

## 3.4 dependency:analyze

Tìm phụ thuộc **khai báo mà không dùng** và **dùng mà không khai báo**:

```text
mvn dependency:analyze
```

Kết quả thật sau khi thêm `gson` không dùng:

```text
[WARNING] Used undeclared dependencies found:
[WARNING]    org.junit.jupiter:junit-jupiter-api:jar:5.11.0:test
[WARNING] Unused declared dependencies found:
[WARNING]    org.junit.jupiter:junit-jupiter:jar:5.11.0:test
[WARNING]    com.google.code.gson:gson:jar:2.11.0:compile
```

| Cảnh báo | Nghĩa | Xử lý |
|---|---|---|
| Used undeclared | Code dùng class của thư viện bắc cầu | Khai báo trực tiếp, để không hỏng khi thư viện kia đổi |
| Unused declared | Khai báo mà code không dùng | Xóa, sau khi kiểm tra |

Phải đọc kết quả có suy xét: công cụ phân tích bytecode nên không thấy thư viện dùng qua reflection, runtime hay **aggregator** như `junit-jupiter`, `spring-boot-starter-*`. Ví dụ trên báo `junit-jupiter` không dùng, nhưng nó là gói gộp kéo engine chạy test, xóa đi thì test không chạy.

---

## 3.5 Quét lỗ hổng bảo mật

Thư viện có lỗ hổng đã công bố, gọi là **CVE**, là nguồn tấn công phổ biến, ví dụ Log4Shell năm 2021 trong `log4j-core`.

| Công cụ | Cách dùng |
|---|---|
| OWASP Dependency-Check | `mvn org.owasp:dependency-check-maven:check`, so với cơ sở dữ liệu NVD |
| GitHub Dependabot alerts | Tự quét repository trên GitHub |
| Snyk, Trivy | Quét trong CI, cả Docker image |

Cấu hình cho build thất bại khi có lỗ hổng mức cao:

```xml
<plugin>
    <groupId>org.owasp</groupId>
    <artifactId>dependency-check-maven</artifactId>
    <version>12.1.0</version>
    <configuration>
        <failBuildOnCVSS>7</failBuildOnCVSS>
    </configuration>
</plugin>
```

Lần chạy đầu tải cơ sở dữ liệu lớn và chậm, nên đặt trong profile `ci` hoặc chạy định kỳ thay vì mỗi lần build.

---

## 3.6 Build tái lập được

**Reproducible build**: cùng mã nguồn, build hai lần ra file **giống hệt từng byte**. Giúp kiểm chứng jar trên kho đúng là build từ mã nguồn đã công bố.

Mặc định jar chứa thời điểm build của từng file, nên mỗi lần build ra file khác. Đặt một thời điểm cố định:

```xml
<properties>
    <project.build.outputTimestamp>2026-01-01T00:00:00Z</project.build.outputTimestamp>
</properties>
```

Kết quả thật, mã SHA-1 của jar sau hai lần `mvn clean package`:

```text
Có outputTimestamp:
158a215c9bcecb9f6cbb3262aee44238d55225a8   lần 1
158a215c9bcecb9f6cbb3262aee44238d55225a8   lần 2   giống hệt

Không có:
9e494f1967780bb3bfe0054094659f12dd7ab0c9   lần 1
b2828d7a4b01d7ac27690c680a544b364c008761   lần 2   khác nhau
```

Archetype mới và `maven-release-plugin` tự cập nhật giá trị này khi phát hành.

---

## 3.7 Câu hỏi ôn tập

1. Enforcer làm gì? Gắn vào phase nào? Vì sao điều đó hữu ích?
2. Kể sáu luật enforcer và việc kiểm tra của chúng.
3. `dependencyConvergence` khác cơ chế chọn phiên bản mặc định của Maven thế nào?
4. Đọc kết quả `dependency:analyze` thế nào? Vì sao không được xóa ngay mọi thứ nó báo?
5. CVE là gì? Kể hai công cụ quét lỗ hổng cho dự án Maven.
6. Build tái lập được là gì? Đạt được bằng cấu hình nào?
