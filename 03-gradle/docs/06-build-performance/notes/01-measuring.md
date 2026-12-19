# 1. Đo trước khi tối ưu

## Mục lục

1. [Build chậm ở đâu](#11-build-chậm-ở-đâu)
2. [Đọc dòng tổng kết](#12-đọc-dòng-tổng-kết)
3. [Báo cáo --profile](#13-báo-cáo---profile)
4. [Build scan](#14-build-scan)
5. [Tìm task chạy lại không cần thiết](#15-tìm-task-chạy-lại-không-cần-thiết)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Build chậm ở đâu

Thời gian một lần build chia vào ba chỗ:

| Phần | Gồm | Công cụ tối ưu |
|---|---|---|
| Khởi động | Khởi động JVM, nạp Gradle | Daemon |
| Cấu hình | Chạy `settings.gradle.kts`, mọi build script, tạo task | Configuration cache, cấu hình lười |
| Thực thi | Chạy task | Incremental build, build cache, song song |

Tối ưu sai chỗ là phí công. Ví dụ build mất 20 giây cấu hình thì bật build cache không giúp gì. Luôn **đo trước**.

---

## 1.2 Đọc dòng tổng kết

Cuối mỗi lần build, Gradle in số task theo trạng thái. Kết quả thật trên build `shop` nhiều project:

```text
clean build, không cache:
19 actionable tasks: 10 executed, 9 up-to-date

clean build, có build cache:
19 actionable tasks: 6 executed, 4 from cache, 9 up-to-date
```

| Từ khóa | Nghĩa |
|---|---|
| `executed` | Chạy thật |
| `up-to-date` | Bỏ qua nhờ incremental build |
| `from cache` | Lấy kết quả từ build cache |
| `actionable tasks` | Task có action, không tính task vòng đời như `build` |

Mục tiêu khi không đổi gì: gần như toàn bộ là `up-to-date`. Nhiều `executed` bất thường là dấu hiệu task khai báo thiếu đầu ra.

---

## 1.3 Báo cáo --profile

```text
gradle build --profile
```

Kết quả thật:

```text
See the profiling report at: file:///.../build/reports/profile/profile-2026-12-18-23-43-54.html
A fine-grained performance profile is available: use the --scan option.
```

Báo cáo HTML có các tab:

- **Summary**: tổng thời gian, thời gian khởi động, cấu hình, thực thi.
- **Configuration**: thời gian cấu hình từng project.
- **Dependency Resolution**: thời gian giải quyết từng configuration.
- **Artifact Transforms**: thời gian biến đổi artifact.
- **Task Execution**: thời gian từng task, sắp theo project.

Báo cáo chỉ nằm trên máy, không gửi đi đâu. Đây là công cụ đầu tiên nên dùng.

---

## 1.4 Build scan

`--scan` tạo báo cáo chi tiết hơn nhiều: dòng thời gian từng task, lý do cache miss, phụ thuộc, môi trường. Nhưng báo cáo được **đẩy lên máy chủ** của Gradle.

Chạy `gradle help --scan` mà chưa đồng ý điều khoản, kết quả thật:

```text
The Build Scan was not published due to a configuration problem.
The Gradle Terms of Use have not been agreed to.
```

Gradle không tự gửi khi chưa đồng ý. Trước khi dùng ở công ty, hỏi xem có được đẩy thông tin build ra ngoài không: báo cáo chứa tên project, tên thư viện, biến môi trường đã lọc, đường dẫn máy. Công ty có thể dùng máy chủ Develocity riêng.

---

## 1.5 Tìm task chạy lại không cần thiết

Quy trình:

1. Chạy build hai lần liên tiếp không đổi gì.
2. Lần hai, tìm task không phải `UP-TO-DATE`.
3. Chạy lại task đó với `--info`, đọc dòng `is not up-to-date because`.

Lý do hay gặp và cách sửa, theo phần 02:

| Lý do | Cách sửa |
|---|---|
| `Task has not declared any outputs` | Khai báo `outputs` |
| Đầu vào chứa thời gian hiện tại, số ngẫu nhiên | Bỏ khỏi đầu vào, hoặc dùng giá trị cố định |
| Hai task ghi cùng thư mục đầu ra | Tách thư mục cho từng task |
| Task luôn bị xóa đầu ra bởi task khác | Kiểm tra `clean`, `Delete` tự viết |

---

## 1.6 Câu hỏi ôn tập

1. Thời gian build chia vào ba phần nào? Mỗi phần tối ưu bằng gì?
2. Đọc dòng `19 actionable tasks: 6 executed, 4 from cache, 9 up-to-date` thế nào?
3. `--profile` tạo báo cáo ở đâu? Có những tab nào?
4. Build scan khác `--profile` thế nào? Cần lưu ý gì trước khi dùng?
5. Quy trình tìm task chạy lại không cần thiết?
