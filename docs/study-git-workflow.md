# Git 学习分支管理记录

这个仓库用于学习 `shareAI-lab/learn-claude-code`。为了既能保留自己的学习改动，又能持续同步官方更新，约定使用下面的远程仓库和分支方式。

## 远程仓库含义

```text
origin   = 我的 fork，用来 push 自己的学习记录
upstream = 官方仓库，用来 pull 官方更新
```

当前配置应该类似：

```bash
git remote -v
```

```text
origin    https://github.com/xiongkouqin/learn-claude-code.git (fetch)
origin    https://github.com/xiongkouqin/learn-claude-code.git (push)
upstream  https://github.com/shareAI-lab/learn-claude-code.git (fetch)
upstream  https://github.com/shareAI-lab/learn-claude-code.git (push)
```

核心原则：

```text
push 到 origin，从 upstream 拉官方更新。
```

## 分支约定

不要直接在 `main` 上改学习代码。

```text
main  = 尽量保持和官方 upstream/main 一致
study = 我的学习分支，笔记、注释、实验代码都放这里
```

如果还没有创建学习分支：

```bash
git switch -c study
```

如果已经创建过：

```bash
git switch study
```

## 日常学习提交流程

每学一节、写一段笔记、或做一个小实验，就提交一次。

```bash
git status
git add .
git commit -m "study: add s01 notes"
git push -u origin study
```

第一次 push `study` 分支时使用 `-u`，之后可以简化为：

```bash
git push
```

## 同步官方更新

当官方项目更新后，先更新本地 `main`：

```bash
git switch main
git pull upstream main
git push origin main
```

然后把最新的 `main` 合并进自己的学习分支：

```bash
git switch study
git merge main
```

如果出现冲突，先解决冲突，再提交：

```bash
git status
git add .
git commit
git push
```

## 常用检查命令

查看当前分支：

```bash
git branch --show-current
```

查看改了哪些文件：

```bash
git status
```

查看提交历史：

```bash
git log --oneline --graph --decorate --all -20
```

查看远程仓库：

```bash
git remote -v
```

