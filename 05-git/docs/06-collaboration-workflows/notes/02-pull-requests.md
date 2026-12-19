# 2. Pull request

## Mục lục

1. [Pull request là gì](#21-pull-request-là-gì)
2. [Mở pull request](#22-mở-pull-request)
3. [Xem thay đổi của pull request ở máy](#23-xem-thay-đổi-của-pull-request-ở-máy)
4. [Review](#24-review)
5. [Bảo vệ nhánh main](#25-bảo-vệ-nhánh-main)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Pull request là gì

Pull request, GitLab gọi là merge request, là **lời đề nghị** merge một nhánh vào nhánh khác. Nó không phải lệnh Git, mà là tính năng của GitHub, GitLab, Bitbucket. Một pull request gồm:

- Nhánh nguồn và nhánh đích, ví dụ `feature/search` vào `main`.
- Tiêu đề, mô tả.
- Danh sách commit và diff.
- Bình luận review trên từng dòng.
- Kết quả CI: build, test.

---

## 2.2 Mở pull request

Sau khi push nhánh, GitHub hiện nút **Compare & pull request**. Hoặc dùng GitHub CLI:

```text
gh pr create --base main --title "feat(search): add search box" --body "Closes #12"
```

Mô tả tốt trả lời ba câu:

| Câu hỏi | Ví dụ |
|---|---|
| Làm gì | Thêm ô tìm kiếm sản phẩm theo tên |
| Vì sao | Issue #12, người dùng không tìm được sản phẩm |
| Kiểm tra thế nào | Test `SearchServiceTest`, ảnh chụp màn hình |

- Viết `Closes #12` trong mô tả, issue sẽ tự đóng khi pull request được merge.
- Chưa xong nhưng muốn xin góp ý sớm: mở ở chế độ **Draft**.
- Thư mục `.github/pull_request_template.md` cho mẫu mô tả mặc định.

---

## 2.3 Xem thay đổi của pull request ở máy

Nhánh `feature` có hai commit, trong lúc đó `main` có thêm `fix: main change`. Kết quả thật:

```text
$ git log --oneline main..feature
1505f70 test: cover F
4511cc7 feat: add F
```

`main..feature` nghĩa là commit có trong `feature` mà `main` chưa có, đúng danh sách commit của pull request.

So sánh hai dấu chấm và ba dấu chấm với `diff`, kết quả thật:

```text
$ git diff --stat main..feature
 F.txt | 2 ++
 M.txt | 1 -
$ git diff --stat main...feature
 F.txt | 2 ++
```

| Cách viết | So sánh |
|---|---|
| `diff main..feature` | Đỉnh `main` với đỉnh `feature`. Thấy cả `M.txt` bị "xóa", thực ra là `main` mới thêm |
| `diff main...feature` | Điểm tách nhánh với đỉnh `feature`. Chỉ thay đổi của nhánh, giống tab Files changed |

Điểm tách nhánh lấy bằng `git merge-base main feature`, ở đây là commit `Base`.

GitHub lưu mỗi pull request dưới ref `refs/pull/<số>/head`. Mô phỏng trên bare repository, kết quả thật:

```text
$ git fetch origin pull/1/head:pr-1
From ../gh
 * [new ref]         refs/pull/1/head -> pr-1
```

Sau đó `git switch pr-1` để chạy thử code. Với GitHub CLI: `gh pr checkout 1`.

---

## 2.4 Review

Người review:

- Đọc mô tả trước, rồi đọc diff.
- Kéo về chạy thử khi thay đổi lớn.
- Góp ý cụ thể, giải thích lý do, phân biệt bắt buộc sửa và gợi ý.
- Chọn **Approve**, **Request changes** hoặc **Comment**.

Người viết:

- Pull request nhỏ, một mục đích.
- Tự review diff của mình trước khi gửi.
- Sửa theo góp ý bằng commit mới rồi `push`. Người review thấy rõ phần đã sửa.
- Trả lời từng bình luận, không tự ý bấm resolve hộ.

---

## 2.5 Bảo vệ nhánh main

Cấu hình trong Settings, Branches, hoặc Rulesets:

| Quy tắc | Tác dụng |
|---|---|
| Require a pull request before merging | Cấm push thẳng lên `main` |
| Required approvals | Cần ít nhất một người duyệt |
| Require status checks to pass | CI phải xanh |
| Block force pushes | Cấm `push --force` |
| Require linear history | Chỉ cho squash hoặc rebase |

File `.github/CODEOWNERS` tự yêu cầu đúng người review theo thư mục, ví dụ mọi thay đổi trong `db/` cần nhóm DBA duyệt.

---

## 2.6 Câu hỏi ôn tập

1. Pull request có phải lệnh Git không?
2. Mô tả pull request tốt cần trả lời những câu nào?
3. `Closes #12` làm gì? Draft pull request dùng khi nào?
4. `git log main..feature` liệt kê gì?
5. `diff main..feature` và `diff main...feature` khác nhau thế nào? Cái nào giống tab Files changed?
6. Lấy code của pull request số 1 về máy thế nào?
7. Kể ba quy tắc bảo vệ nhánh `main`.
8. CODEOWNERS dùng để làm gì?
