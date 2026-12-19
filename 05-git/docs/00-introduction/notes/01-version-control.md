# 1. Quản lý phiên bản

## Mục lục

1. [Vấn đề khi không quản lý phiên bản](#11-vấn-đề-khi-không-quản-lý-phiên-bản)
2. [Hệ thống quản lý phiên bản làm gì](#12-hệ-thống-quản-lý-phiên-bản-làm-gì)
3. [Tập trung và phân tán](#13-tập-trung-và-phân-tán)
4. [Git và GitHub](#14-git-và-github)
5. [Git lưu gì](#15-git-lưu-gì)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Vấn đề khi không quản lý phiên bản

```text
DoAn/
├── App.java
├── App_ban_cu.java
├── App_final.java
├── App_final_that_su.java
└── App_final_sua_lan_2.java
```

- Không biết bản nào mới nhất, ai sửa, sửa gì, vì sao.
- Hai người cùng sửa một file qua USB hoặc chat: bản sau ghi đè bản trước.
- Lỡ xóa hay sửa hỏng thì không quay lại được.
- Muốn thử một ý tưởng thì phải sao chép cả thư mục.

---

## 1.2 Hệ thống quản lý phiên bản làm gì

Hệ thống quản lý phiên bản, viết tắt VCS, ghi lại **lịch sử thay đổi** của một thư mục dự án.

| Khả năng | Ví dụ |
|---|---|
| Lưu ảnh chụp có mô tả | "Thêm chức năng đăng nhập" lúc 10 giờ, do An |
| Xem khác biệt | Dòng nào được thêm, dòng nào bị xóa |
| Quay lại phiên bản cũ | Khôi phục file trước khi bị sửa hỏng |
| Làm song song | Mỗi người, mỗi tính năng một nhánh riêng |
| Gộp thay đổi | Gộp nhánh tính năng vào nhánh chính |
| Truy vết | Dòng này do ai viết, trong commit nào |

Mỗi ảnh chụp gọi là một **commit**.

---

## 1.3 Tập trung và phân tán

| | Tập trung, ví dụ SVN | Phân tán, ví dụ Git |
|---|---|---|
| Lịch sử nằm ở | Một máy chủ | Mọi máy đều có bản đầy đủ |
| Commit khi mất mạng | Không | Có |
| Máy chủ hỏng | Mất lịch sử nếu không sao lưu | Bản trên máy ai cũng khôi phục được |
| Tốc độ xem lịch sử | Phải hỏi máy chủ | Đọc tại máy, rất nhanh |

Git là hệ phân tán: `git clone` sao chép **toàn bộ lịch sử** về máy, không chỉ bản mới nhất.

---

## 1.4 Git và GitHub

| | Git | GitHub |
|---|---|---|
| Là gì | Phần mềm chạy trên máy bạn | Dịch vụ web lưu repository Git |
| Tác giả | Linus Torvalds, năm 2005, để phát triển nhân Linux | Công ty GitHub, nay thuộc Microsoft |
| Dùng không cần mạng | Có | Không |
| Thêm gì | Lịch sử, nhánh, gộp | Pull request, issue, review code, CI |

Các dịch vụ tương tự GitHub: GitLab, Bitbucket. Git vẫn chạy giống nhau trên cả ba.

---

## 1.5 Git lưu gì

Git không lưu "phần thay đổi" giữa các phiên bản. Mỗi commit trỏ tới **ảnh chụp đầy đủ** của cả dự án tại thời điểm đó. File không đổi thì commit mới trỏ lại nội dung cũ, nên không tốn thêm chỗ.

```text
commit 1  ──>  App.java v1, README v1
commit 2  ──>  App.java v2, README v1   (README dùng lại nội dung cũ)
commit 3  ──>  App.java v2, README v2
```

Kiểm chứng bằng `git ls-tree`, liệt kê nội dung mà một commit trỏ tới. Commit sau chỉ sửa `App.java`, kết quả thật:

```text
$ git ls-tree HEAD~1
100644 blob a9ebbd18b70d6aaa305abf17ac02a998b3aab487	App.java
100644 blob 587be6b4c3f93f93c489c0111bba5596147a26cb	notes.txt

$ git ls-tree HEAD
100644 blob 9f7e4ba15cc8e12f9cc6220cf8eddfd9aeb358ad	App.java
100644 blob 587be6b4c3f93f93c489c0111bba5596147a26cb	notes.txt
```

`notes.txt` không đổi nên cả hai commit trỏ tới cùng một mã nội dung `587be6b`.

Mỗi commit có một mã **SHA-1** 40 ký tự hệ 16, ví dụ `9953c44733833f8329ffacce384ff80696eca2cc`, thường viết gọn 7 ký tự đầu `9953c44`. Mã này tính từ nội dung, nên không thể sửa lén một commit cũ mà không làm đổi mã.

---

## 1.6 Câu hỏi ôn tập

1. Kể bốn vấn đề khi làm dự án không có quản lý phiên bản.
2. Commit là gì?
3. Hệ tập trung và hệ phân tán khác nhau thế nào? Git thuộc loại nào?
4. Git và GitHub khác nhau thế nào?
5. Git lưu thay đổi hay lưu ảnh chụp? File không đổi có bị lưu lại không?
6. Mã commit được tính từ đâu? Vì sao không sửa lén được commit cũ?
