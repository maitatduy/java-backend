# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp khi chạy](#53-lỗi-thường-gặp-khi-chạy)
4. [Cách chạy](#54-cách-chạy)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.springframework.introduction`, chia thành hai package con:

- `theory` chứa code gõ lại lý thuyết, mỗi file ứng với một ý chính trong ghi chú.
- `exercises` chứa lời giải bài tập ở mục 5.5, mỗi bài một file hoặc một package nhỏ.

```text
src/main/java/com/backend/springframework/
└── introduction/
    ├── theory/
    │   ├── AppConfig.java
    │   ├── Clock.java
    │   ├── GreetingService.java
    │   ├── FirstBeanApp.java
    │   └── ContextApiDemo.java
    └── exercises/
        ├── Ex01HelloSpring.java
        ├── Ex02ListBeans.java
        ├── Ex03SingletonCheck.java
        ├── Ex04MissingBean.java
        ├── Ex05TwoBeansSameType.java
        ├── Ex06ManualRefresh.java
        └── Ex07CloseContext.java
```

Quy tắc đặt tên và tổ chức:

- Tên package chỉ dùng chữ thường, không có số thứ tự. Số thứ tự chỉ dùng cho thư mục `docs`.
- File bài tập bắt đầu bằng `Ex01` tới `Ex07` theo đúng số bài.
- Mỗi bài cần nhiều class có thể gom các class phụ thành **class lồng static** trong cùng file. Spring vẫn quét được class lồng static có `@Component`.
- Mỗi bài nên có class cấu hình riêng và `@ComponentScan` trỏ đúng package của bài, tránh bài này quét nhầm bean của bài khác. Cách gọn nhất là truyền thẳng class vào context: `new AnnotationConfigApplicationContext(A.class, B.class)`.

---

## 5.2 Nội dung từng file

Bảng dưới đây mô tả các file trong package `theory`.

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `AppConfig.java` | Ghi chú 3, 4 | `@Configuration` kèm `@ComponentScan` quét package `theory` |
| `Clock.java` | Ghi chú 4 | Bean đơn giản trả về giờ hiện tại |
| `GreetingService.java` | Ghi chú 4 | Bean nhận `Clock` qua constructor |
| `FirstBeanApp.java` | Ghi chú 3, 4 | Tạo context bằng `try`, lấy bean, so sánh hai lần `getBean` |
| `ContextApiDemo.java` | Ghi chú 3 | In `getBeanDefinitionNames`, thử `getBean` theo tên, theo kiểu, `containsBean` |

Gợi ý khi viết:

- In kết quả kèm mô tả, ví dụ `System.out.println("Cùng một object: " + (a == b));`.
- Khi cố ý gây lỗi, hãy bắt exception và in tên class của nó, hoặc để chương trình dừng rồi chép dòng `Caused by` vào comment.

```java
// Thiếu @Component trên Clock:
// NoSuchBeanDefinitionException: No qualifying bean of type 'Clock' available
```

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `package org.springframework... does not exist` | IDE chưa nạp phụ thuộc Maven | Reload Maven project, chạy `mvn compile` |
| `NoSuchBeanDefinitionException` | Thiếu `@Component` hoặc sai package quét | Kiểm tra annotation và `@ComponentScan` |
| `NoUniqueBeanDefinitionException` | Quét trùng bean của bài khác cùng kiểu | Thu hẹp package quét |
| `IllegalStateException ... has not been refreshed yet` | Gọi `getBean` trước `refresh` | Gọi `refresh` sau khi `register` |
| Chữ tiếng Việt bị lỗi trên console | Console không dùng UTF-8 | Chạy `chcp 65001` trên Windows hoặc cấu hình IDE |

---

## 5.4 Cách chạy

Cách đơn giản nhất là bấm nút chạy cạnh method `main` trong IntelliJ.

Chạy bằng Maven từ thư mục gốc của `12-spring-framework`, plugin `exec` được Maven tự tải về:

```powershell
mvn -q compile exec:java "-Dexec.mainClass=com.backend.springframework.introduction.theory.FirstBeanApp"
```

Trong PowerShell phải đặt tham số `-D` trong dấu nháy kép như trên, nếu không PowerShell sẽ tách sai tham số.

Xem cây phụ thuộc để thấy `spring-context` kéo theo những module nào:

```powershell
mvn dependency:tree
```

---

## 5.5 Bài tập

1. **Hello Spring:** tạo bean `MessageService` có method `getMessage` trả về một chuỗi. Lấy bean từ context và in chuỗi đó.
2. **Liệt kê bean:** in toàn bộ `getBeanDefinitionNames`. Đánh dấu bean nào do bạn tạo, bean nào là bean nội bộ của Spring bắt đầu bằng `org.springframework`.
3. **Kiểm tra singleton:** gọi `getBean` hai lần, so sánh bằng `==` và in `hashCode` của hai object.
4. **Thiếu bean:** bỏ `@Component` khỏi một bean đang được tiêm vào bean khác. Chạy, chép dòng `Caused by` cuối cùng vào comment và giải thích từng phần.
5. **Hai bean cùng kiểu:** tạo interface `Notifier` và hai class `EmailNotifier`, `SmsNotifier` đều có `@Component`. Gọi `getBean(Notifier.class)` và ghi lại lỗi. Sau đó dùng `getBeansOfType` để lấy cả hai.
6. **Refresh thủ công:** tạo context rỗng, gọi `getBean` trước `refresh` để thấy lỗi, rồi sửa lại cho đúng.
7. **Đóng context:** viết một bean có method gắn `@PreDestroy` in ra dòng chữ. Chạy một lần có `try` và một lần không đóng context. So sánh kết quả.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- IoC container làm những việc gì và bean là gì.
- Vì sao `ApplicationContext` được dùng thay cho `BeanFactory`.
- Các bước container đi qua từ lúc tạo tới lúc sẵn sàng.
- Cách đọc một stack trace của Spring để tìm ra bean và phụ thuộc bị thiếu.
