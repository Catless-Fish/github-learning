# 04 · Pull Request 合并请求

[返回目录](README.md) · [下一篇：合并](05-Merge合并.md)

## 先看方向，再点创建

Pull Request（PR）把希望合入的修改、讨论、审查和自动检查集中在同一个页面。创建 PR 后，目标分支尚未因此改变。

```mermaid
flowchart LR
    C["Compare 来源分支<br/>my-first-branch"] -->|提出修改| P["PR #2<br/>比较、讨论、检查"]
    P -->|执行合并后| B["Base 目标分支<br/>main"]
```

在 GitHub 的选择框里，左边是接收修改的 **base**，右边是提供修改的 **compare**。读作“我要把右边的改动合到左边”。

| 操作 | 会发生什么 |
| --- | --- |
| git push | 把本地提交推送到远程分支 |
| git pull | 获取远程更新并整合进本地当前分支 |
| Open a pull request | 请求把来源分支的修改合入目标分支，供人和自动化工具检查 |
| Merge pull request | 在满足仓库要求后实际合并 |

有些仓库要求他人批准或通过指定检查才能合并。个人练习仓库也可以允许作者自行合并。

## 我的 PR 为什么从 2 次提交变成了 3 次？

[PR #2 · Add my first file](https://github.com/Catless-Fish/skills-introduction-to-github/pull/2) 打开后，我又往同一个来源分支提交了学习目标。

```mermaid
sequenceDiagram
    participant S as my-first-branch
    participant P as PR #2
    participant M as main
    S->>P: 以两次提交发起 PR
    Note over P: 2 个提交，2 个变更文件
    S->>P: 再次修改 PROFILE.md 并推送
    Note over P: 3 个提交，仍是 2 个变更文件
    P->>M: 执行 Merge
    Note over M: 合并后才包含这些改动
```

只要 PR 仍然打开，推送到原来的来源分支，PR 就会跟着更新。仅在电脑上保存文件或提交到本地，还不会更新 GitHub 的 PR。

## 看懂 PR 页面

| 页面 | 想回答的问题 | 本次练习 |
| --- | --- | --- |
| Conversation | 为什么改？还有什么需要讨论？ | [查看 PR 描述和时间线](https://github.com/Catless-Fish/skills-introduction-to-github/pull/2) |
| Commits | 修改分几次完成？ | [3 次提交](https://github.com/Catless-Fish/skills-introduction-to-github/pull/2/commits) |
| Files changed | 最终相较于共同起点改了哪些文件？ | [README.md 和 PROFILE.md](https://github.com/Catless-Fish/skills-introduction-to-github/pull/2/files) |
| Checks | 有哪些针对 PR 的自动检查？ | 教学流程也可以在 [Actions](https://github.com/Catless-Fish/skills-introduction-to-github/actions) 中追踪 |

绿色加号表示新增行，红色减号表示删除行。修改一行文字通常会显示为删除旧行、增加新行。阅读时要看改动前后的语义。

## 如何判断 PR 已经合并？

```text
Open ── 执行合并 ──────▶ Merged
  └── 直接关闭且未合并 ─▶ Closed
```

两条路径都会结束当前审查。只看到“关闭”不足以证明已合入，需要确认页面上的 Merged 标记或合并记录。

## 自测

1. 要把 `my-first-branch` 的修改合入 `main`，base 和 compare 怎么选？
2. 打开 PR 后发现错别字，如何让原 PR 显示修正？
3. 为什么 PR #2 有 3 次提交，却只显示 2 个变更文件？

<details>
<summary>展开核对答案</summary>

1. base 选接收修改的 `main`，compare 选提供修改的 `my-first-branch`。
2. 在同一个来源分支上修正、提交并推送。仍打开的 PR 会自动更新，无需另建 PR。
3. 第 3 次提交再次修改了 `PROFILE.md`。最终有差异的文件仍只有 `README.md` 和 `PROFILE.md`。

</details>
