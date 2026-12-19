# 2. Merge

## Mục lục

1. [Merge là gì](#21-merge-là-gì)
2. [Fast-forward](#22-fast-forward)
3. [Merge ba chiều](#23-merge-ba-chiều)
4. [--no-ff](#24---no-ff)
5. [Đọc log --graph](#25-đọc-log---graph)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Merge là gì

`git merge ten-nhanh` đưa các commit của nhánh kia **vào nhánh hiện tại**. Luôn chuyển sang nhánh nhận trước:

```text
git switch main
git merge feature/login
```

Git chọn một trong hai cách tùy lịch sử: fast-forward hoặc merge ba chiều.

---

## 2.2 Fast-forward

`main` không có commit mới kể từ khi tạo `feature/login`. Kết quả thật:

```text
$ git merge feature/login
Updating 4f32a7e..9b4745e
Fast-forward
 Login.java | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 Login.java
```

```text
Trước:   4f32a7e (main) ── 9b4745e (feature/login)
Sau:     4f32a7e ── 9b4745e (main, feature/login)
```

Git chỉ **dời con trỏ** `main` tiến lên, không tạo commit mới. Lịch sử thẳng một đường.

---

## 2.3 Merge ba chiều

Cả `main` và `feature/report` đều có commit mới. Kết quả thật:

```text
$ git merge feature/report -m "Merge branch 'feature/report'"
Merge made by the 'ort' strategy.
 Report.java | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 Report.java
```

Git so sánh **ba** phiên bản: commit chung gần nhất, đầu nhánh `main`, đầu nhánh `feature/report`. Kết quả là một **merge commit** có hai commit cha:

```text
$ git log -1 --format="%h parents: %p" 18d7f63
18d7f63 parents: afa47fc 7d7e8ee
```

`afa47fc` là đầu `main`, `7d7e8ee` là đầu `feature/report`.

`ort` là thuật toán merge mặc định từ Git 2.34.

---

## 2.4 --no-ff

Nhánh `fix/typo` có thể fast-forward, nhưng muốn giữ dấu vết "đây là một nhánh đã được merge":

```text
$ git merge --no-ff fix/typo -m "Merge branch 'fix/typo'"
Merge made by the 'ort' strategy.
```

| | Fast-forward | `--no-ff` |
|---|---|---|
| Merge commit | Không | Có |
| Lịch sử | Thẳng, gọn | Thấy rõ từng nhánh |
| Hoàn tác cả nhánh | Phải tìm từng commit | Revert một merge commit |

Các nhóm chọn theo quy ước. GitHub mặc định tạo merge commit khi merge pull request.

| Tùy chọn | Hành vi |
|---|---|
| Không cờ | Fast-forward nếu được, không thì merge ba chiều |
| `--no-ff` | Luôn tạo merge commit |
| `--ff-only` | Chỉ fast-forward, không được thì báo lỗi |

Kết quả thật của `--ff-only` khi hai nhánh đã tách nhau:

```text
hint: Diverging branches can't be fast-forwarded, you need to either:
hint:
hint: 	git merge --no-ff
hint:
hint: or:
hint:
hint: 	git rebase
fatal: Not possible to fast-forward, aborting.
```

---

## 2.5 Đọc log --graph

Kết quả thật của `git log --oneline --graph`:

```text
*   37a705b Merge branch 'fix/typo'
|\  
| * 04891b1 Fix typo
|/  
*   18d7f63 Merge branch 'feature/report'
|\  
| * 7d7e8ee Add report
* | afa47fc Add README
|/  
* 9b4745e Add login
* 4f32a7e Init
```

| Ký hiệu | Nghĩa |
|---|---|
| `*` | Một commit |
| `\|\` | Lịch sử tách hai nhánh |
| `\|/` | Hai nhánh gặp lại |
| Cột trái | Nhánh nhận, cha thứ nhất |
| Cột phải | Nhánh được merge, cha thứ hai |

Thêm `--all` để thấy mọi nhánh, `--decorate` để in tên nhánh cạnh commit. Đặt bí danh cho lệnh hay dùng này: `git config --global alias.lg "log --oneline --graph --all"`.

---

## 2.6 Câu hỏi ôn tập

1. Merge `feature/login` vào `main` thì phải đứng ở nhánh nào?
2. Khi nào Git fast-forward? Lúc đó có tạo commit mới không?
3. Merge ba chiều so sánh ba phiên bản nào?
4. Merge commit khác commit thường ở điểm gì?
5. `--no-ff` và `--ff-only` làm gì?
6. Đọc ký hiệu `|\` và `|/` trong `log --graph`.
7. Ưu, nhược điểm của lịch sử thẳng và lịch sử có merge commit.
