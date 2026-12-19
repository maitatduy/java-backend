# 5. Thực hành

## Mục lục

1. [Cấu trúc thư mục gợi ý](#51-cấu-trúc-thư-mục-gợi-ý)
2. [Nội dung từng dự án](#52-nội-dung-từng-dự-án)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc thư mục gợi ý

```text
04-junit/practice/
├── 00-introduction/
├── 01-assertions/
├── 02-lifecycle-and-organization/
├── 03-parameterized-tests/
└── 04-conditions-and-extensions/
    ├── theory/
    │   ├── conditions-demo/         CondTest với assumption, điều kiện, timeout
    │   └── test-extensions/         TimingExtension, SlowWarning, RandomPortResolver
    └── exercises/
        ├── ex01-assume-ci/
        ├── ex02-assuming-that/
        ├── ex03-os-and-jre/
        ├── ex04-env-and-property/
        ├── ex05-timeout/
        ├── ex06-tempdir-report/
        ├── ex07-timing-extension/
        ├── ex08-parameter-resolver/
        ├── ex09-test-watcher/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `conditions-demo` | Ghi chú 1 đến 3 | `[A]` và `[S]`, lý do bỏ qua, `@Timeout`, `@TempDir` |
| `test-extensions` | Ghi chú 4 | Callback với Store, `ParameterResolver`, `@RegisterExtension` có cấu hình |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Test luôn aborted, không ai để ý | Assumption sai trên mọi máy | Kiểm tra báo cáo số test aborted |
| `You must declare a non-default value for the minimum or maximum value` | `min = JAVA_17` trùng mặc định | Ghi `min = JAVA_21` hoặc `max` |
| `System property [mode] does not exist` | Chưa truyền property | `mvn test -Dmode=slow` |
| Test hỏng ngẫu nhiên vì timeout trên CI | Timeout quá sát | Nới timeout, chỉ dùng chống treo |
| `@Timeout(5)` chờ 5 giây thay vì 5 mili giây | Đơn vị mặc định là giây | Ghi `unit` |
| File test còn sót trong thư mục dự án | Ghi file vào đường dẫn cố định | `@TempDir` |
| `No ParameterResolver registered for parameter` | Thiếu extension cung cấp tham số | `@ExtendWith` đúng resolver |
| Extension không nhận cấu hình | Dùng `@ExtendWith` | `@RegisterExtension` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn test -Dmode=slow
CI=true mvn test
```

---

## 5.5 Bài tập

1. **Assume CI**: viết test chỉ chạy khi biến `CI=true`. Chạy hai lần có và không có biến, ghi lại trạng thái.

2. **assumingThat**: viết test tính phí, phần kiểm tra phí quốc tế chỉ chạy khi system property `region=global`.

3. **Hệ điều hành và Java**: viết test kiểm tra dấu phân cách đường dẫn đúng trên Windows và trên hệ khác.

4. **Biến môi trường**: dùng `@EnabledIfEnvironmentVariable` với biểu thức chính quy `dev|staging`.

5. **Timeout**: đặt `@Timeout` trên lớp, cho một test chạy quá giờ. Đọc thông báo và ngoại lệ bị ngắt.

6. **TempDir**: viết `ReportWriter` ghi báo cáo CSV. Test nội dung file trong `@TempDir`, chứng minh thư mục bị xóa sau test.

7. **Extension đo thời gian**: viết extension in tên test chạy lâu hơn 50 ms, dùng Store thay vì trường.

8. **ParameterResolver**: viết resolver cung cấp một `Clock` cố định cho tham số kiểu `Clock`. Dùng để test hàm tính ngày hết hạn.

9. **TestWatcher**: viết extension đếm số test qua, hỏng, bị tắt và in tổng kết trong `AfterAllCallback`.

10. **Tìm bug**: lớp test sau có năm vấn đề, hãy tìm và sửa:

```java
@ExtendWith(SlowWarning.class)
class ImportTest {
    @Test
    @Timeout(500)
    void importFile() throws Exception {
        Files.writeString(Path.of("import.csv"), "id,name\n1,An");
        assertEquals(1, importer.run(Path.of("import.csv")));
    }

    @Test
    @EnabledForJreRange(min = JRE.JAVA_17)
    void newApi() { }

    @Test
    void onServer() {
        assertTrue(System.getenv("DB_URL") != null);
        assertEquals(10, importer.countRows());
    }

    @Test
    void today(LocalDate date) { assertNotNull(date); }
}
```

Biết rằng `SlowWarning` có constructor nhận giới hạn mili giây, `importFile` mất khoảng 2 giây, và `onServer` chỉ có ý nghĩa khi có cơ sở dữ liệu.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- `assumeTrue`, `assumingThat`, trạng thái aborted, khác assertion.
- Annotation điều kiện theo hệ điều hành, Java, biến môi trường, system property.
- `@Timeout` và đơn vị mặc định, `@TempDir` và việc tự xóa.
- Các điểm mở rộng, callback với Store, `ParameterResolver`, `@RegisterExtension`.
