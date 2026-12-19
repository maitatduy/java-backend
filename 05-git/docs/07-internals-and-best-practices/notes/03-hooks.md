# 3. Hook

## Mục lục

1. [Hook là gì](#31-hook-là-gì)
2. [pre-commit](#32-pre-commit)
3. [commit-msg](#33-commit-msg)
4. [Bỏ qua hook](#34-bỏ-qua-hook)
5. [Chia sẻ hook cho cả nhóm](#35-chia-sẻ-hook-cho-cả-nhóm)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Hook là gì

Hook là script Git **tự chạy** tại một thời điểm, ví dụ trước khi commit. Script trả mã thoát khác `0` thì Git dừng thao tác.

Repository mới có sẵn các mẫu. Kết quả thật, xếp lại thành cột cho gọn:

```text
$ ls .git/hooks
applypatch-msg.sample      pre-commit.sample          pre-receive.sample
commit-msg.sample          pre-merge-commit.sample    prepare-commit-msg.sample
fsmonitor-watchman.sample  pre-push.sample            push-to-checkout.sample
post-update.sample         pre-rebase.sample          sendemail-validate.sample
pre-applypatch.sample      update.sample
```

Bỏ đuôi `.sample` để bật. Hook hay dùng:

| Hook | Chạy khi | Dùng để |
|---|---|---|
| `pre-commit` | Trước khi tạo commit | Kiểm tra code đã `add`: format, lint, debug còn sót |
| `commit-msg` | Sau khi có message | Kiểm tra quy ước message |
| `pre-push` | Trước khi push | Chạy test nhanh |
| `pre-receive`, `update` | Trên máy chủ | Từ chối push vi phạm quy tắc |

---

## 3.2 pre-commit

File `.git/hooks/pre-commit`, chặn commit có thêm `System.out.println`:

```sh
#!/bin/sh
if git diff --cached -U0 -- '*.java' | grep -q '^+.*System\.out\.println'; then
  echo "pre-commit: remove System.out.println before committing" >&2
  exit 1
fi
```

Cấp quyền chạy: `chmod +x .git/hooks/pre-commit`. Thử với file có dòng in debug, kết quả thật:

```text
$ git commit -m "feat: add A"
pre-commit: remove System.out.println before committing
$ echo $?
1
$ git log --oneline
fatal: your current branch 'main' does not have any commits yet
```

Commit không được tạo.

- `git diff --cached`: chỉ xét phần đã `add`, đúng thứ sắp được commit.
- Hook chạy trên mọi commit nên phải **nhanh**. Việc lâu như chạy toàn bộ test để cho CI.

---

## 3.3 commit-msg

Git truyền đường dẫn file chứa message vào `$1`:

```sh
#!/bin/sh
if ! head -1 "$1" | grep -qE '^(feat|fix|docs|test|refactor|perf|style|build|ci|chore)(\([a-z0-9-]+\))?!?: .+'; then
  echo "commit-msg: use Conventional Commits, e.g. feat(cart): add total" >&2
  exit 1
fi
```

Kết quả thật:

```text
$ git commit -m "add A"
commit-msg: use Conventional Commits, e.g. feat(cart): add total
$ git commit -m "feat(core): add A"
[main (root-commit) d925981] feat(core): add A
 1 file changed, 3 insertions(+)
```

---

## 3.4 Bỏ qua hook

Kết quả thật:

```text
$ git commit -am "whatever" --no-verify
$ git log --oneline
8e46131 whatever
d925981 feat(core): add A
```

`--no-verify`, viết tắt `-n`, bỏ qua `pre-commit` và `commit-msg`. Hook phía máy khách chỉ là **lưới an toàn**, ai cũng tắt được. Quy tắc bắt buộc phải kiểm lại ở CI hoặc branch protection, phần 06.

---

## 3.5 Chia sẻ hook cho cả nhóm

Thư mục `.git/hooks` **không được commit**, nên hook không tự đến máy người khác. Cách đơn giản: để hook trong một thư mục của repository và trỏ Git vào đó. Kết quả thật:

```text
$ mkdir .githooks && cp commit-msg .githooks/
$ git config core.hooksPath .githooks
$ git commit -m "bad message"
commit-msg: use Conventional Commits, e.g. feat(cart): add total
$ git ls-files
.githooks/commit-msg
a.txt
```

Mỗi người clone về vẫn phải tự chạy `git config core.hooksPath .githooks` một lần, có thể ghi vào README. Hệ Java hay dùng thêm plugin Gradle hoặc Maven để cài hook tự động khi build, còn hệ JavaScript dùng Husky.

---

## 3.6 Câu hỏi ôn tập

1. Hook là gì? Khi nào Git dừng thao tác?
2. Kể bốn hook và thời điểm chạy.
3. Vì sao `pre-commit` nên dùng `git diff --cached`?
4. `commit-msg` nhận message qua đâu?
5. Bỏ qua hook thế nào? Vì sao vẫn cần CI?
6. Vì sao hook không tự chia sẻ khi clone? Chia sẻ bằng `core.hooksPath` thế nào?
