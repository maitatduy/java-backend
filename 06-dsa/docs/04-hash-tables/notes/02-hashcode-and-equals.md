# 2. hashCode và equals

## Mục lục

1. [Hợp đồng giữa hai method](#21-hợp-đồng-giữa-hai-method)
2. [Thiếu hashCode](#22-thiếu-hashcode)
3. [Khóa bị sửa sau khi thêm](#23-khóa-bị-sửa-sau-khi-thêm)
4. [Viết hashCode đúng](#24-viết-hashcode-đúng)
5. [Câu hỏi ôn tập](#25-câu-hỏi-ôn-tập)

---

## 2.1 Hợp đồng giữa hai method

| Quy tắc | Nếu vi phạm |
|---|---|
| `a.equals(b)` thì `a.hashCode() == b.hashCode()` | Hai object bằng nhau rơi vào hai bucket khác nhau, tìm không thấy |
| `hashCode` không đổi khi các trường dùng trong `equals` không đổi | Object "biến mất" khỏi bảng |
| Cùng hash **không** bắt buộc `equals` | Không vi phạm, chỉ là xung đột như `Aa` và `BB` |

Ghi nhớ: sửa `equals` thì phải sửa `hashCode`.

---

## 2.2 Thiếu hashCode

```java
static class NoHash {
    final String id;
    @Override public boolean equals(Object o) { return o instanceof NoHash n && n.id.equals(id); }
    // quên hashCode
}
```

Kết quả thật khi thêm hai lần object có cùng `id` vào `HashSet`:

```text
equals without hashCode: size=2, contains=false
equals with hashCode:    size=1, contains=true
```

Không có `hashCode`, Java dùng bản mặc định của `Object`, mỗi object một giá trị khác. Hai object "bằng nhau" rơi vào hai bucket, `equals` không bao giờ được gọi. Kết quả: trùng lặp trong `Set`, `contains` trả `false`.

Trong backend lỗi này hay gặp với entity dùng làm khóa map, hoặc loại trùng danh sách bằng `HashSet`.

---

## 2.3 Khóa bị sửa sau khi thêm

```java
MutKey k = new MutKey("a");
m.put(k, "value");
k.id = "b";        // sửa trường dùng trong hashCode
```

Kết quả thật:

```text
mutated key: get(k)=null, get(new a)=null, size=1
```

- `get(k)`: hash mới của `"b"` trỏ tới bucket khác, không thấy.
- `get(new a)`: đúng bucket cũ, nhưng `equals` so `"a"` với `"b"`, không khớp.
- Phần tử vẫn nằm trong map, `size=1`, nhưng không ai lấy ra được nữa.

Khóa của map nên là bất biến: `String`, `Integer`, `record`, hoặc class có trường `final`.

---

## 2.4 Viết hashCode đúng

| Cách | Ví dụ |
|---|---|
| `record` tự sinh `equals` và `hashCode` | `record Point(int x, int y) {}` |
| `Objects.hash` | `return Objects.hash(x, y);` |
| IDE sinh code | Chọn đúng các trường dùng trong `equals` |
| Lombok | `@EqualsAndHashCode` |

Kết quả thật với `record`:

```text
record key contains=true
```

Lưu ý với entity JPA: `id` thường là `null` trước khi lưu và được gán sau khi lưu, nên `hashCode` dựa trên `id` sẽ đổi giá trị, đúng lỗi ở mục 2.3. Cần thiết kế `equals` và `hashCode` cho entity cẩn thận.

---

## 2.5 Câu hỏi ôn tập

1. Nêu quy tắc bắt buộc giữa `equals` và `hashCode`.
2. Hai object có cùng `hashCode` thì có bắt buộc `equals` không?
3. Vì sao thiếu `hashCode` làm `HashSet` chứa hai phần tử "bằng nhau"?
4. Giải thích vì sao sau khi sửa khóa, cả `get(k)` lẫn `get(new a)` đều trả `null`.
5. Kể ba cách viết `hashCode` đúng.
6. Vì sao `hashCode` dựa trên `id` của entity JPA dễ gây lỗi?
