# 2. Package và import

## Mục lục

1. [Package là gì](#21-package-là-gì)
2. [Khai báo package](#22-khai-báo-package)
3. [Quy tắc đặt tên package](#23-quy-tắc-đặt-tên-package)
4. [import](#24-import)
5. [Trùng tên class](#25-trùng-tên-class)
6. [static import](#26-static-import)
7. [Tổ chức package trong dự án backend](#27-tổ-chức-package-trong-dự-án-backend)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Package là gì

**Package** là nhóm các class liên quan, giống thư mục chứa file. Package giúp:

- **Tổ chức code**: class cùng chức năng nằm cùng chỗ.
- **Tránh trùng tên**: có thể có hai class `Date` ở `java.util` và `java.sql`.
- **Kiểm soát truy cập**: mức truy cập mặc định giới hạn trong package.

Một số package quen thuộc của JDK:

| Package | Chứa |
|---|---|
| `java.lang` | `String`, `Math`, `Integer`, `Object`, `System` |
| `java.util` | `List`, `ArrayList`, `Map`, `Scanner`, `Arrays` |
| `java.io`, `java.nio.file` | Đọc ghi file |
| `java.time` | `LocalDate`, `LocalDateTime`, `Duration` |
| `java.util.function` | `Function`, `Predicate`, `Supplier` |

---

## 2.2 Khai báo package

Dòng `package` phải là **câu lệnh đầu tiên** trong file, chỉ đứng sau comment:

```java
package com.backend.javacore.encapsulation.theory;

public class Account { }
```

Cấu trúc thư mục **phải khớp** với tên package:

```text
src/main/java/
└── com/backend/javacore/encapsulation/theory/
    └── Account.java
```

- Tên đầy đủ của class, gọi là **fully qualified name**, là `com.backend.javacore.encapsulation.theory.Account`.
- File không có dòng `package` nằm trong **default package**, chỉ nên dùng khi thử nghiệm nhanh. Class trong default package không import được từ package khác.

---

## 2.3 Quy tắc đặt tên package

- Toàn **chữ thường**, không dấu gạch ngang: `com.backend.order`, không viết `com.Backend.Order` hay `com.back-end`.
- Bắt đầu bằng **tên miền đảo ngược** của tổ chức để đảm bảo duy nhất: công ty `shop.vn` dùng `vn.shop`.
- Mỗi phần phải là định danh hợp lệ: không bắt đầu bằng chữ số, không trùng từ khóa. Vì thế không đặt được `01loops`, `class`, `int`.
- Thường ngắn gọn, một từ mỗi phần: `service`, `repository`, `dto`.

---

## 2.4 import

Dùng class ở package khác phải viết tên đầy đủ, hoặc `import` một lần ở đầu file:

```java
package com.backend.app;

import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;

public class App {
    List<String> names = new ArrayList<>();
    LocalDate today = LocalDate.now();
}
```

Không import thì phải viết dài:

```java
java.util.List<String> names = new java.util.ArrayList<>();
```

Quy tắc:

| Trường hợp | Có cần import |
|---|---|
| Class trong `java.lang` như `String`, `Math` | Không |
| Class cùng package | Không |
| Class ở package khác, kể cả package con | Có |

### import dấu sao

```java
import java.util.*;         // mọi class trong java.util
```

- `*` chỉ lấy class trong **đúng package đó**, không lấy package con. `import java.util.*` không import `java.util.function.Function`.
- Không làm chương trình chậm hay nặng hơn, vì import chỉ là chỉ dẫn cho trình biên dịch.
- Nhiều team vẫn tránh `*` vì khó biết class đến từ đâu và dễ trùng tên. IntelliJ tự quản lý import, nên cứ để IDE làm.

Thứ tự trong file: `package`, rồi các `import`, rồi khai báo class.

---

## 2.5 Trùng tên class

```java
import java.util.Date;
import java.sql.Date;       // lỗi: a type with the same simple name Date is already defined
```

Cách xử lý: import một class, class còn lại viết tên đầy đủ:

```java
import java.util.Date;

Date now = new Date();
java.sql.Date sqlDate = java.sql.Date.valueOf("2024-01-15");
```

Import cụ thể thắng import `*`: có `import java.util.*;` và `import java.sql.Date;` thì `Date` là `java.sql.Date`.

---

## 2.6 static import

Import thành viên `static` để dùng không cần tên class:

```java
import static java.lang.Math.PI;
import static java.lang.Math.sqrt;

double area = PI * r * r;
double d = sqrt(2);
```

Dùng nhiều trong test với JUnit và AssertJ:

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

assertEquals(4, calc.add(2, 2));
```

Không nên lạm dụng trong code thường: `max(a, b)` không cho biết method đến từ `Math` hay từ class nào khác.

---

## 2.7 Tổ chức package trong dự án backend

Hai cách phổ biến:

### Theo tầng, package by layer

```text
com.shop
├── controller/   OrderController, UserController
├── service/      OrderService, UserService
├── repository/   OrderRepository, UserRepository
└── model/        Order, User
```

### Theo tính năng, package by feature

```text
com.shop
├── order/   OrderController, OrderService, OrderRepository, Order
└── user/    UserController, UserService, UserRepository, User
```

| | Theo tầng | Theo tính năng |
|---|---|---|
| Dễ hiểu với người mới | Có | Vừa |
| Thay đổi một tính năng | Sửa nhiều package | Sửa một package |
| Dùng mức truy cập mặc định để giấu | Khó | Dễ |
| Phù hợp | Dự án nhỏ, bài học | Dự án vừa và lớn |

Trong repo học tập này, code được tổ chức theo chủ đề: `com.backend.javacore.loops`, `com.backend.javacore.arrays`, giống cách theo tính năng.

---

## 2.8 Câu hỏi ôn tập

1. Nêu ba lợi ích của package.
2. Dòng `package` phải đặt ở đâu? Thư mục chứa file phải thế nào?
3. Vì sao không đặt được package tên `01loops`?
4. Những class nào dùng được mà không cần import?
5. `import java.util.*` có import `java.util.function.Function` không?
6. Import `*` có làm chương trình chậm hơn không?
7. Dùng cả `java.util.Date` và `java.sql.Date` trong một file thế nào?
8. static import là gì? Khi nào nên dùng?
9. So sánh tổ chức package theo tầng và theo tính năng.
