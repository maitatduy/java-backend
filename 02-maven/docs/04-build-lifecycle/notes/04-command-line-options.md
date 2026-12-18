# 4. Tham số dòng lệnh

## Mục lục

1. [Kết hợp phase và goal](#41-kết-hợp-phase-và-goal)
2. [Bỏ qua test](#42-bỏ-qua-test)
3. [Chạy một phần test](#43-chạy-một-phần-test)
4. [Tham số log và chẩn đoán](#44-tham-số-log-và-chẩn-đoán)
5. [Tham số tốc độ](#45-tham-số-tốc-độ)
6. [Tham số khi build thất bại](#46-tham-số-khi-build-thất-bại)
7. [Lệnh dùng hằng ngày và trong CI](#47-lệnh-dùng-hằng-ngày-và-trong-ci)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Kết hợp phase và goal

Một lệnh có thể chứa nhiều phase và goal, chạy **từ trái sang phải**:

```text
mvn clean package
mvn clean verify dependency:tree
mvn clean test-compile
```

Kết quả thật của `mvn clean test-compile`:

```text
[INFO] --- clean:3.2.0:clean (default-clean) @ mini ---
[INFO] --- resources:3.3.1:resources (default-resources) @ mini ---
[INFO] --- compiler:3.13.0:compile (default-compile) @ mini ---
[INFO] --- resources:3.3.1:testResources (default-testResources) @ mini ---
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ mini ---
```

Không cần gõ phase trùng lặp: `mvn compile test package` chạy y như `mvn package`, chỉ dài hơn.

---

## 4.2 Bỏ qua test

| Tham số | Biên dịch test | Chạy test |
|---|---|---|
| `-DskipTests` | **Có** | Không |
| `-Dmaven.test.skip=true` | **Không** | Không |

Kết quả thật:

```text
mvn package -DskipTests
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ mini ---
[INFO] Tests are skipped.

mvn package -Dmaven.test.skip=true
[INFO] Not compiling test sources
[INFO] Tests are skipped.
```

Khác biệt quan trọng: `maven.test.skip` không biên dịch test, nên module khác cần `test-jar` của module này sẽ lỗi. `-DskipTests` an toàn hơn.

Lưu ý: bỏ qua test chỉ nên dùng khi build nhanh để thử. **Không** đưa vào CI hay script phát hành. Test hỏng thì sửa test, không tắt test.

---

## 4.3 Chạy một phần test

```text
mvn test -Dtest=OrderServiceTest
mvn test -Dtest=OrderServiceTest#placeOrder
mvn test -Dtest='Order*Test'
mvn test -Dtest='OrderServiceTest#place*'
mvn test -Dtest=OrderServiceTest -Dsurefire.failIfNoSpecifiedTests=false
```

Tham số cuối cần trong multi-module: module không có test tên đó sẽ không báo lỗi.

Test hỏng thì build dừng và in tóm tắt:

```text
[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0
[ERROR] Failures:
[ERROR]   FailTest.bad:3 expected: <3> but was: <2>
[INFO] BUILD FAILURE
```

| Loại | Nghĩa |
|---|---|
| `Failures` | Assertion sai: kết quả không như mong đợi |
| `Errors` | Test ném exception ngoài dự kiến |
| `Skipped` | Test bị `@Disabled` hoặc điều kiện không thỏa |

Chi tiết đầy đủ trong `target/surefire-reports/`.

---

## 4.4 Tham số log và chẩn đoán

| Tham số | Tác dụng |
|---|---|
| `-q`, `--quiet` | Chỉ in lỗi |
| `-e`, `--errors` | In stack trace đầy đủ khi lỗi |
| `-X`, `--debug` | In log debug: classpath, cấu hình plugin, tải từ đâu. Rất dài |
| `-B`, `--batch-mode` | Không hỏi tương tác, không màu, không thanh tiến trình |
| `-ntp`, `--no-transfer-progress` | Ẩn log `Downloading`, `Downloaded` |
| `-l build.log` | Ghi log ra file |
| `-v`, `--version` | Phiên bản Maven và Java |

Mẹo chẩn đoán:

```text
mvn -X compile > debug.log 2>&1
```

Rồi tìm trong `debug.log` các từ khóa `classpathElements`, `-source`, `Using`, hoặc tên thư viện nghi ngờ.

---

## 4.5 Tham số tốc độ

| Tham số | Tác dụng |
|---|---|
| `-o`, `--offline` | Không lên mạng |
| `-T 4` | Build song song 4 luồng, có ích với multi-module |
| `-T 1C` | Một luồng mỗi lõi CPU |
| `-pl api` | Chỉ build module `api`, xem phần 06 |
| `-am` | Build thêm các module mà module đã chọn phụ thuộc |
| `-DskipTests` | Bỏ chạy test |

`-T` chỉ nhanh hơn khi các module độc lập với nhau. Với dự án một module gần như không có tác dụng.

**Maven Daemon**, `mvnd`, là bản Maven giữ JVM chạy nền giữa các lần build, nhanh hơn đáng kể khi build liên tục trên máy cá nhân. Dùng `mvnd` thay `mvn`, cùng tham số.

---

## 4.6 Tham số khi build thất bại

Mặc định Maven dừng ngay ở lỗi đầu tiên, gọi là **fail fast**.

| Tham số | Tác dụng |
|---|---|
| `-ff`, `--fail-fast` | Dừng ngay. **Mặc định** |
| `-fae`, `--fail-at-end` | Build tiếp các module không phụ thuộc module lỗi, báo lỗi ở cuối |
| `-fn`, `--fail-never` | Không bao giờ báo thất bại. Tránh dùng |
| `-rf :shop-api` | Tiếp tục build từ module `shop-api`, bỏ qua các module trước đã thành công |
| `-U` | Kiểm tra lại SNAPSHOT và lỗi tải đã cache |

Khi build multi-module thất bại, Maven gợi ý sẵn lệnh tiếp tục:

```text
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :shop-api
```

---

## 4.7 Lệnh dùng hằng ngày và trong CI

| Tình huống | Lệnh |
|---|---|
| Đang viết code, kiểm tra nhanh | `mvn compile` hoặc `mvn test -Dtest=...` |
| Trước khi commit | `mvn verify` |
| Build cho kết quả lạ | `mvn clean verify` |
| Cần jar để chạy thử, build Docker | `mvn clean package -DskipTests` |
| Dự án khác trên máy cần dùng | `mvn install` |
| Lỗi tải thư viện | `mvn -U verify` |
| Không hiểu lỗi | `mvn -e verify`, rồi `mvn -X verify` |
| CI cho pull request | `mvn -B -ntp verify` |
| CI phát hành | `mvn -B -ntp -s ci-settings.xml deploy` |

Có thể ghi sẵn tham số luôn dùng vào `.mvn/maven.config` của dự án:

```text
-B
-ntp
```

---

## 4.8 Câu hỏi ôn tập

1. `mvn clean verify dependency:tree` chạy những gì, theo thứ tự nào?
2. `-DskipTests` khác `-Dmaven.test.skip=true` thế nào?
3. Chạy một test, một method test bằng lệnh nào?
4. `Failures` khác `Errors` trong kết quả test thế nào?
5. Khi không hiểu lỗi build, dùng tham số nào để có thêm thông tin?
6. `-T 1C`, `-o`, `-ntp` dùng để làm gì?
7. `-fae` và `-rf` dùng khi nào?
8. CI cho pull request nên dùng lệnh gì?
