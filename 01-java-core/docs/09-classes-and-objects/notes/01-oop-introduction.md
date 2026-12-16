# 1. Lập trình hướng đối tượng

## Mục lục

1. [Vì sao cần OOP](#11-vì-sao-cần-oop)
2. [Class và object](#12-class-và-object)
3. [Trạng thái và hành vi](#13-trạng-thái-và-hành-vi)
4. [Bốn trụ cột của OOP](#14-bốn-trụ-cột-của-oop)
5. [Mô hình hóa một bài toán](#15-mô-hình-hóa-một-bài-toán)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao cần OOP

Giả sử cần quản lý sinh viên chỉ bằng mảng và method `static`:

```java
String[] names = new String[100];
int[] ages = new int[100];
double[] gpas = new double[100];

static void printStudent(String[] names, int[] ages, double[] gpas, int i) { ... }
```

Vấn đề:

- Dữ liệu của **một** sinh viên nằm rải rác ở ba mảng, chỉ nối với nhau bằng chỉ số.
- Thêm một thông tin mới như email phải sửa mọi method.
- Ai cũng sửa trực tiếp được `gpas[i] = -5`, không có gì bảo vệ.
- Code lớn dần sẽ rất khó hiểu và khó bảo trì.

**Lập trình hướng đối tượng**, tiếng Anh là Object Oriented Programming, viết tắt OOP, gom **dữ liệu và các thao tác trên dữ liệu đó** vào một đơn vị gọi là **object**:

```java
Student s = new Student("An", 20, 3.5);
s.print();
```

---

## 1.2 Class và object

| Khái niệm | Ý nghĩa | Ví dụ đời thường |
|---|---|---|
| **Class** | Bản thiết kế, mô tả object có gì và làm được gì | Bản vẽ ngôi nhà |
| **Object** | Một thực thể cụ thể được tạo từ class | Một ngôi nhà thật xây theo bản vẽ |

```java
class Student {                     // class: bản thiết kế
    String name;
    int age;
}

Student an = new Student();         // object 1
Student binh = new Student();       // object 2, độc lập với object 1
```

- Một class tạo được **nhiều** object.
- Mỗi object có **dữ liệu riêng**: `an.name` và `binh.name` là hai giá trị khác nhau.
- Object còn được gọi là **instance**, thể hiện của class. Tạo object còn gọi là **khởi tạo**, tiếng Anh là instantiate.
- Class cũng là một **kiểu dữ liệu**: `Student` là kiểu của biến `an`, giống `String` là kiểu của chuỗi.

---

## 1.3 Trạng thái và hành vi

Mỗi object có:

| Thành phần | Trong Java | Ví dụ với `BankAccount` |
|---|---|---|
| Trạng thái, state | **Field**, còn gọi là thuộc tính | `owner`, `balance` |
| Hành vi, behavior | **Method** | `deposit`, `withdraw`, `getBalance` |
| Định danh, identity | Địa chỉ trong bộ nhớ | Hai tài khoản cùng số dư vẫn là hai object khác nhau |

```java
class BankAccount {
    String owner;           // trạng thái
    double balance;

    void deposit(double amount) {       // hành vi thay đổi trạng thái
        balance += amount;
    }
}
```

Nguyên tắc: method nên **làm việc với chính dữ liệu của object**. Thay vì code bên ngoài tự tính `acc.balance += 100`, hãy gọi `acc.deposit(100)` để object tự quản lý trạng thái của mình.

---

## 1.4 Bốn trụ cột của OOP

| Trụ cột | Ý tưởng | Học ở phần |
|---|---|---|
| **Đóng gói**, encapsulation | Giấu dữ liệu, chỉ cho truy cập qua method có kiểm soát | 10-encapsulation |
| **Kế thừa**, inheritance | Class con dùng lại và mở rộng class cha | 11-inheritance |
| **Đa hình**, polymorphism | Một lời gọi, nhiều cách thực hiện tùy object thật | 12-polymorphism |
| **Trừu tượng**, abstraction | Chỉ lộ ra "làm được gì", giấu "làm thế nào" | 13-abstraction-and-interfaces |

Phần này tập trung vào nền móng: class, object, field, method, constructor. Bốn trụ cột sẽ được học lần lượt ở các phần tiếp theo.

---

## 1.5 Mô hình hóa một bài toán

Cách tìm class từ mô tả bài toán:

1. Gạch chân các **danh từ** quan trọng: đó là ứng viên cho class hoặc field.
2. Gạch chân các **động từ**: đó là ứng viên cho method.
3. Danh từ có dữ liệu và hành vi riêng thì thành class. Danh từ chỉ là một giá trị thì thành field.

Ví dụ: "**Khách hàng** đặt **đơn hàng** gồm nhiều **sản phẩm**. Mỗi sản phẩm có **tên** và **giá**. Đơn hàng **tính tổng tiền** và có thể **hủy**."

| Class | Field | Method |
|---|---|---|
| `Customer` | `name`, `email` | `placeOrder` |
| `Product` | `name`, `price` | |
| `Order` | `customer`, `items`, `status` | `total`, `cancel` |

Trong code backend thực tế, các class kiểu này gọi là **domain model** hoặc **entity**, sau này sẽ ánh xạ thành bảng trong database khi học JPA.

Biểu diễn class bằng sơ đồ UML đơn giản:

```text
+----------------------+
| Order                |
+----------------------+
| customer: Customer   |
| items: List<Product> |
| status: String       |
+----------------------+
| total(): double      |
| cancel(): void       |
+----------------------+
```

---

## 1.6 Câu hỏi ôn tập

1. Nêu ba vấn đề khi quản lý dữ liệu bằng nhiều mảng song song.
2. Class và object khác nhau thế nào? Cho ví dụ đời thường.
3. Một class tạo được bao nhiêu object? Các object có dùng chung dữ liệu không?
4. Trạng thái và hành vi của object tương ứng với gì trong Java?
5. Vì sao nên gọi `acc.deposit(100)` thay vì `acc.balance += 100`?
6. Kể tên bốn trụ cột của OOP và ý tưởng của từng trụ cột.
7. Tìm các class, field, method trong mô tả: "Thư viện có nhiều sách, độc giả mượn và trả sách".
