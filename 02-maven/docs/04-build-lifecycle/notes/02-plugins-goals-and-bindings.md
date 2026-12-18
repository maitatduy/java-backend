# 2. Plugin, goal và binding

## Mục lục

1. [Plugin và goal](#21-plugin-và-goal)
2. [Tên đầy đủ và prefix](#22-tên-đầy-đủ-và-prefix)
3. [Gọi goal trực tiếp](#23-gọi-goal-trực-tiếp)
4. [Phase và goal khác nhau thế nào](#24-phase-và-goal-khác-nhau-thế-nào)
5. [Binding mặc định theo packaging](#25-binding-mặc-định-theo-packaging)
6. [Xem binding bằng help](#26-xem-binding-bằng-help)
7. [Plugin core và plugin bên ngoài](#27-plugin-core-và-plugin-bên-ngoài)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Plugin và goal

Maven tự nó gần như không làm gì. Mọi việc do **plugin** làm. Mỗi plugin có một hoặc nhiều **goal**, mỗi goal là một việc cụ thể:

| Plugin | Goal | Làm gì |
|---|---|---|
| `maven-compiler-plugin` | `compile`, `testCompile` | Biên dịch code chính, code test |
| `maven-resources-plugin` | `resources`, `testResources` | Chép và lọc resources |
| `maven-surefire-plugin` | `test` | Chạy unit test |
| `maven-jar-plugin` | `jar` | Đóng gói jar |
| `maven-install-plugin` | `install`, `install-file` | Cài vào local repository |
| `maven-dependency-plugin` | `tree`, `analyze`, `go-offline`, ... | Thao tác với phụ thuộc |
| `maven-help-plugin` | `effective-pom`, `describe`, `evaluate` | Xem thông tin |

Plugin cũng là artifact có tọa độ GAV, được tải từ kho như thư viện, lưu ở `~/.m2/repository/org/apache/maven/plugins/`.

---

## 2.2 Tên đầy đủ và prefix

Gọi một goal có ba cách viết:

```text
mvn org.apache.maven.plugins:maven-dependency-plugin:3.7.0:tree     đầy đủ, có phiên bản
mvn org.apache.maven.plugins:maven-dependency-plugin:tree           bỏ phiên bản
mvn dependency:tree                                                 dùng prefix
```

**Prefix** là tên ngắn: plugin tên `maven-xxx-plugin` hoặc `xxx-maven-plugin` có prefix là `xxx`.

| artifactId | Prefix |
|---|---|
| `maven-dependency-plugin` | `dependency` |
| `maven-compiler-plugin` | `compiler` |
| `versions-maven-plugin` | `versions` |
| `spring-boot-maven-plugin` | `spring-boot` |
| `exec-maven-plugin` | `exec` |

Prefix tự hoạt động với plugin có `groupId` là `org.apache.maven.plugins` hoặc `org.codehaus.mojo`, và với plugin đã khai báo trong `pom.xml`. Plugin khác phải gọi bằng tên đầy đủ, ví dụ `mvn org.owasp:dependency-check-maven:check`.

Định dạng `plugin:version:goal` trong log chính là prefix:

```text
--- compiler:3.13.0:compile (default-compile) @ mini ---
```

---

## 2.3 Gọi goal trực tiếp

Gọi goal thì **chỉ** goal đó chạy, không chạy các phase trước:

```text
mvn compiler:compile
[INFO] --- compiler:3.13.0:compile (default-cli) @ mini ---
[INFO] BUILD SUCCESS
```

Không có `resources` trước nó. Nếu resources chưa được chép, chương trình chạy có thể thiếu file cấu hình.

Goal hay được gọi trực tiếp vì chúng **không thuộc** vòng đời build:

```text
mvn dependency:tree
mvn help:effective-pom
mvn versions:display-dependency-updates
mvn spring-boot:run
mvn exec:java -Dexec.mainClass=com.backend.App
```

Một số goal tự yêu cầu chạy phase trước. Ví dụ `spring-boot:run` tự chạy tới `test-compile` trước khi khởi động ứng dụng.

---

## 2.4 Phase và goal khác nhau thế nào

| | Phase | Goal |
|---|---|---|
| Là gì | Tên một bước trong vòng đời | Một việc cụ thể của plugin |
| Ví dụ | `compile`, `test`, `package` | `compiler:compile`, `surefire:test` |
| Gọi thì | Chạy mọi phase trước nó và mọi goal gắn vào chúng | Chỉ chạy goal đó |
| Cú pháp | Một từ | `prefix:goal` |

Liên hệ: **goal được gắn vào phase**, gọi là **binding**. Phase giống cái móc treo, goal là thứ được treo lên.

```text
phase:   process-resources    compile               test              package
goal:    resources:resources  compiler:compile      surefire:test     jar:jar
```

---

## 2.5 Binding mặc định theo packaging

`packaging` quyết định goal nào được gắn sẵn vào phase nào:

| Phase | `jar` | `war` | `pom` |
|---|---|---|---|
| `process-resources` | `resources:resources` | `resources:resources` | |
| `compile` | `compiler:compile` | `compiler:compile` | |
| `process-test-resources` | `resources:testResources` | `resources:testResources` | |
| `test-compile` | `compiler:testCompile` | `compiler:testCompile` | |
| `test` | `surefire:test` | `surefire:test` | |
| `package` | **`jar:jar`** | **`war:war`** | |
| `install` | `install:install` | `install:install` | `install:install` |
| `deploy` | `deploy:deploy` | `deploy:deploy` | `deploy:deploy` |

Lifecycle `clean` luôn gắn `clean:clean` vào phase `clean`.

Với `packaging` là `pom`, chỉ có `install` và `deploy`, đúng như kết quả chạy thử trên một parent POM. Không biên dịch, không test.

---

## 2.6 Xem binding bằng help

```text
mvn help:describe -Dcmd=package
```

In ra mọi phase tới `package` và goal gắn vào từng phase, theo đúng `packaging` của dự án và phiên bản plugin thật.

Xem chi tiết một plugin:

```text
mvn help:describe -Dplugin=surefire
mvn help:describe -Dplugin=surefire -Dgoal=test -Ddetail
```

Kết quả gồm mọi tham số của goal, giá trị mặc định và **user property** tương ứng, ví dụ tham số `skipTests` có user property `skipTests`.

---

## 2.7 Plugin core và plugin bên ngoài

| Nhóm | `groupId` | Ví dụ |
|---|---|---|
| Apache Maven, core | `org.apache.maven.plugins` | compiler, surefire, failsafe, jar, war, install, deploy, clean, resources, site |
| Apache Maven, công cụ | `org.apache.maven.plugins` | dependency, help, enforcer, shade, assembly, release, javadoc, source |
| MojoHaus | `org.codehaus.mojo` | exec, versions, build-helper, flatten |
| Bên thứ ba | Riêng | `spring-boot-maven-plugin`, `jacoco-maven-plugin`, `dependency-check-maven`, `jib-maven-plugin` |

Goal của plugin còn được gọi là **Mojo**, Maven plain Old Java Object. Đây là lý do tên `codehaus.mojo` và từ "mojo" xuất hiện trong thông báo lỗi như `MojoExecutionException`.

Cách dùng và cấu hình các plugin quan trọng học ở phần 05-plugins.

---

## 2.8 Câu hỏi ôn tập

1. Plugin và goal là gì? Kể năm plugin và goal của chúng.
2. Ba cách viết khi gọi một goal là gì? Prefix được suy ra thế nào?
3. Gọi `mvn compiler:compile` khác gọi `mvn compile` thế nào?
4. Binding là gì? Vẽ binding của phase `compile`, `test`, `package` với `packaging` là `jar`.
5. `packaging` là `war` và `pom` thay đổi binding thế nào?
6. Xem binding thật của dự án bằng lệnh nào?
7. Mojo là gì?
