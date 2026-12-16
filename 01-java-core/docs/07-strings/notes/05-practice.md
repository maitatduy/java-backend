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

Đặt code của phần này trong package `com.backend.javacore.strings`, chia thành hai package con:

- `theory` chứa code gõ lại lý thuyết, mỗi file ứng với một ghi chú.
- `exercises` chứa lời giải bài tập ở mục 5.5, mỗi bài một file.

```text
src/main/java/com/backend/javacore/
├── ...
├── arrays/
└── strings/
    ├── theory/
    │   ├── StringBasics.java
    │   ├── StringMethods.java
    │   ├── StringBuilderDemo.java
    │   └── FormattingAndConversion.java
    └── exercises/
        ├── Ex01CountCharacters.java
        ├── Ex02ReverseWords.java
        ├── Ex03Palindrome.java
        ├── Ex04CapitalizeName.java
        ├── Ex05CountWords.java
        ├── Ex06Anagram.java
        ├── Ex07CompressString.java
        ├── Ex08ValidateInput.java
        ├── Ex09InvoiceTable.java
        └── Ex10FindBug.java
```

Mỗi file có method `main` riêng để chạy độc lập.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `StringBasics.java` | Ghi chú 1 | Literal và `new String`, so sánh `==` và `equals`, `intern`, gọi `toUpperCase` không gán lại, `isEmpty` và `isBlank`, nối với `null` |
| `StringMethods.java` | Ghi chú 2 | `charAt`, `indexOf`, `substring`, `replace` và `replaceAll`, `split` với khoảng trắng và dấu chấm, `join`, `compareTo` |
| `StringBuilderDemo.java` | Ghi chú 3 | Đo thời gian nối 50 nghìn lần bằng `+=` và bằng `StringBuilder` với `System.nanoTime`, các method `insert`, `delete`, `reverse` |
| `FormattingAndConversion.java` | Ghi chú 4 | Bảng in bằng `printf`, text block, `Character.isDigit`, `parseInt` có bắt `NumberFormatException`, `matches` |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| So sánh chuỗi luôn sai | Dùng `==` thay vì `equals` | Dùng `equals` hoặc `equalsIgnoreCase` |
| `NullPointerException` khi gọi `equals` | Biến chuỗi là `null` | Viết `"x".equals(s)` hoặc `Objects.equals` |
| Chuỗi không đổi sau khi gọi method | Quên gán lại kết quả | `s = s.trim();` |
| `StringIndexOutOfBoundsException` | `charAt` hoặc `substring` ngoài khoảng | Kiểm tra `length()`, nhớ `end` không tính |
| `split(".")` trả về mảng rỗng | `.` là ký tự regex | Dùng `split("\\.")` |
| Có chuỗi rỗng trong kết quả `split` | Nhiều khoảng trắng liên tiếp | Dùng `split("\\s+")` sau khi `strip` |
| `NumberFormatException` | Chuỗi có khoảng trắng, chữ, rỗng | `strip` trước, bắt exception |
| Chương trình chậm khi tạo chuỗi dài | `+=` trong vòng lặp | Dùng `StringBuilder` |
| `sb1.equals(sb2)` sai | StringBuilder không ghi đè `equals` | So sánh `toString()` |
| `IllegalFormatConversionException` | Sai kiểu trong `format` | `%d` cho số nguyên, `%f` cho số thực |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> String a = "java"
jshell> String b = "ja" + "va"
jshell> String c = new String("java")
jshell> a == b
jshell> a == c
jshell> a == c.intern()
jshell> 1 + 2 + "3" + 4 + 5
jshell> "Hello".substring(1, 3)
jshell> "a.b.c".split(".").length
jshell> "a.b.c".split("\\.").length
jshell> "  x  ".isBlank()
jshell> "Zoo".compareTo("apple")
jshell> 'A' + 'B'
jshell> String.format("|%-6s|%6.2f|", "An", 3.14159)
jshell> new StringBuilder("abc").reverse()
jshell> Integer.parseInt("0042")
```

`1 + 2 + "3" + 4 + 5` cho `"3345"`: cộng `1 + 2` thành `3` trước, sau đó toàn là nối chuỗi.

---

## 5.5 Bài tập

1. **Đếm ký tự**: nhập một câu, đếm số chữ cái, chữ số, khoảng trắng, ký tự khác, số nguyên âm.

2. **Đảo từ**: `"Tôi học Java"` thành `"Java học Tôi"`. Làm một lần với `split` và `StringBuilder`, một lần không dùng `split`.

3. **Đối xứng**: kiểm tra một câu có đối xứng không, bỏ qua khoảng trắng, dấu câu và hoa thường. Ví dụ `"A man, a plan, a canal: Panama"` là đối xứng.

4. **Chuẩn hóa tên**: `"  nguyễn   văn  AN "` thành `"Nguyễn Văn An"`: bỏ khoảng trắng thừa, viết hoa chữ đầu mỗi từ.

5. **Đếm từ**: đếm số từ trong một đoạn văn và in từ dài nhất. Chú ý đoạn văn có nhiều khoảng trắng và xuống dòng.

6. **Anagram**: kiểm tra hai chuỗi có phải anagram không, tức là cùng các chữ cái với số lần như nhau, ví dụ `"listen"` và `"silent"`. Làm một lần bằng sắp xếp mảng ký tự, một lần bằng mảng đếm 26 phần tử.

7. **Nén chuỗi**: `"aaabccdddd"` thành `"a3b1c2d4"`. Nếu chuỗi nén không ngắn hơn chuỗi gốc thì trả về chuỗi gốc. Dùng `StringBuilder`.

8. **Kiểm tra dữ liệu nhập**: viết các method kiểm tra số điện thoại 10 số bắt đầu bằng 0, email đơn giản, mật khẩu ít nhất 8 ký tự có chữ hoa, chữ thường và chữ số. Làm mật khẩu một lần bằng vòng lặp với `Character`, một lần bằng regex.

9. **Bảng hóa đơn**: cho mảng tên sản phẩm, số lượng, đơn giá, in hóa đơn căn cột thẳng hàng bằng `printf`, có dòng tổng tiền với dấu phân cách hàng nghìn.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
String input = sc.nextLine();
input.trim();
if (input == "exit") return;
String[] parts = input.split(".");
String result = "";
for (String p : parts) result += p.toUpperCase;
int n = Integer.parseInt(result.charAt(0));
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- String là object bất biến, string pool, literal và `new String`.
- Vì sao dùng `equals` thay vì `==`, cách so sánh an toàn với `null`.
- Các method `charAt`, `indexOf`, `substring`, `replace`, `split`, `join`, `compareTo`.
- Tham số của `split`, `replaceAll`, `matches` là regex.
- Vì sao nối chuỗi trong vòng lặp phải dùng `StringBuilder`.
- Khác biệt giữa `StringBuilder` và `StringBuffer`.
- Định dạng với `String.format`, `printf` và text block.
- Chuyển đổi giữa chuỗi, ký tự và số, xử lý `NumberFormatException`.
