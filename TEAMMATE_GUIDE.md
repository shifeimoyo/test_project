# 零基础队友 Git + GitHub 上手指南

欢迎加入项目！不用怕，你不需要懂 Git 原理，只要按下面步骤复制命令就能和大家一起写代码。

---

## 一、第一次加入项目（只需做一次）

### 1. 准备账号和权限
1. 注册一个 [GitHub](https://github.com) 账号，把你的**用户名**发给项目负责人（`shifeimoyo`）。
2. 等负责人邀请你后，去你的**邮箱**或 **GitHub 右上角铃铛通知**里点 **`Accept invitation`**（接受邀请）。

### 2. 安装 Git
- **Mac 电脑**：打开「终端」，输入 `git --version` 按回车。如果没装，系统会弹窗提示安装，点安装即可。
- **Windows 电脑**：去 [git-scm.com](https://git-scm.com/downloads) 下载安装（一路点 Next 就行），装好后右键桌面可以看到 `Git Bash`。

### 3. 设置你的名字和邮箱（让团队知道是谁改的代码）
打开终端（Windows 用 `Git Bash`），把下面引号里的内容换成你自己的名字和 GitHub 邮箱，运行：
```bash
git config --global user.name "你的英文或拼音名字"
git config --global user.email "你的GitHub注册邮箱"
```

### 4. 把项目代码下载到你的电脑
先进入你想放项目的文件夹（比如桌面），然后克隆仓库：
```bash
cd ~/Desktop
git clone https://github.com/shifeimoyo/test_project.git
cd test_project
```
> 以后每次干活，打开终端后先 `cd ~/Desktop/test_project` 进入这个文件夹即可，**不需要再 `git clone`**。

---

## 二、以后每天写代码的 6 个步骤

> **重要提醒**：不要直接在 `main` 上改代码！一定要先建自己的分支。

### 1. 干活前，先更新到团队最新版
```bash
git checkout main
git pull
```

### 2. 建一个你自己的分支（例如你要改页面）
```bash
git checkout -b feat/my-part
```
> `feat/my-part` 可以改成任何好记的英文，比如 `feat/homepage`。

### 3. 正常用编辑器写代码、改文件
改完保存后，可以随时查看改了哪些文件：
```bash
git status
```

### 4. 把你的改动保存下来
```bash
git add .
git commit -m "feat: 写清楚你改了什么"
```

### 5. 上传到 GitHub
```bash
git push -u origin feat/my-part
```
> **第一次 `git push` 时**，如果弹出 GitHub 登录窗口，按提示登录授权即可。

### 6. 在 GitHub 网页提交合并申请（PR）
1. 打开 GitHub 仓库网页，会看到黄色提示，点击绿色的 **`Compare & pull request`**。
2. 写个简短说明，点 **`Create pull request`**，然后发链接到群里叫大家看一眼/合并。
3. 网页上合并完成后，回到终端同步一下并删掉旧分支：
   ```bash
   git checkout main
   git pull
   git branch -d feat/my-part
   ```

---

## 三、新手最容易踩的 3 个坑（避坑指南）

1. **不要直接把中文注释（`# ...`）和命令一起复制进终端**：只复制代码块里的纯命令。
2. **报错 `Permission denied`（没权限）**：检查你是不是忘了点邮箱/GitHub 通知里的“接受邀请”。
3. **合并时提示代码冲突（Conflict）**：
   - 说明你和队友改了**同一个文件的同一行**。
   - 打开那个文件，找到 `<<<<<<<`、`=======`、`>>>>>>>` 标记，和队友商量留下对的代码，**把那三行符号删掉**，保存后运行：
     ```bash
     git add .
     git commit -m "fix: 解决冲突"
     git push
     ```
