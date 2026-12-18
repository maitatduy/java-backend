# 4. Profile Maven và cấu hình Spring

## Mục lục

1. [Thời điểm build và thời điểm chạy](#41-thời-điểm-build-và-thời-điểm-chạy)
2. [Filtering trong Spring Boot](#42-filtering-trong-spring-boot)
3. [Một artifact cho mọi môi trường](#43-một-artifact-cho-mọi-môi-trường)
4. [Khi nào nên dùng profile Maven](#44-khi-nào-nên-dùng-profile-maven)
5. [Không đưa bí mật vào POM](#45-không-đưa-bí-mật-vào-pom)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Thời điểm build và thời điểm chạy

Hai khái niệm "profile" dễ nhầm:

| | Profile Maven | Profile Spring |
|---|---|---|
| Khi nào | **Lúc build** | **Lúc chạy** |
| Bật bằng | `mvn -Pprod` | `--spring.profiles.active=prod`, biến `SPRING_PROFILES_ACTIVE` |
| Thay đổi | Cấu trúc build: plugin, thư viện, giá trị lọc vào file | Bean nào được tạo, file `application-prod.yml` nào được đọc |
| Kết quả | **Artifact khác nhau** | **Cùng artifact**, hành vi khác nhau |

Profile Maven có hiệu lực xong khi build xong. Jar đã đóng gói không còn biết profile Maven nào từng bật.

---

## 4.2 Filtering trong Spring Boot

`spring-boot-starter-parent` cấu hình filtering sẵn, nhưng **khác** Maven thuần:

- Chỉ lọc `application*.properties`, `application*.yml`, `application*.yaml`.
- Chỉ nhận cú pháp **`@...@`**, **không** nhận `${...}`.

Lý do: Spring dùng `${...}` cho placeholder **lúc chạy**, như `${DB_URL}`. Nếu Maven thay luôn lúc build thì placeholder của Spring bị phá.

Kết quả thật với dự án kế thừa `spring-boot-starter-parent` 3.5.0:

```text
src/main/resources/application.properties    target/classes/application.properties
a=${app.env}                           ->    a=${app.env}       Maven không đụng tới
b=@app.env@                            ->    b=dev
c=@project.version@                    ->    c=1.0

src/main/resources/other.txt                 target/classes/other.txt
b=@app.env@                            ->    b=@app.env@        không lọc file khác
```

Ứng dụng điển hình: đưa phiên bản vào Actuator.

```properties
info.app.name=@project.name@
info.app.version=@project.version@
```

---

## 4.3 Một artifact cho mọi môi trường

Cách làm cũ, **không nên**:

```text
mvn package -Pdev    ->  app.jar chứa url database dev
mvn package -Pprod   ->  app.jar chứa url database prod
```

Vấn đề:

- Jar đã test trên staging **không phải** jar chạy trên production: hai lần build khác nhau.
- Đổi cấu hình phải build lại.
- Bí mật của production nằm trong jar.

Cách làm đúng, theo nguyên tắc **Twelve-Factor App**: build **một lần**, cấu hình đưa vào **lúc chạy**:

```text
mvn package                                    một app.jar duy nhất

java -jar app.jar --spring.profiles.active=dev
SPRING_PROFILES_ACTIVE=prod DB_URL=jdbc:... java -jar app.jar
```

```yaml
# application.yml
spring:
  datasource:
    url: ${DB_URL:jdbc:h2:mem:dev}
```

Jar đi qua dev, staging, production **không đổi**, chỉ biến môi trường thay đổi.

---

## 4.4 Khi nào nên dùng profile Maven

Profile Maven vẫn hữu ích cho những thứ thuộc về **quá trình build**, không phải cấu hình ứng dụng:

| Profile | Làm gì |
|---|---|
| `ci` | Bật JaCoCo `check`, Checkstyle, SpotBugs, báo cáo cho CI |
| `release` | Ký GPG, jar mã nguồn, javadoc, đẩy lên Maven Central |
| `it` | Bật failsafe chạy test tích hợp chậm |
| `native` | Build native image bằng GraalVM |
| `fast` | Bỏ test và kiểm tra, cho build thử nhanh |
| Theo hệ điều hành | Gọi đúng lệnh `npm`, `docker` của từng hệ điều hành |

Nguyên tắc: nếu thứ cần đổi là **cách build** thì dùng profile Maven. Nếu là **cách chạy** thì dùng cấu hình Spring.

---

## 4.5 Không đưa bí mật vào POM

`pom.xml` được commit, và POM còn được **đẩy lên kho** cùng artifact khi `deploy`. Mật khẩu ghi trong `properties` hay profile sẽ lộ cho mọi người đọc được kho.

| Bí mật | Đặt ở |
|---|---|
| Mật khẩu kho Maven | `~/.m2/settings.xml`, thẻ `servers`, có thể mã hóa |
| Mật khẩu database của ứng dụng | Biến môi trường lúc chạy, Vault, Kubernetes Secret |
| Token trong CI | Secret của hệ thống CI, truyền qua `${env.X}` |

Cũng không lọc bí mật vào `application.properties`: file đó nằm trong jar, ai có jar đều đọc được.

---

## 4.6 Câu hỏi ôn tập

1. Profile Maven khác profile Spring thế nào?
2. Spring Boot parent cấu hình filtering khác Maven thuần ở hai điểm nào? Vì sao?
3. `a=${app.env}` trong `application.properties` của dự án Spring Boot sau khi build còn nguyên hay bị thay?
4. Vì sao không nên build mỗi môi trường một jar? Cách đúng là gì?
5. Kể năm profile Maven thường gặp và việc của chúng.
6. Mật khẩu kho Maven, mật khẩu database, token CI nên đặt ở đâu?
