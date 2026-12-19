# 2. Ref và pack

## Mục lục

1. [Ref là gì](#21-ref-là-gì)
2. [HEAD](#22-head)
3. [Nhánh chỉ là một file](#23-nhánh-chỉ-là-một-file)
4. [Các loại ref](#24-các-loại-ref)
5. [Pack và gc](#25-pack-và-gc)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Ref là gì

Mã băm dài 40 ký tự khó nhớ. **Ref** là một cái tên trỏ tới mã đó. Nhánh, tag, `origin/main`, `HEAD` đều là ref.

---

## 2.2 HEAD

Kết quả thật:

```text
$ cat .git/HEAD
ref: refs/heads/main
$ cat .git/refs/heads/main
0a183262435fcd34540187e8caf14a7ef4848f5f
$ git rev-parse HEAD
0a183262435fcd34540187e8caf14a7ef4848f5f
```

- `HEAD` thường trỏ tới **một nhánh**, gọi là ref tượng trưng.
- Nhánh trỏ tới **một commit**.
- Detached HEAD ở phần 02: file `HEAD` chứa thẳng mã commit thay vì `ref: refs/heads/...`.

---

## 2.3 Nhánh chỉ là một file

Kết quả thật:

```text
$ git branch feature
$ cat .git/refs/heads/feature
31f743651a4020fa2bb35870a91f0f5b733e990b
$ git cat-file -t feature
commit
```

Tạo nhánh chỉ là ghi một file chứa mã commit, nên gần như tức thời và không tốn dung lượng. Commit mới thì Git ghi mã mới vào file của nhánh đang đứng.

---

## 2.4 Các loại ref

| Ref | Nằm ở | Ví dụ |
|---|---|---|
| Nhánh cục bộ | `refs/heads/` | `refs/heads/main` |
| Nhánh theo dõi remote | `refs/remotes/` | `refs/remotes/origin/main` |
| Tag | `refs/tags/` | `refs/tags/v1.0.0` |
| Stash | `refs/stash` | `stash@{0}` |
| Pull request trên GitHub | `refs/pull/` | `refs/pull/1/head`, phần 06 |
| Đặc biệt | `.git/` | `HEAD`, `ORIG_HEAD`, `MERGE_HEAD` |

Cú pháp hay dùng với ref:

| Cách viết | Nghĩa |
|---|---|
| `HEAD~2` | Lùi hai đời theo cha thứ nhất |
| `HEAD^2` | Cha thứ hai của merge commit |
| `HEAD^{tree}` | Tree của commit |
| `HEAD:src/A.java` | File trong commit |
| `main@{1}` | Vị trí trước đó của `main`, theo reflog |

---

## 2.5 Pack và gc

Mỗi đối tượng ban đầu là một file nén riêng, gọi là đối tượng rời. Dự án lớn có hàng trăm nghìn file như vậy. `git gc` gom chúng vào **pack**, lưu dạng chênh lệch giữa các phiên bản gần giống nhau. Kết quả thật:

```text
$ git count-objects -v
count: 9
...
$ git gc
$ git count-objects -v
count: 0
in-pack: 9
packs: 1
$ ls .git/objects/pack
pack-9cc17baa....idx
pack-9cc17baa....pack
pack-9cc17baa....rev
```

Ref cũng được gom vào một file:

```text
$ cat .git/packed-refs
# pack-refs with: peeled fully-peeled sorted 
31f743651a4020fa2bb35870a91f0f5b733e990b refs/heads/feature
31f743651a4020fa2bb35870a91f0f5b733e990b refs/heads/main
```

- Git tự chạy `gc` khi đủ nhiều đối tượng rời, ít khi phải gọi tay.
- `gc` cũng xóa đối tượng không còn ai trỏ tới sau khi hết hạn reflog. Đó là lý do commit bị bỏ chỉ cứu được trong thời hạn, như phần 04.
- Push và fetch cũng gửi dữ liệu dạng pack.

---

## 2.6 Câu hỏi ôn tập

1. Ref là gì? Kể bốn loại ref.
2. File `.git/HEAD` thường chứa gì? Khi detached thì sao?
3. Vì sao tạo nhánh trong Git gần như tức thời?
4. `HEAD~2`, `HEAD^2`, `HEAD^{tree}`, `HEAD:src/A.java` nghĩa là gì?
5. Đối tượng rời và pack khác nhau thế nào?
6. `git gc` làm những gì? Liên quan gì tới reflog?
7. `packed-refs` là gì?
