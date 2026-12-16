# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với jshell](#54-thử-nhanh-với-jshell)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.javacore.staticfinal`, chia thành hai package con:

```text
src/main/java/com/backend/javacore/
├── ...
├── abstraction/
└── staticfinal/
    ├── theory/
    │   ├── StaticMembers.java
    │   ├── InitOrder.java
    │   ├── FinalDemo.java
    │   ├── Constants.java
    │   └── NestedClasses.java
    └── exercises/
        ├── Ex01InstanceCounter.java
        ├── Ex02InitOrderInheritance.java
        ├── Ex03MathUtils.java
        ├── Ex04FinalReference.java
        ├── Ex05LambdaCapture.java
        ├── Ex06MagicNumbers.java
        ├── Ex07Singleton.java
        ├── Ex08PizzaBuilder.java
        ├── Ex09AnonymousToLambda.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `StaticMembers.java` | Ghi chú 1 | Bộ đếm `static`, method `static` gọi qua tên class, lỗi gọi field instance từ `main` |
| `InitOrder.java` | Ghi chú 1 | Thứ tự static field, khối static, instance field, khối instance, constructor khi tạo hai object, hằng số không khởi tạo class |
| `FinalDemo.java` | Ghi chú 2 | Biến `final`, `final List` vẫn `add` được, `List.of` không `add` được, blank final, effectively final với lambda |
| `Constants.java` | Ghi chú 3 | Class hằng số với constructor `private`, class tiện ích, `import static` |
| `NestedClasses.java` | Ghi chú 4 | Static nested class, inner class dùng field bên ngoài, anonymous class và lambda tương đương |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `non-static variable x cannot be referenced from a static context` | Dùng field instance trong method `static` | Tạo object hoặc chuyển method thành instance |
| `non-static method m() cannot be referenced from a static context` | Gọi method instance từ `main` | `new MyClass().m()` |
| `cannot assign a value to final variable x` | Gán lại biến `final` | Dùng biến mới |
| `variable x might not have been initialized` | Field `final` chưa gán ở mọi nhánh | Gán trong mọi constructor |
| `variable x might already have been assigned` | Gán `final` hai lần | Gán một lần |
| `local variables referenced from a lambda expression must be final or effectively final` | Sửa biến local trong lambda hoặc sau khi dùng | Dùng stream, `AtomicInteger`, hoặc biến mới |
| `UnsupportedOperationException` khi `add` | List bất biến từ `List.of` | Tạo `new ArrayList<>(list)` nếu cần sửa |
| `ExceptionInInitializerError` | Khối `static` hoặc field `static` ném exception | Sửa lỗi trong phần khởi tạo `static` |
| `an enclosing instance that contains X.Inner is required` | `new Inner()` từ ngữ cảnh `static` | Đổi class lồng thành `static` |
| Đổi hằng số ở thư viện mà code không đổi theo | Hằng số lúc biên dịch đã được chép | Biên dịch lại toàn bộ |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> class C { static int count; int id; C() { id = ++count; } }
jshell> new C(); new C(); new C();
jshell> C.count
jshell> final var list = new java.util.ArrayList<String>()
jshell> list.add("a")
jshell> list = new java.util.ArrayList<String>()
jshell> var fixed = java.util.List.of("a", "b")
jshell> fixed.add("c")
jshell> class L { static { System.out.println("L loaded"); } static final int K = 1; static int v = 2; }
jshell> L.K
jshell> L.v
jshell> Runnable r = new Runnable() { public void run() { System.out.println("anon"); } }
jshell> r.run()
```

`L.K` không in `L loaded`, còn `L.v` thì có. Lưu ý: jshell **bỏ qua** `final` với biến khai báo ở cấp cao nhất, nên dòng gán lại `list` vẫn chạy được. Muốn thấy lỗi thật, hãy thử `final` bên trong một method hoặc viết trong file `.java`.

---

## 5.5 Bài tập

1. **Đếm object**: class `Ticket` có mã tự tăng dạng `T0001`, `T0002` dựa trên bộ đếm `static`. Thêm method `static` trả về số vé đã phát.

2. **Thứ tự khởi tạo khi kế thừa**: class cha và class con đều có field static, khối static, field instance, khối instance, constructor. In thứ tự khi tạo hai object class con.

3. **Class tiện ích**: viết `MathUtils` với `isPrime`, `gcd`, `lcm`, `factorial`. Class `final`, constructor `private` ném `AssertionError`.

4. **Tham chiếu final**: viết method nhận `final List<String>` và chứng minh vẫn sửa được nội dung. Sau đó viết lại để danh sách thật sự không đổi được.

5. **Lambda capture**: đếm số chuỗi bắt đầu bằng `"A"` trong một list theo ba cách: vòng lặp thường, `AtomicInteger` trong `forEach`, `stream().filter().count()`. Giải thích vì sao `count++` trong lambda lỗi.

6. **Số ma thuật**: cho một đoạn code tính phí ship chứa các số `30000`, `0.05`, `500000`, `3`. Thay bằng hằng số có tên.

7. **Singleton**: viết `IdGenerator` singleton bằng field `static final`, có method `nextId()`. Viết lại bằng `enum` sau khi học phần 17.

8. **Builder**: class `Pizza` với kích cỡ bắt buộc và các topping tùy chọn, dùng static nested class `Builder`. Kiểm tra dữ liệu trong `build()`.

9. **Anonymous sang lambda**: cho ba anonymous class cài đặt `Comparator`, `Runnable`, `Predicate`. Viết lại bằng lambda. Tìm một trường hợp không thể chuyển sang lambda.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
public class Config {
    private String env = "dev";
    public static final List<String> HOSTS = new ArrayList<>();
    public static final int timeout;

    public static void print() {
        System.out.println(env);
    }

    public class Builder { }

    public static void main(String[] args) {
        Builder b = new Builder();
        int total = 0;
        HOSTS.forEach(h -> total++);
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Thành viên `static` khác thành viên instance thế nào.
- Vì sao method `static` không dùng được `this`.
- Khối `static`, thứ tự khởi tạo, khi nào class được nạp.
- `final` với biến, tham số, field, method, class.
- Tham chiếu `final` không làm object bất biến.
- Blank final, effectively final và lambda.
- Hằng số `static final`, hằng số lúc biên dịch, nơi đặt hằng số.
- Class tiện ích, `import static`, singleton.
- Bốn loại class lồng, Builder, anonymous class và lambda.
