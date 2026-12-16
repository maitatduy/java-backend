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

Đặt code của phần này trong package `com.backend.springframework.lifecycle`, chia thành hai package con:

- `theory` chứa code gõ lại lý thuyết.
- `exercises` chứa lời giải bài tập ở mục 5.5.

```text
src/main/java/com/backend/springframework/
└── lifecycle/
    ├── theory/
    │   ├── SingletonVsPrototype.java
    │   ├── StatefulSingletonBug.java
    │   ├── LazyInitDemo.java
    │   ├── PrototypeInSingleton.java
    │   ├── LifecycleOrderDemo.java
    │   ├── BeanMethodCallbacks.java
    │   ├── LoggingBeanPostProcessor.java
    │   ├── DefinitionPrinter.java
    │   └── ContextEventsDemo.java
    └── exercises/
        ├── Ex01ScopeHashCode.java
        ├── Ex02CounterRace.java
        ├── Ex03LazyStartup.java
        ├── Ex04FreshTicket.java
        ├── Ex05FullLifecycle.java
        ├── Ex06LibraryCallbacks.java
        ├── Ex07PrototypeDestroy.java
        ├── Ex08TimingProxy.java
        └── Ex09WarmUpOnReady.java
```

Quy tắc đặt tên và tổ chức:

- Mỗi file `theory` tự chứa bean dưới dạng class lồng static và tự tạo context từ các class đó.
- `LoggingBeanPostProcessor` và `DefinitionPrinter` áp dụng cho **mọi bean** trong context, nên chỉ đăng ký chúng vào context của demo cần, không đặt `@Component` rồi quét cả package.
- File bài tập bắt đầu bằng `Ex01` tới `Ex09` theo đúng số bài.

---

## 5.2 Nội dung từng file

Bảng dưới đây mô tả các file trong package `theory`.

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `SingletonVsPrototype.java` | Ghi chú 1 | So sánh `==` và `hashCode` của hai lần `getBean` |
| `StatefulSingletonBug.java` | Ghi chú 1 | Singleton có field đếm `int`, chạy nhiều thread, so với `AtomicInteger` |
| `LazyInitDemo.java` | Ghi chú 1 | In thời điểm constructor chạy với và không có `@Lazy` |
| `PrototypeInSingleton.java` | Ghi chú 2 | Lỗi cùng một object, sửa bằng `ObjectProvider` và bằng scoped proxy |
| `LifecycleOrderDemo.java` | Ghi chú 3 | Một bean in dòng ở constructor, setter, Aware, `@PostConstruct`, `afterPropertiesSet`, `@PreDestroy`, `destroy` |
| `BeanMethodCallbacks.java` | Ghi chú 3 | `@Bean(initMethod, destroyMethod)` cho một class không có annotation |
| `LoggingBeanPostProcessor.java` | Ghi chú 4 | BPP in tên bean trước và sau init |
| `DefinitionPrinter.java` | Ghi chú 4 | BFPP in tên và scope của mọi BeanDefinition |
| `ContextEventsDemo.java` | Ghi chú 4 | `@EventListener` cho `ContextRefreshedEvent` và `ContextClosedEvent` |

Gợi ý khi viết:

- Đánh số các dòng in, ví dụ `System.out.println("3. setBeanName");`, để so thứ tự với ghi chú 3.
- Với `StatefulSingletonBug`, dùng `ExecutorService` chạy một nghìn tác vụ tăng bộ đếm, rồi in kết quả. Chạy vài lần để thấy kết quả khác nhau.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `cannot find symbol: class PostConstruct` | Thiếu `jakarta.annotation-api` | Kiểm tra `pom.xml`, reload Maven |
| Không thấy dòng in của `@PreDestroy` | Không đóng context | Dùng `try` có tài nguyên |
| `No Scope registered for scope name 'request'` | Dùng scope web trong context thường | Chỉ thử scope web trong ứng dụng web |
| BPP in quá nhiều dòng | BPP chạy cho cả bean nội bộ | Lọc theo `name.startsWith("org.springframework")` |
| `postProcess... returned null` | BPP trả về `null` | Luôn trả về `bean` |

---

## 5.4 Cách chạy

Chạy trong IntelliJ bằng nút cạnh method `main`, hoặc bằng Maven từ thư mục gốc của `12-spring-framework`:

```powershell
mvn -q compile exec:java "-Dexec.mainClass=com.backend.springframework.lifecycle.theory.LifecycleOrderDemo"
```

Lưu ý: `exec:java` chạy chương trình trong cùng JVM với Maven. Shutdown hook của bạn vẫn chạy, nhưng nếu muốn thấy rõ thứ tự hủy, hãy đóng context bằng `try` thay vì dựa vào shutdown hook.

---

## 5.5 Bài tập

1. **Scope và hashCode:** khai báo cùng class `Counter` thành hai bean bằng `@Bean`, một singleton và một prototype. Gọi `getBean` ba lần cho mỗi bean, in `hashCode`.
2. **Bộ đếm không an toàn:** viết bean singleton `VisitCounter` với field `int count`. Chạy một nghìn tác vụ song song gọi `count++`. Giải thích vì sao kết quả nhỏ hơn một nghìn, rồi sửa bằng `AtomicInteger`.
3. **Lazy:** viết hai bean có constructor ngủ hai giây. Đo thời gian tạo context khi có và không có `@Lazy`. Sau đó tiêm bean lazy vào bean thường và đo lại.
4. **Vé mới mỗi lần:** viết `Ticket` prototype có id ngẫu nhiên và `BookingService` singleton. Làm cho mỗi lần `book()` ra một id mới bằng hai cách: `ObjectProvider` và `@Lookup`.
5. **Vòng đời đầy đủ:** viết bean cài đặt `BeanNameAware`, `InitializingBean`, `DisposableBean`, có `@PostConstruct`, `@PreDestroy`, và được khai báo bằng `@Bean(initMethod, destroyMethod)`. In thứ tự và so với ghi chú 3.
6. **Callback cho class thư viện:** viết class `LegacyCache` có method `warmUp` và `evictAll`, không có annotation. Khai báo bằng `@Bean` để Spring gọi hai method này đúng lúc.
7. **Prototype không bị hủy:** cho bean prototype có `@PreDestroy`. Lấy ba object, đóng context, đếm số lần `@PreDestroy` chạy. Giải thích.
8. **BPP đo thời gian:** viết `BeanPostProcessor` bọc mọi bean cài đặt interface `Task` bằng JDK proxy, in thời gian chạy của mỗi lời gọi method.
9. **Chạy khi sẵn sàng:** viết bean nạp dữ liệu giả vào cache. So sánh đặt việc nạp ở `@PostConstruct` và ở `@EventListener(ContextRefreshedEvent.class)` bằng cách in thứ tự so với các bean khác.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Khác biệt giữa singleton và prototype về số object, thời điểm tạo, và việc hủy.
- Vì sao bean singleton phải stateless.
- Cách lấy prototype mới mỗi lần từ trong một singleton.
- Thứ tự đầy đủ của vòng đời bean và chỗ BPP chen vào.
- Khác biệt giữa `BeanFactoryPostProcessor` và `BeanPostProcessor`.
