# 01 · GitHub 入门学习笔记

[官方教材](https://github.com/skills/introduction-to-github) · [我的练习任务](https://github.com/Catless-Fish/skills-introduction-to-github/issues/1) · [我的 PR #2](https://github.com/Catless-Fish/skills-introduction-to-github/pull/2)

**四节课均已通过。** 这次练习在新分支完成了 3 次提交，修改了 2 个文件，通过 1 个 PR 合入 `main`。

## 一张图看懂这次练习

```mermaid
flowchart TD
    A["从 main 建立 my-first-branch"] --> B["修改 README.md"]
    B --> C["新建 PROFILE.md"]
    C --> D["发起 PR #2，申请合入 main"]
    D --> E["补充学习目标，提交到原分支"]
    E --> F["原 PR 自动更新到 3 次提交"]
    F --> G["合并到 main"]
    G --> H["删除练习分支，保留提交历史"]
```

## 按问题查笔记

| 想弄清的问题 | 笔记 |
| --- | --- |
| 断网还能做什么？ | [01 · Git 与 GitHub](01-Git与GitHub基础概念.md) |
| 分支为什么可以既领先又落后？ | [02 · Branch 分支](02-Branch分支.md) |
| 保存、暂存、提交和推送有什么区别？ | [03 · Commit 提交](03-Commit提交.md) |
| 提了 PR 又改文件，要重新申请吗？ | [04 · Pull Request 合并请求](04-Pull-Request合并请求.md) |
| 删除分支后，提交为什么还在？ | [05 · Merge 合并](05-Merge合并.md) |
| 两个人改了同一行，谁的修改会留下？ | [06 · Merge Conflict 合并冲突](06-Merge-Conflict合并冲突.md) |
| 如何用实际提交验证以上结论？ | [07 · 实践记录与错题总结](07-实践记录与错题总结.md) |

首次学习按 01 → 07 阅读。复习时先做第 07 篇末尾的自测，答不出的题再回查对应章节。

> 图中提交历史从左往右读。字母代表示例提交，七位短编号来自练习仓库。流程图可在 GitHub 的 Markdown 页面查看。
