# 3. .gitignore

## Mục lục

1. [Vì sao cần .gitignore](#31-vì-sao-cần-gitignore)
2. [Cú pháp mẫu](#32-cú-pháp-mẫu)
3. [Trước và sau khi bỏ qua](#33-trước-và-sau-khi-bỏ-qua)
4. [Kiểm tra vì sao file bị bỏ qua](#34-kiểm-tra-vì-sao-file-bị-bỏ-qua)
5. [File đã được theo dõi](#35-file-đã-được-theo-dõi)
6. [.gitignore cho dự án Java](#36-gitignore-cho-dự-án-java)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Vì sao cần .gitignore

Không đưa vào repository:

| Loại | Ví dụ | Lý do |
|---|---|---|
| Kết quả build | `target/`, `build/`, `*.class` | Sinh lại được, làm lịch sử phình to |
| Log, file tạm | `*.log`, `*.tmp` | Rác |
| Cấu hình riêng của IDE | `.idea/`, `.vscode/`, `*.iml` | Mỗi người một kiểu |
| File hệ điều hành | `.DS_Store`, `Thumbs.db` | Rác |
| Bí mật | `.env`, khóa, mật khẩu | Lộ thông tin |

`.gitignore` là file văn bản ở gốc repository, được commit để cả nhóm dùng chung.

---

## 3.2 Cú pháp mẫu

| Mẫu | Bỏ qua |
|---|---|
| `target/` | Thư mục `target` ở mọi cấp |
| `*.log` | Mọi file đuôi `.log` |
| `!keep.log` | Ngoại lệ: không bỏ qua `keep.log` |
| `/config.yml` | Chỉ `config.yml` ở gốc |
| `docs/*.pdf` | File `.pdf` ngay trong `docs` |
| `**/temp` | `temp` ở mọi cấp |

Kiểm chứng bằng `git check-ignore -v` với sáu đường dẫn, kết quả thật chỉ in bốn dòng:

```text
.gitignore:1:target/	sub/target/a.class
.gitignore:2:/config.yml	config.yml
.gitignore:3:docs/*.pdf	docs/a.pdf
.gitignore:4:**/temp	sub/temp
```

`sub/config.yml` và `docs/old/b.pdf` không bị bỏ qua: `/config.yml` chỉ khớp ở gốc, `docs/*.pdf` không đi vào thư mục con.
| `# ghi chú` | Dòng chú thích |

---

## 3.3 Trước và sau khi bỏ qua

Repository có `target/App.class`, `logs/app.log`, `logs/keep.log`, `.env`, `src/A.java`. Trước khi có `.gitignore`, kết quả thật:

```text
$ git status -s
?? .env
?? logs/
?? src/
?? target/
```

Tạo `.gitignore`:

```text
target/
*.log
!keep.log
.env
```

Kết quả thật:

```text
$ git status -s
?? .gitignore
?? logs/
?? src/
```

`logs/` vẫn hiện vì trong đó còn `keep.log` không bị bỏ qua. Xem cả file bị bỏ qua:

```text
$ git status -s --ignored
?? .gitignore
?? logs/
?? src/
!! .env
!! logs/app.log
!! target/
```

---

## 3.4 Kiểm tra vì sao file bị bỏ qua

Kết quả thật:

```text
$ git check-ignore -v target/App.class logs/app.log .env logs/keep.log
.gitignore:1:target/	target/App.class
.gitignore:2:*.log	logs/app.log
.gitignore:4:.env	.env
.gitignore:3:!keep.log	logs/keep.log
```

Mỗi dòng cho biết file, dòng số mấy và mẫu nào quyết định. Dòng cuối là mẫu phủ định, nghĩa là `keep.log` **không** bị bỏ qua.

---

## 3.5 File đã được theo dõi

`.gitignore` chỉ tác dụng với file **chưa được theo dõi**. Commit `app.properties`, sau đó mới thêm vào `.gitignore` rồi sửa nó, kết quả thật:

```text
$ git status -s
 M .gitignore
 M app.properties
```

Git vẫn theo dõi `app.properties`. Phải bỏ theo dõi nhưng giữ file trên máy:

```text
$ git rm --cached app.properties
rm 'app.properties'
$ git status -s
 M .gitignore
D  app.properties
```

Commit thay đổi này. File biến mất khỏi các commit sau, nhưng **vẫn nằm trong lịch sử cũ**. Nếu đó là mật khẩu thì phải coi như đã lộ và đổi mật khẩu.

---

## 3.6 .gitignore cho dự án Java

```text
# Build
target/
build/
*.class

# IDE
.idea/
*.iml
.vscode/

# OS
.DS_Store
Thumbs.db

# Log, bí mật
*.log
.env
```

- Gradle thêm `.gradle/`. Không bỏ qua `gradle/wrapper/gradle-wrapper.jar` và `mvnw`, vì wrapper cần được commit.
- GitHub có bộ mẫu `.gitignore` theo ngôn ngữ, chọn khi tạo repository.
- File chỉ riêng máy bạn mà không muốn đưa vào `.gitignore` chung: ghi vào `.git/info/exclude`.

---

## 3.7 Câu hỏi ôn tập

1. Kể năm loại file không nên commit.
2. `target/`, `*.log`, `!keep.log`, `/config.yml` bỏ qua những gì?
3. Vì sao `logs/` vẫn hiện trong `git status` dù có `*.log`?
4. Xem các file đang bị bỏ qua thế nào?
5. Tìm dòng nào trong `.gitignore` làm một file bị bỏ qua.
6. Thêm file đã commit vào `.gitignore` có tác dụng không? Sửa thế nào?
7. Đã lỡ commit mật khẩu thì `git rm --cached` có đủ không?
