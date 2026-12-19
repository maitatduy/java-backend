# 2. Chạy có điều kiện

## Mục lục

1. [Annotation điều kiện](#21-annotation-điều-kiện)
2. [Hệ điều hành](#22-hệ-điều-hành)
3. [Phiên bản Java](#23-phiên-bản-java)
4. [Biến môi trường và system property](#24-biến-môi-trường-và-system-property)
5. [Điều kiện hay assumption](#25-điều-kiện-hay-assumption)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Annotation điều kiện

Package `org.junit.jupiter.api.condition` có các annotation quyết định test chạy hay bị bỏ qua **trước khi** chạy:

| Annotation | Điều kiện |
|---|---|
| `@EnabledOnOs`, `@DisabledOnOs` | Hệ điều hành |
| `@EnabledOnJre`, `@EnabledForJreRange` | Phiên bản Java |
| `@EnabledIfEnvironmentVariable` | Biến môi trường khớp biểu thức |
| `@EnabledIfSystemProperty` | System property khớp biểu thức |
| `@EnabledIf("tenPhuongThuc")` | Phương thức trả về `boolean` |

Mỗi annotation `Enabled` có bản `Disabled` ngược lại.

---

## 2.2 Hệ điều hành

```java
@Test @EnabledOnOs(OS.WINDOWS)  void windowsOnly() {}
@Test @DisabledOnOs(OS.WINDOWS) void notOnWindows() {}
```

Kết quả thật trên Windows 10:

```text
|   +-- notOnWindows() [S] Disabled on operating system: Windows 10
|   '-- windowsOnly() [OK]
```

Dùng cho code phụ thuộc hệ điều hành, ví dụ đường dẫn, quyền file, lệnh shell.

---

## 2.3 Phiên bản Java

```java
@Test @EnabledOnJre(JRE.JAVA_21) void java21Only() {}
@Test @EnabledForJreRange(min = JRE.JAVA_17) void java17Plus() {}
```

Kết quả thật trên Java 17:

```text
|   +-- java21Only() [S] Disabled on JRE version: 17.0.20.1
|   +-- java17Plus() [X] Failed to evaluate condition [...EnabledForJreRangeCondition]:
      You must declare a non-default value for the minimum or maximum value in @EnabledForJreRange
```

JUnit 6 yêu cầu Java 17, nên `min = JAVA_17` chính là giá trị mặc định và bị coi là **lỗi cấu hình**. Viết `min = JRE.JAVA_21` hoặc ghi `max`.

---

## 2.4 Biến môi trường và system property

```java
@Test @EnabledIfEnvironmentVariable(named = "CI", matches = "true") void ciEnv() {}
@Test @EnabledIfSystemProperty(named = "mode", matches = "slow") void slowMode() {}
```

Kết quả thật khi không có biến và property:

```text
|   +-- slowMode() [S] System property [mode] does not exist
|   +-- ciEnv() [S] Environment variable [CI] does not exist
```

`matches` là biểu thức chính quy. Đặt system property khi chạy Maven: `mvn test -Dmode=slow`, với Gradle cần chuyển vào `systemProperty` của task `test`.

---

## 2.5 Điều kiện hay assumption

| | Annotation điều kiện | Assumption |
|---|---|---|
| Quyết định lúc | Trước khi chạy | Trong khi chạy |
| Trạng thái | `[S]` skipped | `[A]` aborted |
| Lý do hiện trong báo cáo | Tự động | Thông báo tự viết |
| Điều kiện phức tạp | `@EnabledIf` với phương thức | Viết thẳng trong test |

Ưu tiên annotation vì người đọc thấy ngay điều kiện ở đầu test.

---

## 2.6 Câu hỏi ôn tập

1. Kể năm annotation điều kiện và điều kiện của chúng.
2. `@DisabledOnOs(OS.WINDOWS)` hiển thị gì khi chạy trên Windows?
3. Vì sao `@EnabledForJreRange(min = JRE.JAVA_17)` báo lỗi ở JUnit 6?
4. `matches` trong `@EnabledIfEnvironmentVariable` là gì?
5. Annotation điều kiện khác assumption ở trạng thái nào?
