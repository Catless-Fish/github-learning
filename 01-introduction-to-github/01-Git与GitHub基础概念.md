# 01 · Git 与 GitHub 基础概念

[返回目录](README.md) · [下一篇：分支](02-Branch分支.md)

## 从一篇笔记看三个工具的分工

在 VS Code 写完一段笔记，按下保存，GitHub 上为什么还看不到？因为保存、记录版本和发布到远程是三个不同的动作。

```mermaid
flowchart LR
    A["VS Code 编辑笔记"] -->|保存| B["电脑上的文件"]
    B -->|git add| C["暂存区"]
    C -->|git commit| D["本地 Git 历史"]
    D -->|git push| E["GitHub 远程仓库"]
    E -->|git fetch| F["本地的远程跟踪分支"]
```

| 名称 | 作用 | 例子 |
| --- | --- | --- |
| Git | 分布式版本控制系统，记录快照、比较变化、管理分支 | 断网时仍可查看已有历史、提交和切换本地分支 |
| GitHub | 托管 Git 仓库，提供协作和自动化功能 | 在 PR 中讨论修改，在 Actions 中运行检查 |
| GitHub Desktop | 在电脑上用图形界面执行常用 Git 操作 | 勾选文件，填写摘要，提交后推送 |
| VS Code | 编辑文件，也能调用本机的 Git | 编写 Markdown，查看文件差异 |

GitHub 既可托管公开项目，也可托管私有项目。公开可读与授权他人自由使用代码是两件事，复用前还要查看许可证。

## 仓库里有什么？

普通文件夹能存放文件。一个典型的本地 Git 仓库还会在隐藏的 `.git` 中保存版本数据、分支引用和本地配置。

```text
github-learning/
├── .git/                       Git 管理的历史与配置
├── README.md                   整个仓库的首页
└── 01-introduction-to-github/
    ├── README.md               这一章的目录
    └── 02-Branch分支.md         一篇具体笔记
```

连续保存十次再提交一次，通常只有一次新提交。Git 不会为每次键盘输入建立历史版本。

## 这次学习用到了两个仓库

| 仓库 | 用途 | 操作方式 |
| --- | --- | --- |
| [skills-introduction-to-github](https://github.com/Catless-Fish/skills-introduction-to-github) | 官方实操，机器人按步骤给反馈 | 在网页上创建分支、提交、发起 PR 和合并 |
| [github-learning](https://github.com/Catless-Fish/github-learning) | 长期保存学习笔记 | 本地编辑，检查差异，提交后推送 |

`git clone` 把远程仓库克隆到本地，通常会把来源命名为 `origin`。这个名字是远程地址的别名。两个本地仓库都可以有自己的 `origin`，指向完全不同的地址。

## 动手确认自己在哪里

在笔记仓库的 PowerShell 终端执行下面三条只读命令。

```powershell
git rev-parse --show-toplevel
git remote -v
git status -sb
```

依次核对根目录是否为 `study/github-learning`、远程地址是否包含 `Catless-Fish/github-learning`、当前分支和文件状态是否符合预期。第三条显示的是本地已知的同步状态，查询前不会自动联网更新。

## 自测

1. 断网时写完笔记，能否保存为一个 Git 版本？
2. 只在 VS Code 按下保存，GitHub 上能看到新内容吗？
3. 同时维护两个仓库，怎么确认当前仓库会推送到哪个地址？

<details>
<summary>展开核对答案</summary>

1. 可以。在本地用 `git add` 暂存，再用 `git commit` 提交。恢复网络后再推送。
2. 看不到。保存只更新工作区文件，还需暂存、提交并推送到对应的远程分支。
3. 运行 `git remote -v`，查看目标远程名称旁标有 `(push)` 的地址。两个仓库的 `origin` 可以指向不同地址。

</details>
