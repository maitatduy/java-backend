# 2. Các method của String

## Mục lục

1. [Độ dài và truy cập ký tự](#21-độ-dài-và-truy-cập-ký-tự)
2. [Tìm kiếm](#22-tìm-kiếm)
3. [Cắt chuỗi](#23-cắt-chuỗi)
4. [Đổi chữ hoa, cắt khoảng trắng, thay thế](#24-đổi-chữ-hoa-cắt-khoảng-trắng-thay-thế)
5. [Tách và nối](#25-tách-và-nối)
6. [So sánh thứ tự](#26-so-sánh-thứ-tự)
7. [Method mới từ Java 11](#27-method-mới-từ-java-11)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Độ dài và truy cập ký tự

Chỉ số của chuỗi bắt đầu từ `0`, giống mảng:

```text
"Hello"
 0 1 2 3 4
 H e l l o
```

```java
String s = "Hello";
s.length()          // 5, đây là method nên có ()
s.charAt(0)         // 'H'
s.charAt(4)         // 'o'
s.charAt(5)         // StringIndexOutOfBoundsException
s.toCharArray()     // char[] {'H', 'e', 'l', 'l', 'o'}
```

Duyệt từng ký tự:

```java
for (int i = 0; i < s.length(); i++) {
    char c = s.charAt(i);
}
for (char c : s.toCharArray()) { }
```

---

## 2.2 Tìm kiếm

```java
String s = "banana";
s.indexOf('a')              // 1, vị trí đầu tiên
s.indexOf("an")             // 1
s.indexOf('a', 2)           // 3, tìm từ vị trí 2
s.lastIndexOf('a')          // 5
s.indexOf('z')              // -1, không tìm thấy
s.contains("nan")           // true
s.startsWith("ba")          // true
s.endsWith("na")            // true
```

Mọi method tìm kiếm đều **phân biệt chữ hoa chữ thường**. Muốn bỏ qua, đưa cả hai về chữ thường trước:

```java
s.toLowerCase().contains(keyword.toLowerCase());
```

Đếm số lần xuất hiện của một chuỗi con bằng `indexOf` trong vòng lặp:

```java
int count = 0, from = 0;
while ((from = s.indexOf("an", from)) != -1) {
    count++;
    from += 2;              // nhảy qua đoạn vừa tìm thấy
}
```

---

## 2.3 Cắt chuỗi

```java
String s = "Hello World";
s.substring(6)          // "World", từ vị trí 6 tới hết
s.substring(0, 5)       // "Hello", từ 0 tới TRƯỚC 5
s.substring(3, 3)       // "", chuỗi rỗng
s.substring(5, 3)       // StringIndexOutOfBoundsException
```

Quy tắc giống `Arrays.copyOfRange`: `begin` được tính, `end` không được tính. Độ dài kết quả là `end - begin`.

Ví dụ lấy phần mở rộng của tên file:

```java
String file = "report.final.pdf";
String ext = file.substring(file.lastIndexOf('.') + 1);     // "pdf"
```

---

## 2.4 Đổi chữ hoa, cắt khoảng trắng, thay thế

```java
"Java".toUpperCase()            // "JAVA"
"Java".toLowerCase()            // "java"

"  hi  ".trim()                 // "hi", bỏ khoảng trắng hai đầu
"  hi  ".strip()                // "hi", Java 11, hiểu cả khoảng trắng Unicode
"  hi  ".stripLeading()         // "hi  "
"  hi  ".stripTrailing()        // "  hi"

"a-b-c".replace('-', '+')       // "a+b+c", thay mọi ký tự
"a-b-c".replace("-", "")        // "abc", thay mọi chuỗi con
"a1b22c".replaceAll("[0-9]+", "#")   // "a#b#c", dùng regex
"a1b22c".replaceFirst("[0-9]", "#")  // "a#b22c"
```

Cần nhớ:

- `replace` thay **mọi** lần xuất hiện, không dùng regex.
- `replaceAll` và `replaceFirst` nhận **regex**. Ký tự `.` trong regex nghĩa là "mọi ký tự", nên `"a.b".replaceAll(".", "-")` cho `"---"`.
- Tất cả đều trả về chuỗi mới, chuỗi gốc không đổi.

---

## 2.5 Tách và nối

### split

```java
String csv = "An,Bình,Chi";
String[] parts = csv.split(",");        // {"An", "Bình", "Chi"}

"a  b   c".split(" ")                   // {"a", "", "b", "", "", "c"}
"a  b   c".split("\\s+")                // {"a", "b", "c"}, một hoặc nhiều khoảng trắng
"1.2.3".split("\\.")                    // {"1", "2", "3"}, dấu chấm phải escape
"a,b,,".split(",")                      // {"a", "b"}, chuỗi rỗng ở cuối bị bỏ
"a,b,,".split(",", -1)                  // {"a", "b", "", ""}
```

Tham số của `split` là **regex**. Các ký tự đặc biệt như `.`, `|`, `*`, `+`, `?` phải viết `"\\."`, `"\\|"`.

### join

```java
String.join(", ", "An", "Bình", "Chi")          // "An, Bình, Chi"
String.join("-", List.of("2024", "01", "15"))   // "2024-01-15"
```

### Nối khác

```java
"ab".concat("cd")       // "abcd", ít dùng, + tiện hơn
"ab".repeat(3)          // "ababab", Java 11
```

---

## 2.6 So sánh thứ tự

`compareTo` so sánh theo **thứ tự từ điển** dựa trên mã Unicode của từng ký tự:

```java
"apple".compareTo("banana")     // số âm: apple đứng trước
"banana".compareTo("apple")     // số dương
"java".compareTo("java")        // 0
"Zoo".compareTo("apple")        // số âm: 'Z' là 90, 'a' là 97
"app".compareTo("apple")        // số âm: chuỗi ngắn hơn đứng trước
"Java".compareToIgnoreCase("java")      // 0
```

Chỉ quan tâm **dấu** của kết quả: âm, `0`, dương. Không dựa vào giá trị cụ thể.

Chữ hoa đứng trước chữ thường vì mã Unicode nhỏ hơn. Tiếng Việt có dấu không được sắp xếp đúng thứ tự tự nhiên bằng `compareTo`, cần dùng `java.text.Collator`.

---

## 2.7 Method mới từ Java 11

| Method | Có từ | Ví dụ |
|---|---|---|
| `isBlank()` | Java 11 | `"  ".isBlank()` là `true` |
| `strip()` | Java 11 | Giống `trim` nhưng hỗ trợ Unicode |
| `repeat(n)` | Java 11 | `"-".repeat(10)` |
| `lines()` | Java 11 | Tách theo dòng thành `Stream<String>` |
| `formatted(...)` | Java 15 | `"%d tuổi".formatted(20)` |
| `chars()` | Java 8 | `IntStream` các ký tự |

```java
long lineCount = "a\nb\nc".lines().count();     // 3
long vowels = "banana".chars().filter(c -> "aeiou".indexOf(c) >= 0).count();   // 3
```

---

## 2.8 Câu hỏi ôn tập

1. `"Hello".substring(1, 3)` trả về gì? Độ dài kết quả tính thế nào?
2. `indexOf` trả về gì khi không tìm thấy?
3. `replace` và `replaceAll` khác nhau thế nào?
4. Vì sao `"1.2.3".split(".")` trả về mảng rỗng?
5. Tách chuỗi có nhiều khoảng trắng liên tiếp thế nào?
6. `"Zoo".compareTo("apple")` âm hay dương? Vì sao?
7. `trim` và `strip` khác nhau thế nào?
8. Viết code lấy phần mở rộng của tên file.
9. Kiểm tra chuỗi có chứa từ khóa không, không phân biệt hoa thường, viết thế nào?
