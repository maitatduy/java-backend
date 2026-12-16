# 3. Toán tử bit

## Mục lục

1. [Nhắc lại về số nhị phân](#31-nhắc-lại-về-số-nhị-phân)
2. [Các toán tử bit](#32-các-toán-tử-bit)
3. [AND, OR, XOR](#33-and-or-xor)
4. [NOT và bù hai](#34-not-và-bù-hai)
5. [Dịch bit](#35-dịch-bit)
6. [Dịch phải có dấu và không dấu](#36-dịch-phải-có-dấu-và-không-dấu)
7. [Ứng dụng thực tế](#37-ứng-dụng-thực-tế)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Nhắc lại về số nhị phân

Máy tính lưu số nguyên dưới dạng các **bit** 0 và 1. Kiểu `int` có 32 bit, `long` có 64 bit.

```text
5   = 0000 0101
3   = 0000 0011
12  = 0000 1100
```

Chỉ hiển thị 8 bit cuối cho gọn. Mỗi vị trí bit tính từ phải sang có giá trị 1, 2, 4, 8, 16, và cứ thế nhân đôi.

Trong Java có thể viết và in số nhị phân:

```java
int n = 0b0101;                             // 5
System.out.println(Integer.toBinaryString(12));   // 1100
System.out.println(Integer.toBinaryString(-1));   // 32 số 1
```

Toán tử bit chỉ làm việc với **kiểu số nguyên**: `byte`, `short`, `char`, `int`, `long`. Như các phép tính khác, `byte`, `short`, `char` được nâng lên `int` trước.

---

## 3.2 Các toán tử bit

| Toán tử | Tên | Ý nghĩa |
|---|---|---|
| `&` | AND | Bit kết quả là 1 khi **cả hai** bit là 1 |
| `\|` | OR | Bit kết quả là 1 khi **ít nhất một** bit là 1 |
| `^` | XOR | Bit kết quả là 1 khi hai bit **khác nhau** |
| `~` | NOT | **Đảo** mọi bit |
| `<<` | Dịch trái | Dịch các bit sang trái, thêm 0 bên phải |
| `>>` | Dịch phải có dấu | Dịch sang phải, bên trái **chép bit dấu** |
| `>>>` | Dịch phải không dấu | Dịch sang phải, bên trái **luôn thêm 0** |

---

## 3.3 AND, OR, XOR

Phép tính được làm **trên từng cặp bit cùng vị trí**:

```text
      0101   (5)              0101   (5)              0101   (5)
   &  0011   (3)           |  0011   (3)           ^  0011   (3)
   -------                 -------                 -------
      0001   (1)              0111   (7)              0110   (6)
```

```java
5 & 3       // 1
5 | 3       // 7
5 ^ 3       // 6
```

Tính chất hữu ích của XOR:

```java
a ^ a == 0          // một số XOR chính nó bằng 0
a ^ 0 == a          // XOR với 0 giữ nguyên
a ^ b ^ b == a      // XOR hai lần cùng một số thì trở về ban đầu
```

Từ đó có bài toán kinh điển: trong mảng mọi số xuất hiện hai lần, trừ một số, tìm số đó bằng cách XOR tất cả lại.

```java
int[] nums = {4, 1, 2, 1, 2};
int result = 0;
for (int x : nums) {
    result ^= x;
}
// result = 4
```

---

## 3.4 NOT và bù hai

`~` đảo tất cả 32 bit của số:

```java
~5          // -6
~0          // -1
~-1         // 0
```

Vì sao `~5` lại bằng `-6`? Java lưu số âm theo dạng **bù hai**, tiếng Anh là two's complement. Bit cao nhất là **bit dấu**: 0 là số dương, 1 là số âm. Với bù hai luôn có công thức:

```text
~x == -x - 1
-x == ~x + 1
```

```text
 5 = 0000 ... 0000 0101
~5 = 1111 ... 1111 1010   = -6
```

Biết được điều này sẽ giải thích nhiều hiện tượng như tràn số: `Integer.MAX_VALUE + 1` có bit dấu chuyển sang 1 nên trở thành số âm nhỏ nhất.

---

## 3.5 Dịch bit

### Dịch trái

`a << n` dịch các bit của `a` sang trái `n` vị trí, bên phải thêm bit 0. Kết quả tương đương **nhân với 2 mũ n**, nếu không bị tràn:

```java
1 << 3      // 8
5 << 1      // 10
3 << 4      // 48
```

```text
5      = 0000 0101
5 << 1 = 0000 1010  = 10
```

Dịch quá xa sẽ đẩy bit vào vị trí bit dấu hoặc mất bit:

```java
1 << 31     // -2147483648: bit 1 đã vào vị trí bit dấu
```

### Bước dịch được lấy dư

Với `int`, Java chỉ dùng **5 bit thấp** của số bước dịch, tức là lấy dư cho 32. Với `long` là 6 bit thấp, tức lấy dư cho 64:

```java
1 << 32     // 1: 32 % 32 = 0, coi như không dịch
1 << 33     // 2
1L << 32    // 4294967296: long có 64 bit
```

Muốn dịch quá 31 bit thì toán hạng trái phải là `long`.

---

## 3.6 Dịch phải có dấu và không dấu

### Dịch phải có dấu

`a >> n` dịch sang phải, bên trái được **chép lại bit dấu**. Kết quả tương đương **chia cho 2 mũ n và làm tròn xuống**:

```java
16 >> 2     // 4
7 >> 1      // 3
-8 >> 1     // -4: giữ dấu âm
-7 >> 1     // -4: làm tròn xuống, khác với -7 / 2 là -3
```

### Dịch phải không dấu

`a >>> n` dịch sang phải, bên trái **luôn thêm 0**, không quan tâm dấu:

```java
8 >>> 1     // 4: với số dương giống >>
-8 >>> 1    // 2147483644: bit dấu bị thay bằng 0
-1 >>> 28   // 15
```

```text
-8       = 1111 1111 ... 1111 1000
-8 >> 1  = 1111 1111 ... 1111 1100   = -4
-8 >>> 1 = 0111 1111 ... 1111 1100   = 2147483644
```

Java không có `<<<` vì dịch trái luôn thêm 0, không cần phân biệt.

Lưu ý với `byte` và `short`: chúng được nâng lên `int` **trước** khi dịch, nên `>>>` với số âm thường không cho kết quả như mong đợi:

```java
byte b = -8;
b >>>= 1;           // vẫn là -4, vì kết quả bị ép lại về byte
```

---

## 3.7 Ứng dụng thực tế

### Kiểm tra chẵn lẻ

```java
(n & 1) == 0        // n chẵn
(n & 1) == 1        // n lẻ, đúng cả với số âm
```

Bit cuối cùng của số lẻ luôn là 1.

### Kiểm tra lũy thừa của 2

```java
n > 0 && (n & (n - 1)) == 0
```

Lũy thừa của 2 chỉ có đúng một bit 1. Trừ đi 1 sẽ biến bit đó thành 0 và mọi bit sau nó thành 1, nên AND lại ra 0.

```text
8     = 1000
8 - 1 = 0111
8 & 7 = 0000
```

Chú ý cặp ngoặc tròn quanh `n & (n - 1)`: `==` có độ ưu tiên **cao hơn** `&`, xem [ghi chú 4](04-precedence-and-evaluation.md).

### Cờ trạng thái

Mỗi bit đại diện cho một quyền hoặc một trạng thái bật tắt. Rất hay gặp trong hệ thống phân quyền, cấu hình, và chính JDK cũng dùng cách này:

```java
final int READ    = 1;        // 001
final int WRITE   = 1 << 1;   // 010
final int EXECUTE = 1 << 2;   // 100

int perm = 0;
perm |= READ;                 // bật quyền đọc
perm |= WRITE;                // bật quyền ghi: 011

boolean canWrite = (perm & WRITE) != 0;   // kiểm tra: true
perm &= ~WRITE;               // tắt quyền ghi: 001
perm ^= EXECUTE;              // đảo trạng thái quyền chạy: 101
```

| Thao tác | Cách viết |
|---|---|
| Bật bit | `flags \|= MASK` |
| Tắt bit | `flags &= ~MASK` |
| Đảo bit | `flags ^= MASK` |
| Kiểm tra bit | `(flags & MASK) != 0` |

Trong code Java hiện đại, nếu không cần tối ưu bộ nhớ thì `EnumSet` dễ đọc hơn. Tuy vậy, cờ bit vẫn xuất hiện nhiều trong thư viện và câu hỏi phỏng vấn.

### Nhân, chia nhanh và tính trung điểm

```java
x << 1              // x * 2
x >> 1              // x / 2 với số không âm
(low + high) >>> 1  // trung điểm, không bị lỗi tràn số
```

Trình biên dịch JIT hiện đại đã tự tối ưu phép nhân chia cho 2, nên **đừng thay `* 2` bằng `<< 1` chỉ để nhanh hơn**. Hãy ưu tiên code dễ đọc.

---

## 3.8 Câu hỏi ôn tập

1. Tính `6 & 3`, `6 | 3`, `6 ^ 3` bằng cách viết ra số nhị phân.
2. Vì sao `~5` bằng `-6`? Viết công thức liên hệ giữa `~x` và `-x`.
3. `a ^ b ^ b` bằng gì? Ứng dụng tính chất này vào bài toán nào?
4. `1 << 32` với `int` bằng bao nhiêu? Vì sao?
5. `>>` và `>>>` khác nhau thế nào? Tính `-8 >> 1` và `-8 >>> 1`.
6. `-7 >> 1` và `-7 / 2` có bằng nhau không?
7. Kiểm tra `n` là lũy thừa của 2 bằng toán tử bit thế nào?
8. Viết code bật, tắt, kiểm tra một cờ trong biến `flags`.
9. Có nên thay mọi phép `* 2` bằng `<< 1` để code nhanh hơn không?
