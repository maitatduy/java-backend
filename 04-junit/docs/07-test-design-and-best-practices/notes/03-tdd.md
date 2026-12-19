# 3. TDD

## Mục lục

1. [Red, green, refactor](#31-red-green-refactor)
2. [Vòng 1: mật khẩu ngắn](#32-vòng-1-mật-khẩu-ngắn)
3. [Vòng 2: mật khẩu đủ dài](#33-vòng-2-mật-khẩu-đủ-dài)
4. [Vòng 3: bắt buộc có chữ số](#34-vòng-3-bắt-buộc-có-chữ-số)
5. [Lợi ích và giới hạn](#35-lợi-ích-và-giới-hạn)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Red, green, refactor

Test Driven Development viết test **trước** code, theo vòng lặp ngắn:

| Bước | Việc | Kết quả |
|---|---|---|
| Red | Viết một test cho hành vi tiếp theo | Test hỏng, hoặc không biên dịch |
| Green | Viết code **ít nhất** để test qua | Mọi test qua |
| Refactor | Dọn code và test, không thêm hành vi | Mọi test vẫn qua |

Yêu cầu ví dụ: mật khẩu hợp lệ khi dài ít nhất 8 ký tự và có ít nhất một chữ số.

---

## 3.2 Vòng 1: mật khẩu ngắn

**Red**:

```java
class PasswordValidatorTest {
    PasswordValidator v = new PasswordValidator();
    @Test void tooShortIsInvalid() { assertFalse(v.isValid("abc1")); }
}
```

Kết quả thật:

```text
PasswordValidatorTest.java:4: error: cannot find symbol
    PasswordValidator v = new PasswordValidator();
    ^
  symbol:   class PasswordValidator
```

Không biên dịch cũng tính là red.

**Green**, code ít nhất có thể:

```java
class PasswordValidator {
    boolean isValid(String p) { return false; }
}
```

Kết quả thật: `tooShortIsInvalid() [OK]`.

Trả `false` cố định trông vô lý, nhưng nó buộc ta viết thêm test để ép ra logic thật.

---

## 3.3 Vòng 2: mật khẩu đủ dài

**Red**:

```java
@Test void longWithDigitIsValid() { assertTrue(v.isValid("abcdefg1")); }
```

Kết quả thật:

```text
|   +-- tooShortIsInvalid() [OK]
|   '-- longWithDigitIsValid() [X] expected: <true> but was: <false>
```

**Green**:

```java
boolean isValid(String p) { return p.length() >= 8; }
```

Kết quả thật: cả hai test `[OK]`.

---

## 3.4 Vòng 3: bắt buộc có chữ số

**Red**:

```java
@Test void withoutDigitIsInvalid() { assertFalse(v.isValid("abcdefgh")); }
```

Kết quả thật:

```text
|   '-- withoutDigitIsInvalid() [X] expected: <false> but was: <true>
```

**Green**:

```java
boolean isValid(String p) {
    return p.length() >= 8 && p.chars().anyMatch(Character::isDigit);
}
```

Kết quả thật:

```text
[         3 tests successful      ]
```

**Refactor**: đặt hằng số, gộp ba test thành một test tham số hóa:

```java
class PasswordValidator {
    static final int MIN_LENGTH = 8;
    boolean isValid(String p) {
        return p.length() >= MIN_LENGTH && p.chars().anyMatch(Character::isDigit);
    }
}

@ParameterizedTest
@CsvSource({"abc1, false", "abcdefg1, true", "abcdefgh, false"})
void isValid(String password, boolean expected) { assertEquals(expected, v.isValid(password)); }
```

Kết quả thật:

```text
|     +-- [1] password = "abc1", expected = "false" [OK]
|     +-- [2] password = "abcdefg1", expected = "true" [OK]
|     '-- [3] password = "abcdefgh", expected = "false" [OK]
```

Mỗi vòng thấy test **hỏng trước** rồi mới qua. Điều này chứng minh test thật sự kiểm tra được hành vi, không phải test luôn qua.

---

## 3.5 Lợi ích và giới hạn

| Lợi ích | Giới hạn |
|---|---|
| Code nào cũng có test ngay từ đầu | Chậm hơn lúc bắt đầu |
| Thiết kế dễ test vì test là người dùng đầu tiên của code | Khó khi chưa rõ yêu cầu, đang thử nghiệm |
| Bước nhỏ, luôn biết mình đang ở đâu | Khó áp dụng cho giao diện, code tích hợp nhiều |
| Refactor an toàn | Không thay được suy nghĩ về các trường hợp biên |

Không cần TDD cho mọi dòng code. Rất hợp với logic nghiệp vụ có quy tắc rõ ràng và khi sửa bug: viết test tái hiện bug trước, thấy nó hỏng, rồi mới sửa.

---

## 3.6 Câu hỏi ôn tập

1. Ba bước của TDD là gì? Kết quả mong đợi của mỗi bước?
2. Code không biên dịch có tính là red không?
3. Vì sao ở bước green chỉ viết code ít nhất?
4. Vì sao phải thấy test hỏng trước khi làm nó qua?
5. Bước refactor được và không được làm gì?
6. Kể hai lợi ích và hai giới hạn của TDD.
7. Áp dụng TDD khi sửa bug thế nào?
