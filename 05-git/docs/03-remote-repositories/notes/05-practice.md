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
└── 03-remote-repositories/
    ├── theory/
    │   ├── server.git/             bare repository đóng vai máy chủ
    │   ├── an/                     bản làm việc của An
    │   └── binh/                   bản làm việc của Bình
    └── exercises/
        ├── ex01-bare-server/
        ├── ex02-first-push/
        ├── ex03-tracking-status/
        ├── ex04-fetch-vs-pull/
        ├── ex05-divergent-pull/
        ├── ex06-feature-branch/
        ├── ex07-prune/
        ├── ex08-force-with-lease/
        ├── ex09-github-ssh/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng phần

| Phần | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `server.git` | Ghi chú 1 | Không có working tree, chỉ nhận push và fetch |
| `an`, `binh` | Ghi chú 2, 3, 4 | Ahead, behind, diverged, pull rebase và merge, push bị từ chối, lease |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `No configured push destination` | Chưa có remote | `git remote add origin <url>` |
| `has no upstream branch` | Push lần đầu chưa có `-u` | `git push -u origin <nhanh>` |
| `rejected (fetch first)` | Máy chủ có commit mới | `git pull --rebase`, rồi push |
| `rejected (non-fast-forward)` | Đã sửa lịch sử đã push | Đừng sửa lịch sử dùng chung, hoặc lease trên nhánh riêng |
| `rejected (stale info)` | Có người push sau lần fetch cuối | `fetch`, xem lại, rồi quyết định |
| `Need to specify how to reconcile divergent branches` | Pull khi hai bên tách nhau mà chưa cấu hình | `--rebase`, hoặc đặt `pull.rebase` |
| `status` báo up to date nhưng thiếu commit của bạn bè | Chưa fetch | `git fetch` |
| Lịch sử đầy `Merge branch 'main' of ...` | Pull bằng merge | `pull.rebase true` |
| Đăng nhập GitHub bằng mật khẩu bị từ chối | GitHub không nhận mật khẩu qua HTTPS | Token, Credential Manager, hoặc SSH |
| `[origin/...: gone]` | Nhánh trên máy chủ đã xóa | `git branch -d` nhánh cục bộ |

---

## 5.4 Thử nhanh với dòng lệnh

```text
git init --bare server.git
git remote add origin ../server.git
git push -u origin main
git fetch --prune
git branch -vv
git pull --rebase
git push --force-with-lease
```

---

## 5.5 Bài tập

1. **Máy chủ thử**: tạo `server.git`, đẩy một repository có sẵn lên, clone ra hai bản `an` và `binh`.

2. **Push lần đầu**: gặp lại ba lỗi `No configured push destination`, `has no upstream branch`, rồi push thành công với `-u`.

3. **Tình trạng theo dõi**: tạo đủ ahead, behind, diverged. Ghi lại `git status` và `git branch -vv` mỗi lần.

4. **Fetch và pull**: chứng minh `fetch` không đổi file trong working tree còn `pull` thì có.

5. **Pull khi tách nhau**: làm cùng một tình huống hai lần, một lần `--rebase`, một lần `--no-rebase`. So sánh `log --graph`.

6. **Nhánh tính năng**: Bình đẩy `feature/search`, An lấy về và commit thêm, Bình pull lại.

7. **Dọn nhánh**: xóa nhánh trên máy chủ, dùng `fetch --prune` và xử lý nhánh `gone`.

8. **Lease**: tái hiện cả hai kết quả `forced update` và `stale info` của `--force-with-lease`.

9. **GitHub với SSH**: tạo khóa SSH, thêm vào GitHub, tạo repository trống, đổi remote sang SSH và push.

10. **Tìm bug**: một bạn bị từ chối push và gõ chuỗi lệnh sau. Tìm năm vấn đề:

```text
git remote add origin https://an:ghp_abc123@github.com/an/shop.git
git push
# rejected (fetch first)
git push --force
git pull
git commit --amend -m "final"
git push -f origin main
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Remote, bare repository, `origin/main`, `branch -a`, `remote show`.
- `push -u`, upstream, ahead, behind, gone, đẩy và xóa nhánh trên máy chủ, `--prune`.
- `fetch` và `pull`, pull khi tách nhau, rebase hay merge, `pull.rebase`.
- `fetch first`, `non-fast-forward`, `--force-with-lease`, xác thực HTTPS và SSH.
