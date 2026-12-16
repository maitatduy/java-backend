# 1. Access modifier

## Mục lục

1. [Access modifier là gì](#11-access-modifier-là-gì)
2. [Bốn mức truy cập](#12-bốn-mức-truy-cập)
3. [private](#13-private)
4. [Mặc định](#14-mặc-định)
5. [protected](#15-protected)
6. [public](#16-public)
7. [Modifier cho class](#17-modifier-cho-class)
8. [Chọn mức truy cập nào](#18-chọn-mức-truy-cập-nào)
9. [Câu hỏi ôn tập](#19-câu-hỏi-ôn-tập)

---

## 1.1 Access modifier là gì

**Access modifier**, tiếng Việt là bổ từ truy cập, quy định **code ở đâu được dùng** một class, field, method hay constructor.

```java
public class BankAccount {
    private double balance;         // chỉ code trong BankAccount dùng được
    public void deposit(double x) { // ai cũng gọi được
        balance += x;
    }
}
```

Access modifier được kiểm tra **lúc biên dịch**. Truy cập sai báo lỗi ngay, ví dụ `balance has private access in BankAccount`.

Mục đích là **giới hạn những gì bên ngoài thấy được**, để có thể thay đổi bên trong mà không làm hỏng code khác.

---

## 1.2 Bốn mức truy cập

| Modifier | Cùng class | Cùng package | Class con ở package khác | Mọi nơi |
|---|---|---|---|---|
| `private` | Có | Không | Không | Không |
| Mặc định, không ghi gì | Có | Có | Không | Không |
| `protected` | Có | Có | Có | Không |
| `public` | Có | Có | Có | Có |

Thứ tự từ hẹp tới rộng: `private` < mặc định < `protected` < `public`.

Mặc định còn được gọi là **package-private**. Không có từ khóa `default` cho mức này. Từ khóa `default` dùng cho method trong interface, là chuyện khác.

---

## 1.3 private

Chỉ dùng được **bên trong chính class đó**:

```java
public class Account {
    private double balance;

    private boolean isValid(double amount) {
        return amount > 0;
    }

    public void deposit(double amount) {
        if (isValid(amount)) balance += amount;
    }
}

Account a = new Account();
a.balance = -100;       // lỗi: balance has private access in Account
a.isValid(5);           // lỗi
```

- Field gần như **luôn** là `private`.
- Method hỗ trợ nội bộ, gọi là helper method, nên là `private`.
- Constructor `private` ngăn tạo object từ bên ngoài, dùng cho class tiện ích như `Math` và cho mẫu Singleton.

`private` giới hạn theo **class**, không theo object. Một object được đọc field `private` của object khác **cùng class**:

```java
public boolean sameBalance(Account other) {
    return this.balance == other.balance;   // hợp lệ
}
```

---

## 1.4 Mặc định

Không ghi modifier nào thì chỉ dùng được trong **cùng package**:

```java
package com.shop.order;

class OrderValidator {          // chỉ class trong com.shop.order dùng được
    boolean check(Order o) { ... }
}
```

Mức này hữu ích để giấu các class phụ trợ bên trong một package, chỉ để lộ ra một vài class `public`.

Chú ý: package con **không** được tính là cùng package. `com.shop.order.internal` và `com.shop.order` là hai package khác nhau hoàn toàn.

---

## 1.5 protected

Dùng được trong **cùng package** và trong **class con** ở package khác:

```java
package com.zoo.animal;
public class Animal {
    protected String name;
    protected void makeSound() { }
}

package com.zoo.pets;
public class Dog extends Animal {
    void bark() {
        name = "Rex";           // được, Dog là class con
        makeSound();            // được
    }
}
```

Mức này dành cho thiết kế kế thừa: class cha cho phép class con tùy biến một phần. Chi tiết ở phần 11-inheritance.

Chú ý `protected` rộng hơn mặc định, vì nó **bao gồm** cả cùng package.

---

## 1.6 public

Dùng được **ở mọi nơi**. Đây là phần "giao diện" của class với thế giới bên ngoài, gọi là **public API**:

```java
public class Calculator {
    public int add(int a, int b) { return a + b; }
}
```

Mọi thứ `public` là một **cam kết**: đổi tên hoặc xóa đi sẽ làm hỏng code của người khác đang dùng. Vì vậy chỉ để `public` những gì thật sự cần.

---

## 1.7 Modifier cho class

Class cấp cao nhất, tức không nằm trong class khác, chỉ có **hai** lựa chọn:

| Modifier | Ý nghĩa |
|---|---|
| `public` | Dùng được ở mọi nơi, tên file phải trùng tên class |
| Mặc định | Chỉ dùng trong cùng package |

```java
private class A { }        // lỗi: modifier private not allowed here
protected class B { }      // lỗi
```

Class lồng trong class khác, gọi là nested class, có thể dùng cả bốn mức.

Một method `public` trong class không `public` vẫn chỉ dùng được trong package, vì bên ngoài không thấy class.

---

## 1.8 Chọn mức truy cập nào

Nguyên tắc: **bắt đầu từ hẹp nhất, chỉ mở rộng khi cần**.

| Thành phần | Thường dùng |
|---|---|
| Field | `private` |
| Hằng số dùng chung | `public static final` |
| Method nội bộ | `private` |
| Method là chức năng của class | `public` |
| Method cho class con tùy biến | `protected` |
| Class phụ trợ trong package | Mặc định |
| Constructor của class tiện ích | `private` |

Trong Spring Boot, các class `@Service`, `@Controller` thường `public`, field inject `private final`, method helper `private`.

---

## 1.9 Câu hỏi ôn tập

1. Liệt kê bốn mức truy cập từ hẹp tới rộng.
2. Mức truy cập mặc định còn gọi là gì? Có từ khóa nào cho nó không?
3. Object A có đọc được field `private` của object B cùng class không?
4. `protected` và mặc định khác nhau thế nào?
5. Package con có được coi là cùng package không?
6. Class cấp cao nhất được dùng những modifier nào?
7. Vì sao constructor của `Math` là `private`?
8. Vì sao nên chọn mức truy cập hẹp nhất có thể?
