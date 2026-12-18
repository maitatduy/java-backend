# 3. Reactor và build một phần

## Mục lục

1. [Reactor là gì](#31-reactor-là-gì)
2. [Thứ tự build](#32-thứ-tự-build)
3. [Chọn module: -pl](#33-chọn-module--pl)
4. [Kéo theo module liên quan: -am, -amd](#34-kéo-theo-module-liên-quan--am--amd)
5. [Tiếp tục sau lỗi: -rf](#35-tiếp-tục-sau-lỗi--rf)
6. [Vòng lặp phụ thuộc](#36-vòng-lặp-phụ-thuộc)
7. [Build song song](#37-build-song-song)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Reactor là gì

**Reactor** là cơ chế của Maven đọc mọi module trong `modules`, **sắp xếp** theo phụ thuộc, rồi build lần lượt trong **một lần chạy**.

Log mở đầu của build nhiều module:

```text
[INFO] Reactor Build Order:
[INFO]
[INFO] shop-parent                                                        [pom]
[INFO] shop-common                                                        [jar]
[INFO] shop-api                                                           [jar]
```

Và tóm tắt ở cuối:

```text
[INFO] Reactor Summary for shop-parent 1.0.0-SNAPSHOT:
[INFO]
[INFO] shop-parent ........................................ SUCCESS [  0.007 s]
[INFO] shop-common ........................................ SUCCESS [  1.929 s]
[INFO] shop-api ........................................... SUCCESS [  1.503 s]
```

---

## 3.2 Thứ tự build

Thứ tự **không** theo thứ tự trong `modules` mà theo **phụ thuộc**: module được dùng build trước module dùng nó.

Ví dụ thật: `modules` ghi `shop-api` trước `shop-common`, nhưng `shop-api` phụ thuộc `shop-common`, nên reactor build `shop-common` trước.

Quy tắc sắp xếp:

1. Parent build trước module con.
2. Module được phụ thuộc build trước.
3. Các module không liên quan nhau giữ thứ tự khai báo.

---

## 3.3 Chọn module: -pl

`-pl`, `--projects`, chỉ build một số module, chạy ở thư mục gốc:

```text
mvn compile -pl shop-api
mvn compile -pl shop-common,shop-api
mvn compile -pl :shop-api                  theo artifactId
mvn compile -pl '!shop-api'                loại trừ một module
```

Kết quả thật của `-pl '!shop-api'`:

```text
[INFO] Building shop-parent 1.0.0-SNAPSHOT                                [1/2]
[INFO] Building shop-common 1.0.0-SNAPSHOT                                [2/2]
```

Chỉ `-pl shop-api` mà `shop-common` chưa có trong `~/.m2` thì lỗi:

```text
[ERROR] Failed to execute goal on project shop-api: Could not resolve dependencies for project com.shop:shop-api:jar:1.0.0-SNAPSHOT
```

Vì `shop-common` không nằm trong reactor, Maven phải tìm nó trong kho.

---

## 3.4 Kéo theo module liên quan: -am, -amd

| Tham số | Tên đầy đủ | Thêm vào reactor |
|---|---|---|
| `-am` | `--also-make` | Các module mà module đã chọn **phụ thuộc** vào, đi xuống |
| `-amd` | `--also-make-dependents` | Các module **phụ thuộc vào** module đã chọn, đi lên |

```text
shop-parent
    ^
shop-common   <--   shop-api
```

| Lệnh | Module được build |
|---|---|
| `mvn compile -pl shop-api -am` | shop-parent, shop-common, shop-api |
| `mvn compile -pl shop-common -amd` | shop-common, shop-api |

Kết quả thật của `-pl shop-common -amd`:

```text
[INFO] Building shop-common 1.0.0-SNAPSHOT                                [1/2]
[INFO] Building shop-api 1.0.0-SNAPSHOT                                   [2/2]
```

Khi nào dùng:

- Sửa `shop-api`, muốn chạy nó: `-pl shop-api -am`.
- Sửa `shop-common`, muốn biết có làm hỏng module nào dùng nó: `-pl shop-common -amd`.

---

## 3.5 Tiếp tục sau lỗi: -rf

Một module lỗi thì reactor dừng, module sau bị bỏ qua. Kết quả thật khi `shop-api` có lỗi biên dịch:

```text
[INFO] shop-parent ........................................ SUCCESS [  0.005 s]
[INFO] shop-common ........................................ SUCCESS [  1.929 s]
[INFO] shop-api ........................................... FAILURE [  1.503 s]
[INFO] BUILD FAILURE
...
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :shop-api
```

Sửa xong, chạy `mvn install -rf :shop-api` để build tiếp từ `shop-api`, không build lại các module đã thành công. Với dự án hàng chục module, việc này tiết kiệm nhiều phút.

`-fae` build tiếp các module **không phụ thuộc** module lỗi, gom mọi lỗi để báo một lần.

---

## 3.6 Vòng lặp phụ thuộc

`shop-common` phụ thuộc `shop-api`, trong khi `shop-api` đã phụ thuộc `shop-common`. Kết quả thật:

```text
[ERROR] The projects in the reactor contain a cyclic reference: Edge between
'Vertex{label='com.shop:shop-common:1.0.0-SNAPSHOT'}' and 'Vertex{label='com.shop:shop-api:1.0.0-SNAPSHOT'}'
introduces to cycle in the graph ...
```

Maven không cho phép vòng lặp vì không biết build module nào trước.

Cách gỡ:

1. Tìm class mà cả hai cùng cần, chuyển xuống module thấp hơn, ví dụ `shop-common`.
2. Hoặc tách interface ra module riêng: module A định nghĩa interface, module B cài đặt.

Vòng lặp thường là dấu hiệu thiết kế: ranh giới module chưa đúng.

---

## 3.7 Build song song

```text
mvn -T 4 install
mvn -T 1C install
```

Reactor build song song các module **không phụ thuộc nhau**. Với chuỗi phụ thuộc thẳng như `common` tới `domain` tới `app` thì không nhanh hơn.

Lưu ý: plugin không an toàn đa luồng sẽ in cảnh báo. Test dùng chung tài nguyên như cổng mạng, file tạm có thể đụng nhau khi chạy song song.

---

## 3.8 Câu hỏi ôn tập

1. Reactor là gì? Log `Reactor Build Order` và `Reactor Summary` cho biết gì?
2. Thứ tự build được quyết định thế nào?
3. `-pl shop-api` khi chưa `install` `shop-common` thì sao? Sửa thế nào?
4. `-am` và `-amd` khác nhau thế nào? Cho một ví dụ dùng mỗi cái.
5. Loại trừ một module khỏi build bằng cú pháp nào?
6. Build lỗi ở module thứ mười, tiếp tục bằng lệnh nào?
7. Vòng lặp phụ thuộc là gì? Gỡ thế nào?
8. Khi nào `-T` không giúp build nhanh hơn?
