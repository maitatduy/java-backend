# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi biên dịch thường gặp](#53-lỗi-biên-dịch-thường-gặp)
4. [Chạy bằng dòng lệnh](#54-chạy-bằng-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.javacore.variables`, chia thành hai package con:

- `theory` chứa code gõ lại lý thuyết, mỗi file ứng với một ghi chú.
- `exercises` chứa lời giải bài tập ở mục 5.5, mỗi bài một file.

```text
src/main/java/com/backend/javacore/
├── introduction/
└── variables/
    ├── theory/
    │   ├── VariableDeclaration.java
    │   ├── VariableTypes.java
    │   ├── VariableScope.java
    │   ├── DefaultValues.java
    │   └── FinalAndVar.java
    └── exercises/
        ├── Ex01SwapValues.java
        ├── Ex02NamingConvention.java
        ├── Ex03CountObjects.java
        ├── Ex04InstanceVsStatic.java
        ├── Ex05Scope.java
        ├── Ex06Shadowing.java
        ├── Ex07DefaultValues.java
        ├── Ex08FinalList.java
        └── Ex09VarBytecode.java
```

Quy tắc đặt tên và tổ chức:

- Tên package chỉ dùng chữ thường và phải bắt đầu bằng chữ cái, nên không đặt được `01variables`. Số thứ tự chỉ dùng cho thư mục `docs`.
- File bài tập bắt đầu bằng `Ex01` tới `Ex09` theo đúng số bài, để IDE xếp đúng thứ tự và nhìn tên là biết bài nào.
- Dòng đầu mỗi file khai báo package đầy đủ, ví dụ `package com.backend.javacore.variables.theory;` hoặc `package com.backend.javacore.variables.exercises;`.
- Mỗi file có method `main` riêng để chạy độc lập.

Bài 3 và bài 4 cùng dùng class `Product`. Hãy tách nó thành file `Product.java` riêng trong `exercises`, hai bài đều dùng chung được mà không phải import.

---

## 5.2 Nội dung từng file

Bảng dưới đây mô tả các file trong package `theory`.

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `VariableDeclaration.java` | Ghi chú 1 | Khai báo, khởi tạo, gán lại, nhiều biến trên một dòng, biểu thức `a = a + 1` |
| `VariableTypes.java` | Ghi chú 2 | Một class có biến static đếm số object, biến instance, method có tham số và biến cục bộ |
| `VariableScope.java` | Ghi chú 3 | Phạm vi khối `if`, `for`, shadowing trong constructor, sửa bằng `this` |
| `DefaultValues.java` | Ghi chú 3 | In giá trị mặc định của field thuộc mọi kiểu primitive và một field `String` |
| `FinalAndVar.java` | Ghi chú 4 | Hằng số `static final`, `final` với `List`, blank final, các cách dùng `var` |

Gợi ý khi viết:

- In kết quả ra màn hình kèm mô tả, ví dụ `System.out.println("count sau khi gán lại = " + count);`, để khi chạy lại sau này vẫn hiểu đang xem gì.
- Những dòng gây lỗi biên dịch, hãy viết ra để thử, sau đó **comment lại** kèm thông báo lỗi. File vẫn biên dịch được và bạn có sẵn ví dụ để ôn.

```java
// int x;
// System.out.println(x);   // lỗi: variable x might not have been initialized
```

---

## 5.3 Lỗi biên dịch thường gặp

| Thông báo lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `cannot find symbol` | Dùng biến chưa khai báo, sai chính tả, hoặc dùng ngoài phạm vi | Kiểm tra tên và vị trí khai báo |
| `variable x is already defined` | Khai báo trùng tên trong cùng phạm vi hoặc phạm vi lồng nhau | Đổi tên hoặc bỏ khai báo thừa |
| `variable x might not have been initialized` | Đọc biến cục bộ chưa chắc chắn được gán | Gán giá trị ban đầu hoặc gán ở mọi nhánh |
| `cannot assign a value to final variable x` | Gán lại biến `final` | Bỏ `final` nếu thật sự cần đổi, hoặc dùng biến mới |
| `incompatible types` | Gán giá trị sai kiểu | Dùng đúng kiểu hoặc ép kiểu phù hợp |
| `non-static variable cannot be referenced from a static context` | Dùng biến instance trong method static như `main` | Tạo object rồi truy cập qua object |
| `cannot infer type for local variable` | Dùng `var` không có giá trị hoặc gán `null` | Gán giá trị cụ thể hoặc viết tên kiểu |

Lỗi `non-static variable cannot be referenced from a static context` là lỗi người mới gặp nhiều nhất:

```java
public class Counter {
    int count = 0;

    public static void main(String[] args) {
        count++;                       // lỗi: main là static, không có object nào
        Counter c = new Counter();
        c.count++;                     // đúng
    }
}
```

---

## 5.4 Chạy bằng dòng lệnh

Giống phần 00-introduction, chạy từ thư mục gốc của `01-java-core`:

```powershell
javac -d out src/main/java/com/backend/javacore/variables/theory/*.java
java -cp out com.backend.javacore.variables.theory.VariableDeclaration
```

Hoặc chạy thẳng một file nguồn:

```powershell
java src/main/java/com/backend/javacore/variables/theory/VariableDeclaration.java
```

Thử nhanh trong `jshell` mà không cần tạo file:

```text
jshell
int a = 5
a = a + 1
var name = "Duy"
final int MAX = 3
MAX = 4
/exit
```

---

## 5.5 Bài tập

1. **Hoán đổi giá trị:** khai báo `int a = 3, b = 7`, hoán đổi giá trị của `a` và `b` bằng một biến tạm. Sau đó thử làm lại mà không dùng biến tạm.
2. **Đặt tên:** đổi tên các biến sau theo đúng quy ước: `TotalPrice`, `max_size` dùng làm hằng số, `x` lưu số ngày còn lại, `flag` cho biết người dùng đã xác thực.
3. **Đếm object:** viết class `Product` có biến static `totalProducts` tăng mỗi khi tạo object mới. Tạo ba sản phẩm và in tổng.
4. **Phân biệt instance và static:** trong class `Product`, thêm field instance `name`. Tạo hai object, sửa `name` của object thứ nhất, in `name` của cả hai. Sau đó sửa `totalProducts` qua object thứ nhất và in qua object thứ hai. Giải thích kết quả.
5. **Phạm vi:** viết một method có biến khai báo trong `if` và thử dùng nó bên ngoài `if`. Ghi lại thông báo lỗi.
6. **Shadowing:** viết constructor `Account(String owner)` với lệnh `owner = owner;`, in field `owner` sau khi tạo object. Sửa bằng `this` và so sánh kết quả.
7. **Giá trị mặc định:** tạo class có field thuộc đủ 8 kiểu primitive và một field `String`, không gán gì, in tất cả ra màn hình.
8. **final và List:** khai báo `final List<String> cart = new ArrayList<>();`, thêm ba phần tử, thử gán `cart` sang danh sách mới. Sau đó đổi sang `List.of` và thử gọi `add`. Ghi lại khác biệt giữa lỗi biên dịch và lỗi lúc chạy.
9. **var:** viết lại một đoạn code bất kỳ dùng `var`, sau đó dùng `javap -c` so sánh bytecode với bản viết tên kiểu đầy đủ.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Ba loại biến trong Java, mỗi loại nằm ở đâu trong bộ nhớ và sống bao lâu.
- Vì sao biến cục bộ phải gán trước khi dùng còn field thì không.
- `final` với biến tham chiếu khóa cái gì và không khóa cái gì.
- `var` suy ra kiểu lúc nào và vì sao Java vẫn là ngôn ngữ kiểu tĩnh.
