# 2. Kiểu tham chiếu

## Mục lục

1. [Kiểu tham chiếu là gì](#21-kiểu-tham-chiếu-là-gì)
2. [Giá trị null](#22-giá-trị-null)
3. [Gán biến tham chiếu](#23-gán-biến-tham-chiếu)
4. [So sánh primitive và tham chiếu](#24-so-sánh-primitive-và-tham-chiếu)
5. [So sánh bằng == và equals](#25-so-sánh-bằng--và-equals)
6. [String](#26-string)
7. [Mảng](#27-mảng)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Kiểu tham chiếu là gì

Mọi kiểu không thuộc 8 kiểu primitive đều là **kiểu tham chiếu**: `String`, mảng, các class có sẵn như `ArrayList`, `LocalDate`, các class tự viết, interface, enum, record.

Biến kiểu tham chiếu **không chứa object**. Nó chỉ chứa **tham chiếu**, có thể hiểu là địa chỉ để tìm tới object nằm trên Heap.

```java
int age = 20;                  // biến chứa luôn giá trị 20
String name = "Duy";           // biến chứa tham chiếu tới object String "Duy"
Person p = new Person();       // biến chứa tham chiếu tới object Person
```

Hình dung:

- Biến primitive giống một **chiếc hộp đựng đồ**.
- Biến tham chiếu giống một **tờ giấy ghi địa chỉ nhà**. Tờ giấy không phải ngôi nhà, nhưng nhờ nó mà tìm được ngôi nhà.

Kích thước của biến tham chiếu là cố định, thường 4 hoặc 8 byte tùy JVM, bất kể object nó trỏ tới lớn hay nhỏ.

---

## 2.2 Giá trị null

**`null`** là giá trị đặc biệt nghĩa là biến **không trỏ tới object nào**.

```java
String name = null;
System.out.println(name);           // in ra: null
System.out.println(name.length());  // NullPointerException
```

- Chỉ kiểu tham chiếu mới nhận được `null`. Viết `int x = null;` sẽ lỗi biên dịch.
- Field kiểu tham chiếu chưa được gán có giá trị mặc định là `null`.
- Gọi method hoặc truy cập field qua biến đang là `null` sẽ gây **`NullPointerException`**, lỗi runtime phổ biến nhất trong Java.

Cách phòng tránh:

- Khởi tạo biến ngay khi khai báo nếu có thể.
- Kiểm tra trước khi dùng: `if (name != null)`.
- So sánh chuỗi theo kiểu `"admin".equals(role)` thay vì `role.equals("admin")`. Cách đầu không bao giờ lỗi khi `role` là `null`.
- Dùng `Optional` cho giá trị trả về có thể vắng mặt, sẽ học ở phần sau.

---

## 2.3 Gán biến tham chiếu

Gán biến tham chiếu **chỉ sao chép tham chiếu**, không sao chép object. Sau khi gán, hai biến cùng trỏ tới **một object**.

```java
int a = 10;
int b = a;
b = 20;
System.out.println(a);   // 10: a và b là hai giá trị độc lập

int[] x = {1, 2, 3};
int[] y = x;
y[0] = 100;
System.out.println(x[0]);   // 100: x và y cùng trỏ một mảng
```

Đây là nguồn gốc của rất nhiều lỗi khó hiểu ở người mới: tưởng đã tạo bản sao, nhưng thực ra đang sửa chung một object. Muốn có bản sao độc lập phải tạo object mới, ví dụ `x.clone()` với mảng hoặc `new ArrayList<>(list)` với danh sách.

Cũng vì lý do này, khi truyền object vào method, method sửa nội dung object thì nơi gọi sẽ thấy thay đổi. Chi tiết đã có trong ghi chú bộ nhớ của phần 00-introduction.

---

## 2.4 So sánh primitive và tham chiếu

| Tiêu chí | Primitive | Tham chiếu |
|---|---|---|
| **Biến lưu gì** | Giá trị thật | Địa chỉ của object |
| **Số lượng kiểu** | 8, cố định | Không giới hạn, tự định nghĩa được |
| **Giá trị mặc định của field** | `0`, `0.0`, `false`, `'\u0000'` | `null` |
| **Nhận null** | Không | Có |
| **Có method** | Không | Có |
| **Phép gán** | Sao chép giá trị | Sao chép tham chiếu |
| **So sánh `==`** | So sánh giá trị | So sánh xem có cùng object không |
| **Nơi lưu object** | Không có object | Heap |
| **Dùng với generic, Collection** | Không, phải dùng wrapper | Có |

---

## 2.5 So sánh bằng == và equals

Đây là kiến thức bắt buộc phải nắm và gần như luôn xuất hiện khi phỏng vấn.

- **`==` với primitive:** so sánh **giá trị**.
- **`==` với tham chiếu:** so sánh **địa chỉ**, tức hai biến có trỏ tới **cùng một object** hay không.
- **`equals`:** so sánh **nội dung** theo cách class đó định nghĩa.

```java
String a = new String("Java");
String b = new String("Java");

a == b;         // false: hai object khác nhau
a.equals(b);    // true: nội dung giống nhau
```

Quy tắc thực hành:

- Primitive: dùng `==`.
- Object, gồm `String` và wrapper như `Integer`: dùng `equals`.

Lưu ý: class tự viết nếu không ghi đè `equals` thì `equals` mặc định hoạt động giống `==`. Cách ghi đè `equals` và `hashCode` sẽ học ở phần lập trình hướng đối tượng.

---

## 2.6 String

`String` là kiểu tham chiếu được dùng nhiều nhất. Java có vài cơ chế riêng cho `String`:

**Literal riêng:** có thể tạo `String` bằng nháy kép mà không cần `new`.

```java
String s1 = "Hello";
```

**Bất biến**, tiếng Anh là immutable: sau khi tạo, nội dung `String` không bao giờ thay đổi. Các method như `toUpperCase`, `concat`, `replace` đều **trả về object mới**.

```java
String s = "java";
s.toUpperCase();
System.out.println(s);       // java: s không đổi
s = s.toUpperCase();
System.out.println(s);       // JAVA: s trỏ sang object mới
```

**String Pool:** các literal giống nhau dùng chung một object trong pool trên Heap. Điều này an toàn chính vì `String` bất biến.

```java
String a = "Java";
String b = "Java";
String c = new String("Java");

a == b;        // true: cùng object trong pool
a == c;        // false: c là object mới
a.equals(c);   // true
```

**Toán tử `+` nối chuỗi:** khi một vế là `String`, vế còn lại được chuyển thành chuỗi.

```java
"Tổng: " + 1 + 2;    // "Tổng: 12": nối từ trái sang phải
"Tổng: " + (1 + 2);  // "Tổng: 3"
1 + 2 + " là tổng";  // "3 là tổng"
```

Nối chuỗi nhiều lần trong vòng lặp nên dùng `StringBuilder` để tránh tạo quá nhiều object trung gian. `String` sẽ có một phần riêng trong lộ trình.

---

## 2.7 Mảng

**Mảng** là kiểu tham chiếu chứa nhiều phần tử **cùng kiểu**, số phần tử cố định khi tạo.

```java
int[] scores = new int[3];          // {0, 0, 0}: phần tử nhận giá trị mặc định
int[] primes = {2, 3, 5, 7};        // khởi tạo kèm giá trị
String[] names = new String[2];     // {null, null}

System.out.println(primes.length);  // 4
System.out.println(primes[0]);      // 2
```

- Mảng luôn là object nằm trên Heap, kể cả mảng các số `int`.
- Phần tử mảng tự nhận giá trị mặc định giống field: `0`, `false`, `null`.
- Chỉ số bắt đầu từ 0. Truy cập ngoài phạm vi gây `ArrayIndexOutOfBoundsException`.
- `length` là thuộc tính, không phải method, nên không có cặp ngoặc tròn phía sau.

Mảng sẽ được học kỹ ở phần riêng.

---

## 2.8 Câu hỏi ôn tập

1. Biến kiểu tham chiếu lưu gì? Object thật nằm ở đâu?
2. `null` là gì? Kiểu primitive có nhận `null` được không?
3. Sau `int[] y = x; y[0] = 100;` thì `x[0]` bằng bao nhiêu? Vì sao?
4. Phân biệt `==` và `equals` khi so sánh hai `String`.
5. Vì sao `"admin".equals(role)` an toàn hơn `role.equals("admin")`?
6. Sau `String s = "java"; s.toUpperCase();` thì `s` có giá trị gì? Vì sao?
7. `"Tổng: " + 1 + 2` cho kết quả gì?
8. Phần tử của `new String[3]` có giá trị gì?
