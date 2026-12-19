# 1. Đối tượng Git

## Mục lục

1. [Git là kho nội dung theo địa chỉ](#11-git-là-kho-nội-dung-theo-địa-chỉ)
2. [blob](#12-blob)
3. [tree](#13-tree)
4. [commit](#14-commit)
5. [Bốn loại đối tượng](#15-bốn-loại-đối-tượng)
6. [Hệ quả thực tế](#16-hệ-quả-thực-tế)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Git là kho nội dung theo địa chỉ

Mọi thứ Git lưu là một **đối tượng** trong `.git/objects`. Tên của đối tượng là mã băm SHA-1 tính từ **nội dung** của nó. Cùng nội dung thì cùng mã, ở mọi máy.

Repository mới tạo chưa có đối tượng nào, kết quả thật:

```text
$ git init r && cd r
$ find .git/objects -type f | wc -l
0
```

---

## 1.2 blob

Blob lưu **nội dung một file**, không có tên file. Kết quả thật:

```text
$ echo "hello" > Hello.txt
$ git hash-object Hello.txt
ce013625030ba8dba906f756967f9e9ca394464a
$ echo "hello" | git hash-object --stdin
ce013625030ba8dba906f756967f9e9ca394464a
```

Hai cách cho cùng mã vì cùng nội dung. `hash-object` chỉ tính, chưa lưu. `git add` mới lưu:

```text
$ git add Hello.txt
$ find .git/objects -type f
.git/objects/ce/013625030ba8dba906f756967f9e9ca394464a
$ git cat-file -t ce01362
blob
$ git cat-file -p ce01362
hello
```

- Hai ký tự đầu của mã làm tên thư mục, phần còn lại làm tên file.
- `cat-file -t` cho loại, `-p` in nội dung.
- Vì vậy ở phần 04, file đã `add` rồi `reset --hard` vẫn tìm lại được bằng `fsck`.

---

## 1.3 tree

Tree giống **một thư mục**: danh sách tên file kèm blob, tên thư mục con kèm tree. Kết quả thật sau khi commit thêm `Copy.txt` cùng nội dung và thư mục `src`:

```text
$ git cat-file -p HEAD^{tree}
100644 blob ce013625030ba8dba906f756967f9e9ca394464a	Copy.txt
100644 blob ce013625030ba8dba906f756967f9e9ca394464a	Hello.txt
040000 tree b83b2d230f4af0992ac20b9ad2db74ea78dd6d58	src
$ git cat-file -p HEAD:src
100644 blob a869c28495266ce277963307009946887ad25470	A.java
```

- `Copy.txt` và `Hello.txt` dùng **chung một blob**. Git không lưu trùng nội dung.
- `100644` là file thường, `100755` là file chạy được, `040000` là thư mục.
- Tên file nằm trong tree, không nằm trong blob.

---

## 1.4 commit

Kết quả thật của commit đầu tiên:

```text
$ git cat-file -p HEAD
tree d9e6cb03268ecabd5bcf4f43336176bf58c43eef
author An Nguyen <an@example.com> 1797621985 +0700
committer An Nguyen <an@example.com> 1797621985 +0700

Add hello
```

Commit thứ hai có thêm dòng `parent`:

```text
tree fa6107b97fa0466c751b8e50ed43fef67f2161f4
parent 0a183262435fcd34540187e8caf14a7ef4848f5f
author An Nguyen <an@example.com> 1797621987 +0700
```

Một commit gồm: tree gốc của **toàn bộ dự án** lúc đó, commit cha, tác giả, người commit, thời điểm, message. Merge commit có hai dòng `parent`.

```text
commit ──► tree ──► blob   Hello.txt
   │          ├──► blob   Copy.txt, cùng blob trên
   │          └──► tree   src ──► blob A.java
   ▼
parent commit
```

Sau hai commit, kho có năm đối tượng: một blob, hai tree, hai commit. Kết quả thật: `find .git/objects -type f | wc -l` in ra `5`.

---

## 1.5 Bốn loại đối tượng

| Loại | Lưu | Xem |
|---|---|---|
| blob | Nội dung file | `git cat-file -p <mã>` |
| tree | Tên file, quyền, mã blob và tree con | `git cat-file -p HEAD^{tree}` |
| commit | Tree, cha, tác giả, message | `git cat-file -p HEAD` |
| tag | Tag annotated, phần 05 | `git cat-file -p v1.0.0` |

---

## 1.6 Hệ quả thực tế

- **Commit là ảnh chụp**, không phải danh sách thay đổi. Diff được tính khi cần bằng cách so hai tree.
- **Đổi bất cứ gì thì mã đổi**: message, tác giả, cha. Vì vậy `amend`, `rebase`, `cherry-pick` tạo commit mã mới, như phần 04.
- **Mã commit bảo đảm toàn vẹn**: mã commit phụ thuộc tree, tree phụ thuộc blob, nên sửa một byte ở commit cũ sẽ đổi mã mọi commit sau.
- **Đổi tên file rẻ**: blob giữ nguyên, chỉ tree đổi.
- Mặc định hiện vẫn là SHA-1: `git rev-parse --show-object-format` in ra `sha1`. Git đã hỗ trợ SHA-256: tạo bằng `git init --object-format=sha256` thì mã của `hello` dài 64 ký tự, bắt đầu bằng `2cf8d83d`.

---

## 1.7 Câu hỏi ôn tập

1. Tên của một đối tượng Git được tính từ đâu?
2. Blob lưu gì? Có lưu tên file không?
3. `hash-object` và `git add` khác nhau thế nào?
4. Tree lưu gì? Hai file cùng nội dung được lưu mấy lần?
5. Một commit gồm những thông tin nào? Merge commit khác gì?
6. Vì sao commit là ảnh chụp chứ không phải danh sách thay đổi?
7. Vì sao `amend` tạo commit có mã mới?
