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
└── 05-stash-tags-and-inspection/
    ├── theory/
    │   ├── stash-lab/              Cart.java sửa dở, New.java chưa theo dõi
    │   ├── tag-lab/                ba commit phát hành, server.git để push tag
    │   ├── search-lab/             Price.java qua bốn commit của hai người
    │   └── bisect-lab/             hai mươi commit, check.sh
    └── exercises/
        ├── ex01-stash-switch/
        ├── ex02-stash-untracked/
        ├── ex03-stash-conflict/
        ├── ex04-release-tags/
        ├── ex05-hotfix-from-tag/
        ├── ex06-pickaxe/
        ├── ex07-blame-ignore/
        ├── ex08-bisect-manual/
        ├── ex09-bisect-run-test/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng phần

| Phần | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `stash-lab` | Ghi chú 1 | `pop` và `apply`, `-u`, `-a`, xung đột khi `pop` |
| `tag-lab` | Ghi chú 2 | `cat-file -t`, `push` không đẩy tag, `--follow-tags`, `describe` |
| `search-lab` | Ghi chú 3, 4 | `-S` và `-G` khác nhau, `-L`, `blame`, `--ignore-rev` |
| `bisect-lab` | Ghi chú 4 | Bisect thủ công năm bước, `bisect run`, mã thoát `125` |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Your local changes ... would be overwritten by checkout` | Có thay đổi chưa commit đụng file khác nhánh | `git stash`, hoặc commit |
| Stash xong file mới vẫn nằm lại | Mặc định không cất file chưa theo dõi | `git stash -u` |
| Danh sách stash dài, không nhớ mục nào là gì | Không đặt tên | `git stash -m "..."`, dọn bằng `drop` |
| `pop` xung đột, mục stash vẫn còn | Git giữ lại để an toàn | Giải quyết, `add`, rồi `stash drop` |
| Đồng nghiệp không thấy tag | `git push` không đẩy tag | `git push origin v1.0.0` hoặc `--follow-tags` |
| `tag ... already exists` | Trùng tên | Đặt phiên bản mới, đừng ghi đè tag đã công bố |
| Checkout tag rồi commit, sau đó mất commit | Detached HEAD | `git switch -c` từ tag trước khi sửa |
| `-S` không tìm thấy commit có sửa chuỗi | Số lần xuất hiện không đổi | Dùng `-G` |
| `-L :ham:File.java` báo `no match` | Git không biết file là Java | `*.java diff=java` trong `.gitattributes` |
| Bisect xong vẫn ở detached HEAD | Quên kết thúc | `git bisect reset` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
git stash -u -m "wip"
git stash list
git tag -a v1.0.0 -m "First release"
git push --follow-tags
git log --oneline -S "qty > 10"
git blame -L 3,4 Price.java
git bisect start HEAD v1.0
git bisect run ./check.sh
```

---

## 5.5 Bài tập

1. **Stash rồi chuyển nhánh**: tái hiện lỗi `would be overwritten by checkout`, xử lý bằng stash, sửa lỗi gấp trên nhánh khác, rồi quay lại lấy việc dở.

2. **File chưa theo dõi**: so sánh kết quả `stash`, `stash -u`, `stash -a` với ba loại file: đã theo dõi, mới, bị bỏ qua.

3. **Xung đột khi pop**: tạo xung đột khi `stash pop`, giải quyết và dọn mục stash.

4. **Tag phát hành**: tạo `v1.0.0`, `v1.1.0`, `v2.0.0` annotated theo Semantic Versioning, push lên `server.git`, kiểm tra bằng `git ls-remote --tags origin`.

5. **Hotfix từ tag**: tạo nhánh `hotfix/1.0.1` từ `v1.0.0`, sửa lỗi, tag `v1.0.1`, cherry-pick bản sửa sang `main`.

6. **Pickaxe**: trong dự án Java của bạn, tìm commit đầu tiên thêm một tên hàm bất kỳ bằng `-S`, so sánh với `-G`.

7. **Blame bỏ qua định dạng**: tạo commit đổi thụt lề toàn bộ file, so sánh `blame` thường và `--ignore-rev`, rồi cấu hình `.git-blame-ignore-revs`.

8. **Bisect thủ công**: dựng repository hai mươi commit, giấu lỗi ở một commit ngẫu nhiên, để bạn cùng nhóm tìm bằng bisect và đếm số bước.

9. **Bisect với test**: dự án Gradle hoặc Maven có một test bắt đầu fail ở commit nào đó. Tìm bằng `git bisect run` với lệnh chạy riêng test đó.

10. **Tìm bug**: một bạn gõ chuỗi lệnh sau. Tìm năm vấn đề:

```text
git stash
# New.java vẫn còn trong thư mục, bạn ấy tưởng stash lỗi
git stash
git stash
git tag v1.0.0
git push
# đồng nghiệp hỏi tag đâu
git tag -d v1.0.0 && git tag v1.0.0 HEAD~1 && git push origin --tags --force
git bisect start
git bisect bad
git bisect good v0.9
# tìm ra commit lỗi, đóng terminal đi về
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- `stash`, `pop` và `apply`, `-u` và `-a`, `list`, `show -p`, xung đột khi `pop`.
- Tag lightweight và annotated, push tag, `--follow-tags`, `describe`, Semantic Versioning.
- `log --grep`, `--author`, `-- file`, `-S` và `-G`, `-L`, `show commit:file`.
- `blame`, `--ignore-rev`, `bisect` thủ công và tự động, mã thoát `125`.
