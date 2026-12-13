# .env 自动解密测试记录

2026 年 12 月 13 日，测试通过。只用一次钥匙，连续两次从 GitHub 拉取，颜色都跟着变了。

测试只用了颜色。发布端是 Windows，使用 Git 2.45.1 和 git-crypt 0.7.0。服务器由本机的 Ubuntu 22.04（WSL）模拟，使用 Git 2.34.1 和 git-crypt 0.6.0。

## 实际结果

先用本地临时仓库试了一次，确认能从蓝色变成绿色。随后换成 GitHub 的 `main` 分支，重新克隆并完成了下面的测试。

| GitHub 提交 | Ubuntu 做了什么 | Git 保存的 .env | Ubuntu 文件夹里的 .env |
| --- | --- | --- | --- |
| [c9fa4fc](https://github.com/UnderHear/test/commit/c9fa4fc1488fb5e5add8e322e28986f9587b48c9) | 克隆，还没给钥匙 | 38 字节密文 | 和 Git 中的密文逐字节相同 |
| [c9fa4fc](https://github.com/UnderHear/test/commit/c9fa4fc1488fb5e5add8e322e28986f9587b48c9) | 用钥匙解锁一次 | 38 字节密文 | `DEMO_COLOR=blue` |
| [2542c2d](https://github.com/UnderHear/test/commit/2542c2db11d9cb3094b4e10f3de2380e1982c498) | 第一次 `git pull --ff-only` | 39 字节密文 | `DEMO_COLOR=green` |
| [1059836](https://github.com/UnderHear/test/commit/10598366ab5db2e7b65e2d2308372fa40ce4f28d) | 第二次 `git pull --ff-only` | 38 字节密文 | `DEMO_COLOR=blue` |

两次拉取都在同一个文件夹里完成，中间没有再运行 `git-crypt unlock`。每次都核对了提交编号和文件内容，`git status --porcelain` 均无输出。最后恢复成蓝色，方便照着 [README](README.md) 再试一次。

## 怎样复查

在 Ubuntu 的仓库目录里运行下面几行，不需要钥匙。它会直接检查 Git 保存的三个版本，确认每一份都有 git-crypt 文件头，也找不到测试变量名和颜色明文。

```bash
python3 - <<'PY'
import subprocess

for commit, size in [('c9fa4fc', 38), ('2542c2d', 39), ('1059836', 38)]:
    data = subprocess.check_output(['git', 'cat-file', 'blob', commit + ':.env'])
    assert len(data) == size and data.startswith(b'\x00GITCRYPT\x00')
    assert all(word not in data for word in (b'DEMO_COLOR', b'blue', b'green'))
    print(commit, len(data), 'PASS')
PY
```

看到三行 `PASS` 就说明三个版本都通过了检查。要亲手试一次自动解密，请按 [README 第 3 步](README.md#3-试试自动开锁) 操作。
