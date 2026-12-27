# 02 · Branch 分支

[返回目录](README.md) · [下一篇：提交](03-Commit提交.md)

## 分支到底是什么？

分支是一个会随提交向前移动的名字，指向某次提交。`main` 是本次练习的默认分支。`HEAD` 在正常切换分支后表示当前检出的分支。

**刚创建时**，两个名字指向同一个提交。此时切换分支，文件看起来完全相同。

```text
A ── B ── C  ← main
          ↑
          my-first-branch ← HEAD
```

**在新分支提交两次后**，只有当前分支向前移动。

```text
A ── B ── C  ← main
           ╲
            D ── E  ← my-first-branch ← HEAD
```

在这次练习里，D 修改了 README，E 新增了 PROFILE。切回 `main` 时，已提交在新分支里的 PROFILE 还看不到。

> 注意：未提交的修改可能跟着你切换分支，或者阻止切换。切换前先看 `git status`，不要假设未提交的内容已经被分支隔离。

## Ahead 和 Behind 怎么数？

先确定比较方向。下面站在 `feature` 的角度，与 `main` 比较。

```text
               D ── E       ← main
              ╱
A ── B ── C
              ╲
               F ── G ── H  ← feature
```

| 只在谁的历史中出现 | 提交 | 从 feature 看 |
| --- | --- | --- |
| feature | F、G、H | Ahead 3，领先 3 次 |
| main | D、E | Behind 2，落后 2 次 |
| 双方共有 | A、B、C | 不计入任何一边 |

**领先和落后可以同时存在。** 判断依据是各自独有的提交，不看时间早晚，也不看修改了多少行。反过来从 main 看，就是领先 2、落后 3。

## 用 Git 验证

假定本地有 `main` 和 `feature` 这两个示例分支：

```bash
git rev-list --left-right --count main...feature
```

示例输出为 `2  3`。左侧数字对应左边的 main 独有提交，右侧数字对应 feature 独有提交。这里数的是全部可达历史中的独有提交，包括独有的合并提交。

## 创建、查看与切换

以下命令演示在一个干净的练习仓库中从 main 创建新分支。网页练习已完成，无需重新创建已删除的分支。

```bash
git switch main
git switch -c practice/branch
git branch -v
git log --oneline --graph --decorate --all
git switch main
```

`git switch -c` 会创建并切换，`git switch` 只切换。新建本地分支后，远程暂时看不到它。首次把该分支推送到 origin 时可用 `git push -u origin practice/branch` 建立跟踪关系。

## 自测

1. 从 `main` 新建分支后，为什么两个分支的文件完全一样？
2. 只在新分支提交一次，`main` 没有新提交。新分支领先和落后各几次？
3. 此时 `main` 又独立提交两次，双方都没合并。新分支的状态变成什么？

<details>
<summary>展开核对答案</summary>

1. 新分支最初与 `main` 指向同一次提交，共用同一份快照。
2. 领先 1 次，落后 0 次。新提交只在新分支的历史中。
3. 领先 1 次，落后 2 次。分别数双方独有的提交，两项可以同时大于零。

</details>
