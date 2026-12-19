# 5. Thực hành

## Mục lục

1. [Cấu trúc thư mục gợi ý](#51-cấu-trúc-thư-mục-gợi-ý)
2. [Nội dung từng phần](#52-nội-dung-từng-phần)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc thư mục gợi ý

```text
git-practice/
├── 00-introduction/
├── 01-basic-workflow/
├── 02-branching-and-merging/
├── 03-remote-repositories/
├── 04-rewriting-history/
├── 05-stash-tags-and-inspection/
├── 06-collaboration-workflows/
└── 07-internals-and-best-practices/
    ├── theory/
    │   ├── objects-lab/            Hello.txt, Copy.txt, src/A.java
    │   ├── hooks-lab/              pre-commit, commit-msg, .githooks
    │   └── eol-lab/                Crlf.txt, .gitattributes, .env bị lộ
    └── exercises/
        ├── ex01-hash-object/
        ├── ex02-walk-commit/
        ├── ex03-branch-file/
        ├── ex04-gc-pack/
        ├── ex05-pre-commit/
        ├── ex06-commit-msg/
        ├── ex07-shared-hooks/
        ├── ex08-gitattributes/
        ├── ex09-leaked-secret/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng phần

| Phần | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `objects-lab` | Ghi chú 1, 2 | Số đối tượng sau mỗi bước, blob dùng chung, file nhánh, `gc` |
| `hooks-lab` | Ghi chú 3 | Hook chặn commit, `--no-verify`, `core.hooksPath` |
| `eol-lab` | Ghi chú 4 | `ls-files --eol` trước và sau `.gitattributes`, secret còn trong lịch sử |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Hook không chạy | Còn đuôi `.sample`, hoặc thiếu quyền chạy | Đổi tên, `chmod +x` |
| Người khác không có hook của bạn | `.git/hooks` không được commit | Thư mục `.githooks` và `core.hooksPath` |
| Quy tắc bị lách bằng `--no-verify` | Hook máy khách chỉ là lưới an toàn | Kiểm lại ở CI, branch protection |
| Commit chậm vài phút | Hook chạy cả bộ test | Chỉ để kiểm tra nhanh trong hook |
| `diff` báo đổi mọi dòng dù không sửa gì | Lẫn CRLF và LF | `.gitattributes` với `text=auto eol=lf` |
| `warning: ... CRLF will be replaced by LF` | Git đang chuẩn hóa theo quy tắc | Bình thường, commit lại một lần |
| Script `.sh` lỗi `\r` trên Linux | File mang CRLF | `*.sh text eol=lf` |
| Đã `rm --cached .env` nhưng mật khẩu vẫn tìm thấy | Còn trong commit cũ | Đổi mật khẩu, rồi xóa khỏi lịch sử |
| Thư mục `.git` rất lớn | File nhị phân lớn từng được commit | Không commit file build, dùng Git LFS cho file lớn |

---

## 5.4 Thử nhanh với dòng lệnh

```text
git hash-object Hello.txt
git cat-file -t HEAD
git cat-file -p HEAD^{tree}
cat .git/HEAD
git count-objects -v
git config core.hooksPath .githooks
git ls-files --eol
git log --all -S "PASSWORD"
```

---

## 5.5 Bài tập

1. **hash-object**: tính mã của ba chuỗi bằng `--stdin`, so sánh với bạn cùng nhóm trên máy khác.

2. **Đi từ commit xuống file**: từ `HEAD`, dùng `cat-file -p` đi qua commit, tree, tree con tới nội dung một file Java, không dùng lệnh nào khác.

3. **Nhánh là một file**: tạo nhánh bằng `git branch`, đọc file trong `.git/refs/heads`. Thử chuyển sang detached HEAD và đọc lại `.git/HEAD`.

4. **gc**: đếm đối tượng rời trước và sau `git gc` trên một dự án thật, xem `packed-refs`.

5. **pre-commit**: viết hook chặn commit có `System.out.println` hoặc `printStackTrace` trong file Java.

6. **commit-msg**: viết hook kiểm tra Conventional Commits, thử năm message đúng và sai.

7. **Chia sẻ hook**: chuyển hai hook trên vào `.githooks`, commit, clone sang thư mục khác và bật bằng `core.hooksPath`.

8. **.gitattributes**: tạo file CRLF, thêm `.gitattributes`, so sánh `ls-files --eol` trước và sau. Thêm quy tắc cho `.sh`, `.bat`, `.png`, `.jar`.

9. **Secret bị lộ**: commit một `.env` giả, gỡ bằng `rm --cached`, chứng minh vẫn còn trong lịch sử, viết ra ba bước xử lý đúng.

10. **Tìm bug**: một repository có tình trạng sau. Tìm năm vấn đề:

```text
.git/hooks/pre-commit.sample      bạn ấy đã sửa nội dung, tin rằng hook đang chạy
.git/hooks/commit-msg             chạy toàn bộ test, mất bốn phút
.gitignore                        không có
application.yml                   chứa mật khẩu database thật
Thành viên dùng Windows báo diff đổi mọi dòng sau mỗi lần mở file
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- blob, tree, commit, tag, `hash-object`, `cat-file`, commit là ảnh chụp.
- `HEAD`, nhánh là một file, các loại ref, `HEAD~2` và `HEAD^2`, pack và `gc`.
- `pre-commit`, `commit-msg`, `--no-verify`, `core.hooksPath`.
- CRLF và LF, `core.autocrlf`, `.gitattributes`, xử lý secret bị lộ, danh sách thói quen tốt.
