# 3. Getter, setter và đóng gói

## Mục lục

1. [Đóng gói là gì](#31-đóng-gói-là-gì)
2. [Vấn đề khi field public](#32-vấn-đề-khi-field-public)
3. [Getter và setter](#33-getter-và-setter)
4. [Kiểm tra dữ liệu trong setter](#34-kiểm-tra-dữ-liệu-trong-setter)
5. [Quy ước đặt tên JavaBeans](#35-quy-ước-đặt-tên-javabeans)
6. [Không phải field nào cũng cần setter](#36-không-phải-field-nào-cũng-cần-setter)
7. [Tell, don't ask](#37-tell-dont-ask)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Đóng gói là gì

**Đóng gói**, tiếng Anh là encapsulation, là trụ cột đầu tiên của OOP:

- **Giấu dữ liệu** bên trong object bằng `private`.
- Chỉ cho bên ngoài thao tác qua các **method có kiểm soát**.

Hình ảnh quen thuộc: máy ATM. Bạn không mở két lấy tiền trực tiếp, mà dùng các nút rút, gửi, xem số dư. Máy tự kiểm tra mã PIN và số dư trước khi làm.

Lợi ích:

| Lợi ích | Giải thích |
|---|---|
| Bảo vệ dữ liệu | Không ai gán được số dư âm, tuổi âm |
| Giữ bất biến của object | Object luôn ở trạng thái hợp lệ |
| Thay đổi bên trong tự do | Đổi cách lưu trữ mà code bên ngoài không phải sửa |
| Dễ debug | Mọi thay đổi đi qua một chỗ, đặt breakpoint ở đó là thấy |

---

## 3.2 Vấn đề khi field public

```java
public class Account {
    public double balance;
}

Account a = new Account();
a.balance = -1_000_000;         // không gì ngăn được
```

Hậu quả:

- Dữ liệu sai lan ra mọi nơi, rất khó tìm ai đã gán.
- Không thêm được logic như ghi log, kiểm tra quyền, mà không sửa mọi nơi đang dùng `a.balance`.
- Muốn đổi kiểu `double` sang `BigDecimal` phải sửa toàn bộ code dùng field.

---

## 3.3 Getter và setter

```java
public class Student {
    private String name;
    private int age;

    public String getName() {           // getter: đọc
        return name;
    }

    public void setName(String name) {  // setter: ghi
        this.name = name;
    }

    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
}

Student s = new Student();
s.setName("An");
System.out.println(s.getName());
```

IntelliJ sinh getter và setter bằng Alt + Insert. Trong dự án Spring, thư viện **Lombok** sinh tự động bằng `@Getter`, `@Setter`.

Getter và setter "trơn" như trên chưa bảo vệ được gì nhiều. Giá trị thật đến khi thêm logic vào chúng, hoặc **bỏ bớt** chúng.

---

## 3.4 Kiểm tra dữ liệu trong setter

```java
public void setAge(int age) {
    if (age < 0 || age > 150) {
        throw new IllegalArgumentException("Tuổi không hợp lệ: " + age);
    }
    this.age = age;
}

public void setEmail(String email) {
    if (email == null || !email.contains("@")) {
        throw new IllegalArgumentException("Email không hợp lệ");
    }
    this.email = email.strip().toLowerCase();       // chuẩn hóa luôn
}
```

Getter cũng có thể tính toán thay vì trả field có sẵn:

```java
public int getAge() {
    return Period.between(birthDate, LocalDate.now()).getYears();
}
```

Bên ngoài vẫn gọi `getAge()` như cũ, không biết tuổi được lưu hay được tính. Đây chính là lợi ích "thay đổi bên trong tự do".

Constructor nên dùng chung logic kiểm tra với setter, để object tạo ra cũng hợp lệ:

```java
public Student(String name, int age) {
    setName(name);
    setAge(age);
}
```

---

## 3.5 Quy ước đặt tên JavaBeans

| Field | Getter | Setter |
|---|---|---|
| `String name` | `getName()` | `setName(String)` |
| `int age` | `getAge()` | `setAge(int)` |
| `boolean active` | `isActive()` | `setActive(boolean)` |
| `Boolean verified` | `getVerified()` | `setVerified(Boolean)` |

Quy ước này quan trọng vì **nhiều framework dựa vào tên method**:

- Jackson đổi object thành JSON dựa trên getter: `getName()` thành khóa `"name"`.
- Spring gán cấu hình vào object qua setter.
- JPA và Hibernate, Thymeleaf, các thư viện mapping đều theo quy ước này.

Đặt sai tên như `getname()` hoặc `fetchName()` thì framework không nhận ra.

---

## 3.6 Không phải field nào cũng cần setter

Sinh getter và setter cho mọi field theo phản xạ là thói quen **xấu**: nó phá vỡ đóng gói.

```java
public class Account {
    private final String accountNumber;     // không bao giờ đổi: không setter
    private double balance;                 // không cho gán thẳng: không setter

    public Account(String accountNumber) {
        this.accountNumber = accountNumber;
    }

    public String getAccountNumber() { return accountNumber; }
    public double getBalance() { return balance; }

    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Số tiền phải dương");
        balance += amount;
    }

    public void withdraw(double amount) {
        if (amount > balance) throw new IllegalStateException("Không đủ số dư");
        balance -= amount;
    }
}
```

- `accountNumber`: chỉ đọc, gán một lần trong constructor.
- `balance`: chỉ đổi qua `deposit` và `withdraw` có ý nghĩa nghiệp vụ, không có `setBalance`.

### Trả về collection an toàn

Getter trả về list nội bộ cho phép bên ngoài sửa list đó, phá vỡ đóng gói:

```java
public List<String> getCourses() {
    return courses;                             // bên ngoài gọi getCourses().clear() được
}

public List<String> getCourses() {
    return Collections.unmodifiableList(courses);   // chỉ đọc
}

public List<String> getCourses() {
    return List.copyOf(courses);                    // bản sao chỉ đọc, Java 10
}

public void addCourse(String c) { courses.add(c); }   // thêm qua method có kiểm soát
```

---

## 3.7 Tell, don't ask

Nguyên tắc **tell, don't ask**: hãy **bảo** object làm việc, đừng **hỏi** dữ liệu ra rồi tự làm bên ngoài.

```java
// hỏi: logic nghiệp vụ nằm ngoài Account
if (account.getBalance() >= amount) {
    account.setBalance(account.getBalance() - amount);
}

// bảo: Account tự biết cách rút tiền
account.withdraw(amount);
```

Khi logic nằm trong object, mọi nơi dùng đều được kiểm tra giống nhau, và chỉ cần sửa một chỗ.

Class chỉ có field với getter và setter, không có hành vi gì, gọi là **anemic model**. Nó phù hợp cho DTO chuyển dữ liệu, nhưng với object nghiệp vụ thì nên đặt logic vào trong class.

---

## 3.8 Câu hỏi ôn tập

1. Đóng gói là gì? Nêu bốn lợi ích.
2. Field `public` gây ra những vấn đề gì?
3. Viết setter cho `age` từ chối giá trị âm.
4. Vì sao getter có thể tính toán thay vì trả về field có sẵn?
5. Field `boolean active` thì getter tên gì? Vì sao tên quan trọng?
6. Vì sao không nên sinh setter cho mọi field?
7. Getter trả về list nội bộ gây vấn đề gì? Sửa thế nào?
8. Nguyên tắc tell, don't ask là gì? Cho ví dụ.
