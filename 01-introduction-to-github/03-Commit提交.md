# 03 · Commit 提交

[返回目录](README.md) · [下一篇：合并请求](04-Pull-Request合并请求.md)

## 一次提交究竟记录什么？

提交记录一个项目快照，并关联父提交、作者、提交者、时间和说明。Git 可以通过比较相邻快照，展示增加和删除的内容。

```mermaid
flowchart TD
    W["工作区 · 文件当前的内容"] -->|git add| I["暂存区 · 下次准备提交的内容"]
    I -->|git commit| L["本地仓库 · 已记录的版本"]
    L -->|git push| R["远程仓库 · 与别人共享的版本"]
    R -->|git fetch| T["本地更新 origin/main 等引用"]
    T -->|合并或变基| L
```

### 一个最容易踩的坑

假设笔记原来只有标题。先写正文并暂存，然后又加一张图，接着直接执行普通的 `git commit`。

| 时刻 | 工作区 | 暂存区 | 最新提交 |
| --- | --- | --- | --- |
| 写完正文 | 标题＋正文 | 标题 | 标题 |
| 执行 git add | 标题＋正文 | 标题＋正文 | 标题 |
| 继续添加图 | 标题＋正文＋图 | 标题＋正文 | 标题 |
| 执行 git commit | 标题＋正文＋图 | 标题＋正文 | 标题＋正文 |

**图还留在工作区。** 若希望图片也进入同一次提交，需要在提交前重新暂存改过的文件。

## 看懂提交记录

[93a2e7c](https://github.com/Catless-Fish/skills-introduction-to-github/commit/93a2e7cba78be36488e8029609dc63887ed9334f) 是本次练习的第三次个人提交。

- **Commit ID**　`93a2e7c` 是完整标识的缩写。在当前仓库中能唯一定位该提交时，就可以用这个缩写查找。
- **Commit message**　`Add personal goals to PROFILE.md` 说明了改动的内容和位置。相比 `update`，以后搜索更容易。
- **改动**　继续修改已有的 `PROFILE.md`。提交次数增加一次，PR 中涉及的文件仍为两个。

网页上的提交直接写入 GitHub 上选定的分支。本地副本需要同步，才会看到这次远程更新。

## Pull 和 Push 的方向

```text
本地分支 ─────── git push ───────▶ 远程分支
本地分支 ◀────── git pull ──────── 远程分支
          先获取，再整合到当前分支
```

`git fetch` 先取回远程更新，通常不会改变当前检出的文件。`git pull` 还会尝试整合，可能快进、合并、变基，或因分支已分叉而停止。`git pull --ff-only` 只允许快进更新。

## 笔记提交前的检查顺序

以下示例只选择一篇笔记，适合单篇修改。先在仓库根目录确认当前分支和推送目标，再逐条操作。

```powershell
git status -sb
git diff
git add -- "01-introduction-to-github/03-Commit提交.md"
git diff --cached
git status
```

- `git diff` 比较工作区与暂存区。新建且尚未跟踪的文件通常不在这个差异里，先看 `git status`。
- `git diff --cached` 展示即将提交的差异。检查所有已暂存文件，尤其注意是否包含隐私、令牌或与本次无关的修改。
- 如果是整章首次发布，还要把目录和其余笔记一起纳入检查，避免目录链接指向尚未发布的文件。

确认后才执行下面的提交与推送。已有上游分支时可以直接使用 `git push`。

```powershell
git commit -m "docs: 整理提交与远程同步笔记"
git push
```

## 自测

1. 提交成功但推送时网络断开，需要重新提交吗？
2. 暂存正文后又加了一张图，直接执行普通的 `git commit`，图会一起提交吗？
3. 想在提交前核对本次将记录的改动，用什么命令？

<details>
<summary>展开核对答案</summary>

1. 不需要。用 `git log -1 --oneline` 核对本地提交，恢复网络后再执行 `git push`。
2. 不会。暂存区保留的是加图前的内容。需要再次暂存改过的笔记；如果新增了本地图片文件，也要暂存它。
3. 用 `git diff --cached` 查看已暂存的差异。再用 `git status` 检查是否遗漏了新文件。

</details>
