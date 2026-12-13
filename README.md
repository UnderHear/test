# 给 .env 上把锁

把 `.env` 想成一个小盒子。Git 保存时，git-crypt 会把它锁上。服务器用钥匙打开一次，以后拉取更新就会自动打开。

这里只锁仓库最外层的 `.env`。里面放的是测试用的颜色。

[查看测试记录](TEST.md) · [查看每次提交](https://github.com/UnderHear/test/commits/main/)

## 1. 把钥匙送到服务器

这台电脑已经配好了。在项目文件夹里打开 PowerShell，把下面的 `用户名@服务器地址` 换成你登录服务器时用的名字和地址。

```powershell
scp "$HOME\.git-crypt-keys\test.key" 用户名@服务器地址:~/test.key
```

上锁的盒子已经在 GitHub 上了。上面这行命令单独发送钥匙。**别把钥匙放进仓库，也别发给别人。**

## 2. 第一次在服务器上开锁

用刚才的账号登录 Ubuntu 服务器，运行下面几行。

```bash
chmod 600 ~/test.key
sudo apt update
sudo apt install -y git git-crypt
git clone https://github.com/UnderHear/test.git
cd test
git-crypt unlock ~/test.key
grep -Fx 'DEMO_COLOR=blue' .env
```

看到 `DEMO_COLOR=blue` 就成功了！

## 3. 试试自动开锁

在电脑上把 `.env` 里的 `blue` 改成 `green`，保存后运行下面三行。

```powershell
git add .env
git commit -m "换成绿色"
git push
```

回到服务器刚才的 `test` 文件夹，运行下面两行。

```bash
git pull --ff-only
grep -Fx 'DEMO_COLOR=green' .env
```

看到 `DEMO_COLOR=green` 就说明自动开锁了。以后在这个文件夹里只要运行 `git pull --ff-only`。如果重新克隆，就要再开一次锁。
