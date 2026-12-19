# 4. Cạm bẫy coverage và chạy song song

## Mục lục

1. [Coverage 100% mà không kiểm tra gì](#41-coverage-100-mà-không-kiểm-tra-gì)
2. [Dùng coverage đúng cách](#42-dùng-coverage-đúng-cách)
3. [Bật chạy test song song](#43-bật-chạy-test-song-song)
4. [Kết quả chạy song song](#44-kết-quả-chạy-song-song)
5. [Khi nào không nên chạy song song](#45-khi-nào-không-nên-chạy-song-song)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Coverage 100% mà không kiểm tra gì

Thêm một test **không có assertion nào** vào ví dụ ở ghi chú 3:

```java
class NoAssertTest {
    PriceCalculator c = new PriceCalculator();
    @Test void touchEverything() {
        try { c.finalPrice(-1, false); } catch (IllegalArgumentException e) { }
        c.finalPrice(200, true); c.finalPrice(50, true); c.finalPrice(50, false);
        c.label(2000); c.label(10);
    }
}
```

Kết quả thật:

```text
m2,shop,PriceCalculator,0,36,0,10,0,7,0,8,0,3
[INFO] BUILD SUCCESS
```

Không bỏ sót lệnh nào, nhánh nào, dòng nào. Ngưỡng 80% qua. Nhưng test này **không phát hiện được bug nào**: sửa `price * 90 / 100` thành `price * 50 / 100` thì test vẫn qua.

Coverage đo code đã **chạy**, không đo code đã được **kiểm tra**.

---

## 4.2 Dùng coverage đúng cách

| Nên | Không nên |
|---|---|
| Tìm code chưa có test nào, đặc biệt nhánh lỗi | Coi phần trăm cao là bằng chứng code đúng |
| Xem branch coverage, dòng màu vàng | Chỉ nhìn line coverage |
| Đặt ngưỡng vừa phải để chặn giảm đột ngột | Ép 100%, dẫn đến test vô nghĩa cho getter, setter |
| Đọc báo cáo khi review code | Viết test chỉ để tăng số |

Muốn đo chất lượng test thật sự, dùng **mutation testing**: công cụ cố tình sửa code, ví dụ đổi `>=` thành `>`, rồi xem test có hỏng không. Test không hỏng nghĩa là test yếu.

---

## 4.3 Bật chạy test song song

JUnit Jupiter chạy tuần tự mặc định. Bật song song bằng file `src/test/resources/junit-platform.properties`:

```properties
junit.jupiter.execution.parallel.enabled=true
junit.jupiter.execution.parallel.mode.default=concurrent
```

| Khóa | Ý nghĩa |
|---|---|
| `parallel.enabled` | Bật tính năng |
| `mode.default` | Chế độ cho phương thức trong lớp, và cho lớp nếu không đặt khóa dưới |
| `mode.classes.default` | Chế độ riêng cho các lớp, mặc định bằng `mode.default` |

File này được cả Maven, Gradle và console launcher đọc.

Thử hai lớp `A1Test`, `B1Test`, mỗi lớp hai test in tên luồng, kết quả thật:

| `mode.default` | `mode.classes.default` | Quan sát |
|---|---|---|
| `same_thread` | `concurrent` | Hai lớp chạy song song, hai test trong một lớp dùng chung một luồng |
| `concurrent` | `same_thread` | Lớp này xong mới tới lớp kia, hai test trong lớp chạy trên hai luồng |
| `concurrent` | `concurrent` | Bốn test chạy trên bốn luồng |

---

## 4.4 Kết quả chạy song song

Lớp `SlowTest` có bốn test, mỗi test ngủ 500 ms và in tên luồng. Kết quả thật:

```text
SlowTest > a() STANDARD_OUT
    a on ForkJoinPool-1-worker-4
SlowTest > b() STANDARD_OUT
    b on ForkJoinPool-1-worker-3
SlowTest > c() STANDARD_OUT
    c on ForkJoinPool-1-worker-2
```

| Chế độ | Thời gian chạy bộ test |
|---|---|
| Tuần tự | 2.08 s |
| Song song | 1.088 s |

JUnit 6 còn in một thông báo INFO:

```text
Parallel test execution is enabled but the default ForkJoinPool-based executor service will be used.
Please give the new implementation based on a regular thread pool a try by setting the
'junit.jupiter.execution.parallel.config.executor-service' configuration parameter to 'WORKER_THREAD_POOL' ...
```

Đặt khóa đó là `FORK_JOIN_POOL` để giữ cách cũ và ẩn thông báo, hoặc `WORKER_THREAD_POOL` để thử cách mới.

---

## 4.5 Khi nào không nên chạy song song

Test dùng chung trạng thái sẽ hỏng ngẫu nhiên khi chạy song song: biến `static`, file cố định, cùng bảng trong cơ sở dữ liệu. Phần 07 có ví dụ thật và cách sửa bằng `@ResourceLock`.

| Cách | Tác dụng |
|---|---|
| `@Execution(ExecutionMode.SAME_THREAD)` | Lớp hoặc phương thức này chạy tuần tự |
| `@ResourceLock("ten")` | Các test cùng khóa không chạy cùng lúc |
| `@Isolated` | Lớp chạy một mình, không có test nào khác cùng lúc |

Bắt đầu bằng chạy tuần tự. Chỉ bật song song khi bộ test chậm và các test đã độc lập.

---

## 4.6 Câu hỏi ôn tập

1. Viết một test đạt 100% coverage mà không phát hiện được bug.
2. Coverage đo gì và không đo gì?
3. Kể ba cách dùng coverage đúng và ba cách sai.
4. Mutation testing là gì?
5. Bật chạy song song bằng file nào, khóa nào?
6. `mode.default` và `mode.classes.default` khác nhau thế nào? Muốn các lớp song song nhưng test trong lớp tuần tự thì đặt gì?
7. Ba cách giữ an toàn cho test dùng chung trạng thái khi chạy song song.
