# Git + GitHub 多人协作流程（极简版）

> **核心铁律**：永远不要直接在 `main` 主干上改代码。每个人开自己的分支写，写完提交到 GitHub 合并（PR）。

---

## 一、日常开发 6 步走（95% 的时间只用这几条）

### 1. 干活前：先回到 `main` 并拉取最新代码
```bash
git checkout main
git pull
```

### 2. 开一个自己的新分支（不要在 `main` 上直接改）
分支名建议用 `feat/功能名` 或 `fix/问题名`，例如：
```bash
git checkout -b feat/login
```

### 3. 正常写代码、改文件
随时可以查看自己改了哪些文件：
```bash
git status
```

### 4. 保存到本地“时光机”
```bash
git add .
git commit -m "feat: 这里写清楚你改了什么"
```

### 5. 推送到 GitHub
```bash
git push -u origin feat/login
```
> 注：如果是同一个分支第二次推送，直接写 `git push` 就行。

### 6. 在 GitHub 网页合并（Pull Request）
1. 打开仓库网页，点击绿色按钮 **`Compare & pull request`** → **`Create pull request`**。
2. 让队友看一眼代码没问题后，点击 **`Merge pull request`** → **`Confirm merge`**。
3. 点击网页上的 **`Delete branch`** 删掉已合并的分支。
4. 回到本地终端，同步最新代码并清理本地旧分支：
   ```bash
   git checkout main
   git pull
   git branch -d feat/login
   ```

---

## 二、如何让队友也能一起修改这个项目？

### 第 1 步：在 GitHub 网页邀请队友（必须做，否则他无法推送）
1. 打开你的 GitHub 仓库页面（`https://github.com/shifeimoyo/test_project`）。
2. 点击顶部菜单 **`Settings`**（设置）。
3. 左侧栏点击 **`Collaborators`**（协作者）→ **`Add people`**。
4. 输入队友的 **GitHub 用户名** 或 **注册邮箱**，点击添加。
5. **提醒队友**：他必须去自己的邮箱（或 GitHub 右上角铃铛通知）里点击 **Accept invitation（接受邀请）**，之后才有权限提交代码！

### 第 2 步：把 `TEAMMATE_GUIDE.md` 发给队友
你可以先把这两个 `.md` 文件按上面的流程提交并合并到 `main`，然后让队友直接看仓库里的 `TEAMMATE_GUIDE.md`，或者把文件直接发给他。

---

## 三、遇到“代码冲突（Conflict）”怎么办？

当两个人改了**同一个文件的同一行**，合并时会提示冲突，打开文件会看到类似下面的标记：

```text
<<<<<<< HEAD
你的代码
=======
队友的代码
>>>>>>> main
```

**解决办法（3 步）：**
1. 和队友确认到底要保留哪一份代码（或者两份拼在一起）。
2. **手动删掉** `<<<<<<<`、`=======`、`>>>>>>>` 这三行标记，只留下最终正确的代码并保存文件。
3. 在终端重新提交：
   ```bash
   git add .
   git commit -m "fix: 解决代码冲突"
   git push
   ```
111
