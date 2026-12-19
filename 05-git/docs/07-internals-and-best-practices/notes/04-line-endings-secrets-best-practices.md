# 4. Xuống dòng, secret và thực hành tốt

## Mục lục

1. [Vấn đề xuống dòng](#41-vấn-đề-xuống-dòng)
2. [core.autocrlf](#42-coreautocrlf)
3. [.gitattributes](#43-gitattributes)
4. [Lỡ commit secret](#44-lỡ-commit-secret)
5. [Danh sách thực hành tốt](#45-danh-sách-thực-hành-tốt)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Vấn đề xuống dòng

| Hệ điều hành | Ký tự xuống dòng |
|---|---|
| Windows | CRLF, `\r\n` |
| Linux, macOS | LF, `\n` |

Nhóm có cả Windows và Linux mà không thống nhất thì mỗi lần mở file bằng editor khác, mọi dòng đều hiện là thay đổi trong `diff`. Script `.sh` mang CRLF lên Linux còn chạy lỗi.

---

## 4.2 core.autocrlf

Git cho Windows đặt sẵn ở cấp hệ thống, kết quả thật trên máy thử:

```text
$ git config --show-origin --system core.autocrlf
file:C:/Program Files/Git/etc/gitconfig	true
```

So sánh, kết quả thật với file `Crlf.txt` có CRLF:

```text
$ git -c core.autocrlf=false add Crlf.txt
$ git ls-files --eol Crlf.txt
i/crlf  w/crlf  attr/                 	Crlf.txt
$ git -c core.autocrlf=true add Crlf.txt
$ git ls-files --eol Crlf.txt
i/lf    w/crlf  attr/                 	Crlf.txt
```

`i/` là trong repository, `w/` là trong working tree.

| Giá trị | Khi `add` | Khi checkout | Hợp với |
|---|---|---|---|
| `true` | CRLF thành LF | LF thành CRLF | Windows |
| `input` | CRLF thành LF | Giữ nguyên | Linux, macOS |
| `false` | Giữ nguyên | Giữ nguyên | Khi đã dùng `.gitattributes` |

Nhược điểm: đây là cấu hình **của từng máy**, không ai bảo đảm cả nhóm đặt giống nhau.

---

## 4.3 .gitattributes

File `.gitattributes` được commit, nên cả nhóm dùng chung quy tắc:

```text
* text=auto eol=lf
*.bat text eol=crlf
*.png binary
```

Kết quả thật:

```text
$ git add .gitattributes Crlf.txt
warning: in the working copy of 'Crlf.txt', CRLF will be replaced by LF the next time Git touches it
$ git ls-files --eol
i/lf    w/lf    attr/text=auto eol=lf 	.gitattributes
i/lf    w/crlf  attr/text=auto eol=lf 	Crlf.txt
```

Xóa file rồi checkout lại, file trên máy cũng thành LF. Kết quả thật của `od -c Crlf.txt`:

```text
0000000   l   i   n   e   1  \n   l   i   n   e   2  \n
```

- `text=auto`: Git tự nhận file văn bản và chuẩn hóa về LF trong repository.
- `eol=lf`: checkout ra cũng là LF, kể cả trên Windows. IntelliJ và VS Code đọc LF bình thường.
- `*.bat`: script Windows cần CRLF.
- `binary`: không đổi xuống dòng, không diff từng dòng.
- `.gitattributes` còn dùng cho `diff=java` ở phần 05.

---

## 4.4 Lỡ commit secret

Commit file `.env` chứa mật khẩu, rồi nhận ra và gỡ khỏi Git:

```text
$ git rm --cached .env
$ echo ".env" > .gitignore
$ git add .gitignore
$ git commit -m "chore: stop tracking .env"
```

Mật khẩu **vẫn nằm trong lịch sử**, kết quả thật:

```text
$ git log --oneline -S SuperSecret123 --all
28c27c7 chore: stop tracking .env
45798f5 feat: initial app
$ git show HEAD~1:.env
DB_PASSWORD=SuperSecret123
```

Ai clone repository cũng đọc được. Cách xử lý đúng thứ tự:

1. **Đổi mật khẩu, thu hồi token ngay**. Đây là bước quan trọng nhất: đã push thì coi như đã lộ, kể cả khi xóa sau vài phút.
2. Xóa khỏi lịch sử bằng công cụ chuyên dụng như `git filter-repo`, cài riêng vì không có sẵn. Kết quả thật trên máy thử: `git: 'filter-repo' is not a git command.` Hoặc dùng BFG Repo-Cleaner.
3. Push ép và báo mọi người clone lại, vì đây là viết lại lịch sử dùng chung.

Phòng ngừa:

- Đưa `.env`, `*.pem`, `application-local.yml` vào `.gitignore` từ đầu.
- Đọc secret từ biến môi trường, như phần cấu hình của Spring.
- Bật secret scanning và push protection của GitHub, hoặc hook `pre-commit` quét secret.
- Đọc `git diff --cached` trước mỗi commit.

---

## 4.5 Danh sách thực hành tốt

| Nhóm | Thói quen |
|---|---|
| Commit | Nhỏ, một mục đích, build được, message theo Conventional Commits |
| Trước commit | `git status`, `git diff --cached` |
| Nhánh | Mỗi việc một nhánh ngắn từ `main` mới nhất |
| Đồng bộ | `fetch` thường xuyên, `pull.rebase true` cho commit chưa push |
| Lịch sử | Dọn bằng `rebase -i` trước pull request, không viết lại lịch sử dùng chung |
| Hoàn tác | Đã push thì `revert`, chưa push thì `reset` hoặc `amend` |
| Push ép | Chỉ trên nhánh riêng, luôn `--force-with-lease` |
| Repository | `.gitignore`, `.gitattributes` ngay từ commit đầu |
| Bảo mật | Không commit secret, file build, file cấu hình máy cá nhân |
| Tự động hóa | Hook cho kiểm tra nhanh, CI và branch protection cho quy tắc bắt buộc |
| Khi rối | `git status` đọc kỹ gợi ý, `git reflog` trước khi hoảng |

---

## 4.6 Câu hỏi ôn tập

1. Windows và Linux dùng ký tự xuống dòng nào? Gây vấn đề gì?
2. `core.autocrlf` có ba giá trị nào? Mỗi giá trị làm gì?
3. Đọc dòng `i/lf    w/crlf` của `ls-files --eol`.
4. Vì sao `.gitattributes` tốt hơn `core.autocrlf` cho cả nhóm?
5. Gỡ `.env` bằng `rm --cached` có xóa mật khẩu khỏi lịch sử không? Chứng minh thế nào?
6. Lỡ push mật khẩu thì việc đầu tiên phải làm là gì?
7. Kể năm thói quen Git tốt.
