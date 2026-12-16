# 1. Cơ bản về Stream

## Mục lục

1. [Stream là gì](#11-stream-là-gì)
2. [Ba phần của pipeline](#12-ba-phần-của-pipeline)
3. [Stream lười](#13-stream-lười)
4. [Stream chỉ dùng một lần](#14-stream-chỉ-dùng-một-lần)
5. [Stream và Collection](#15-stream-và-collection)
6. [Cách tạo stream](#16-cách-tạo-stream)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Stream là gì

Bài toán: lấy email của người dùng đang hoạt động, đủ 18 tuổi, sắp xếp theo tên.

Cách viết vòng lặp, gọi là **mệnh lệnh**, imperative: mô tả **từng bước làm thế nào**.

```java
List<User> filtered = new ArrayList<>();
for (User u : users) {
    if (u.isActive() && u.getAge() >= 18) {
        filtered.add(u);
    }
}
filtered.sort(Comparator.comparing(User::getName));
List<String> emails = new ArrayList<>();
for (User u : filtered) {
    emails.add(u.getEmail());
}
```

Cách viết stream, gọi là **khai báo**, declarative: mô tả **muốn gì**.

```java
List<String> emails = users.stream()
        .filter(User::isActive)
        .filter(u -> u.getAge() >= 18)
        .sorted(Comparator.comparing(User::getName))
        .map(User::getEmail)
        .toList();
```

**Stream** từ Java 8, gói `java.util.stream`, là một **chuỗi phần tử** chảy qua các bước xử lý. Stream **không lưu dữ liệu**, nó chỉ mô tả cách biến đổi dữ liệu từ một nguồn.

| Lợi ích | Giải thích |
|---|---|
| Dễ đọc | Mỗi dòng một bước, đọc như mô tả nghiệp vụ |
| Ít biến tạm | Không cần list trung gian |
| Ít lỗi | Không lo sai chỉ số, quên `add` |
| Dễ song song | Đổi `stream()` thành `parallelStream()` |

---

## 1.2 Ba phần của pipeline

```text
users.stream()               nguồn: tạo stream
     .filter(...)            thao tác trung gian: trả về Stream mới
     .map(...)               thao tác trung gian
     .toList();              thao tác kết thúc: tạo kết quả, đóng stream
```

| Phần | Số lượng | Trả về | Ví dụ |
|---|---|---|---|
| **Nguồn** | Một | `Stream` | `list.stream()`, `Stream.of(...)` |
| **Trung gian**, intermediate | Không hoặc nhiều | `Stream` | `filter`, `map`, `sorted`, `distinct` |
| **Kết thúc**, terminal | Đúng một | Kết quả hoặc `void` | `toList`, `count`, `forEach`, `collect` |

Thao tác trung gian **không sửa** nguồn. `users` vẫn y nguyên sau khi chạy pipeline.

---

## 1.3 Stream lười

Thao tác trung gian **không chạy** cho tới khi gặp thao tác kết thúc. Đây gọi là **lazy evaluation**:

```java
Stream.of(1, 2).peek(System.out::println).map(x -> x);
System.out.println("end");
// chỉ in "end": không có thao tác kết thúc nên peek không chạy
```

Stream cũng **không xử lý theo từng bước cho cả danh sách**. Mỗi phần tử đi **dọc** qua toàn bộ pipeline rồi mới tới phần tử tiếp theo:

```java
Stream.of("x", "y", "z")
      .filter(v -> { System.out.println("filter " + v); return true; })
      .map(v -> { System.out.println("map " + v); return v; })
      .findFirst();

// filter x
// map x
// dừng: findFirst đã có kết quả, y và z không bao giờ được xử lý
```

Hệ quả:

- Thao tác **ngắt mạch**, short-circuit, như `findFirst`, `anyMatch`, `limit` có thể dừng sớm, xử lý được cả stream vô hạn.
- Đặt `filter` **trước** `map` để giảm số phần tử phải biến đổi.
- `sorted` là ngoại lệ: phải đọc **hết** phần tử mới sắp xếp được.

---

## 1.4 Stream chỉ dùng một lần

```java
Stream<String> s = Stream.of("a", "b");
s.count();
s.count();
// IllegalStateException: stream has already been operated upon or closed
```

Sau thao tác kết thúc, stream đã **đóng**. Cần xử lý lại thì tạo stream mới từ nguồn:

```java
long active = users.stream().filter(User::isActive).count();
long admins = users.stream().filter(User::isAdmin).count();
```

Vì vậy không nên lưu `Stream` vào field hoặc trả về `Stream` cho nơi khác dùng nhiều lần. Trả về `List` hoặc `Supplier<Stream<T>>` nếu cần.

---

## 1.5 Stream và Collection

| | Collection | Stream |
|---|---|---|
| Mục đích | **Lưu** dữ liệu | **Xử lý** dữ liệu |
| Dữ liệu | Có sẵn trong bộ nhớ | Tính khi cần |
| Duyệt | Nhiều lần | Một lần |
| Kích thước | Hữu hạn | Có thể vô hạn |
| Sửa phần tử | `add`, `remove` | Không, tạo stream mới |
| Kiểu duyệt | Bên ngoài: bạn viết vòng lặp | Bên trong: stream tự lặp |

---

## 1.6 Cách tạo stream

```java
list.stream();                              // từ collection
set.stream();
map.entrySet().stream();                    // Map không có stream() trực tiếp
Arrays.stream(arr);                         // từ mảng
Stream.of("a", "b", "c");                   // từ giá trị
Stream.empty();

IntStream.range(0, 5);                      // 0 1 2 3 4
IntStream.rangeClosed(1, 5);                // 1 2 3 4 5

Stream.iterate(1, x -> x * 2).limit(5);     // [1, 2, 4, 8, 16], vô hạn nên phải limit
Stream.iterate(1, x -> x < 20, x -> x * 3); // [1, 3, 9], Java 9, có điều kiện dừng
Stream.generate(UUID::randomUUID).limit(3); // vô hạn, cần limit

"hello".chars();                            // IntStream các ký tự
Files.lines(Path.of("data.txt"));           // từng dòng file, học ở phần 24
Pattern.compile(",").splitAsStream("a,b");
```

Stream vô hạn không có `limit` hoặc thao tác ngắt mạch sẽ chạy mãi.

---

## 1.7 Câu hỏi ôn tập

1. Phong cách mệnh lệnh và khai báo khác nhau thế nào?
2. Ba phần của một pipeline là gì? Mỗi phần có bao nhiêu thao tác?
3. Vì sao `Stream.of(1, 2).peek(System.out::println).map(x -> x);` không in gì?
4. Với `filter`, `map`, `findFirst` trên ba phần tử, thứ tự chạy thế nào?
5. Gọi thao tác kết thúc hai lần trên cùng stream thì sao?
6. Stream khác Collection ở những điểm nào?
7. Tạo stream từ `Map` thế nào? Tạo dãy 1 tới 100 thế nào?
