# 1. Bảng băm hoạt động thế nào

## Mục lục

1. [Vấn đề cần giải](#11-vấn-đề-cần-giải)
2. [Hàm băm và bucket](#12-hàm-băm-và-bucket)
3. [Xung đột](#13-xung-đột)
4. [Tự cài bảng băm nối chuỗi](#14-tự-cài-bảng-băm-nối-chuỗi)
5. [Hệ số tải và tăng dung lượng](#15-hệ-số-tải-và-tăng-dung-lượng)
6. [Độ phức tạp](#16-độ-phức-tạp)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Vấn đề cần giải

Mảng truy cập theo chỉ số trong `O(1)`. Nhưng ta thường cần tra theo **khóa** bất kỳ: email, mã đơn hàng, tên sản phẩm. Tìm trong danh sách là `O(n)`.

Bảng băm biến khóa thành chỉ số mảng, nên tra theo khóa cũng gần `O(1)`.

---

## 1.2 Hàm băm và bucket

```text
khóa "cat"  ──hashCode──►  98262  ──% số bucket──►  chỉ số 2
                                                       │
bảng:  [0] [1] [2] [3]                                 ▼
                 └─► ("cat", 3)
```

- **Hàm băm** biến khóa thành một số nguyên. Trong Java là `hashCode()`.
- Mảng bên trong gồm nhiều **bucket**. Chỉ số bucket thường tính bằng `hash % số bucket`.
- Cùng một khóa phải luôn cho cùng một hash, nếu không sẽ tìm sai bucket.

Hàm băm tốt rải các khóa đều lên các bucket.

---

## 1.3 Xung đột

Hai khóa khác nhau có thể cùng hash. Kết quả thật:

```text
"Aa".hashCode()=2112 "BB".hashCode()=2112
```

Số khóa có thể có là vô hạn, số `int` thì hữu hạn, nên xung đột là chuyện chắc chắn xảy ra. Hai cách xử lý chính:

| Cách | Ý tưởng | Ai dùng |
|---|---|---|
| Nối chuỗi | Mỗi bucket là một danh sách liên kết các phần tử | `HashMap` của Java |
| Địa chỉ mở | Bucket đã có người thì thử bucket kế tiếp | Nhiều thư viện và ngôn ngữ khác |

---

## 1.4 Tự cài bảng băm nối chuỗi

```java
static class Node<K, V> { final K key; V value; Node<K, V> next; }
private Node<K, V>[] table = newTable(4);

private int index(Object key, int len) { return (key.hashCode() & 0x7fffffff) % len; }

public V get(K key) {
    for (Node<K, V> n = table[index(key, table.length)]; n != null; n = n.next)
        if (n.key.equals(key)) return n.value;
    return null;
}
public void put(K key, V value) {
    int i = index(key, table.length);
    for (Node<K, V> n = table[i]; n != null; n = n.next)
        if (n.key.equals(key)) { n.value = value; return; }   // khóa đã có: ghi đè
    table[i] = new Node<>(key, value, table[i]);             // thêm vào đầu bucket
    if (++size > table.length * 3 / 4) resize();
}
```

`& 0x7fffffff` bỏ bit dấu, vì `hashCode` có thể âm. Kết quả thật với 4 bucket, thêm `Aa`, `BB`, `cat`:

```text
capacity 4:
0: BB Aa
1:
2: cat
3:
get Aa=10 BB=2 dog=null
```

`Aa` và `BB` cùng hash nên chung bucket 0. `get` dùng `hashCode` để **chọn bucket**, rồi dùng `equals` để **chọn đúng phần tử** trong bucket. Đây là lý do ghi chú 2 nói hai method này phải đi cùng nhau.

---

## 1.5 Hệ số tải và tăng dung lượng

**Hệ số tải** là số phần tử chia số bucket. Càng cao thì bucket càng dài, tìm càng chậm. Khi vượt ngưỡng 0,75, tạo mảng gấp đôi và đặt lại mọi phần tử, vì chỉ số `hash % số bucket` đã đổi.

Kết quả thật khi thêm `dog`, phần tử thứ tư vượt `4 * 3 / 4 = 3`:

```text
after resize, capacity 8:
0: Aa BB
1:
2:
3:
4: dog
5:
6: cat
7:
```

`cat` chuyển từ bucket 2 sang 6. Một lần tăng dung lượng tốn `O(n)`, nhưng nhân đôi nên khấu hao vẫn `O(1)` mỗi lần thêm, giống `ArrayList` ở phần 00.

---

## 1.6 Độ phức tạp

| Thao tác | Trung bình | Xấu nhất |
|---|---|---|
| `put` | `O(1)` khấu hao | `O(n)` nếu mọi khóa chung một bucket |
| `get`, `containsKey` | `O(1)` | `O(n)` |
| `remove` | `O(1)` | `O(n)` |
| Duyệt | `O(n + số bucket)` | |

Trường hợp xấu nhất xảy ra khi hàm băm tệ. Ghi chú 3 đo thật và chỉ ra cách Java giảm thiệt hại.

---

## 1.7 Câu hỏi ôn tập

1. Bảng băm giải quyết vấn đề gì mà mảng và danh sách không giải được?
2. Mô tả đường đi từ khóa tới bucket.
3. Vì sao xung đột chắc chắn xảy ra? Kể hai cách xử lý.
4. Trong `get`, `hashCode` và `equals` mỗi cái làm nhiệm vụ gì?
5. Vì sao cần `& 0x7fffffff` trước khi chia lấy dư?
6. Hệ số tải là gì? Vì sao khi tăng dung lượng phải đặt lại mọi phần tử?
7. Khi nào `get` trở thành `O(n)`?
