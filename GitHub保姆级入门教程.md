# GitHub 保姆级入门教程

> 适合：第一次接触 Git / GitHub，甚至没怎么用过命令行的人。  
> 目标：跟着做一遍，就能独立完成 **建仓库 → 改文件 → 提交 → 推送 → 分支 → PR → 合并**。  
> 说明：GitHub 界面主要是英文，下文写英文按钮名并配中文解释。不同账号、仓库看到的菜单可能略有差别，认准关键词即可。示例以 Windows 为主，Git 命令在 macOS / Linux 上同样适用。

## 路线图

主线大约 60～90 分钟，可以分几次做：

1. 注册账号、开启双重验证（约 5 分钟）
2. 在网页上创建第一个仓库并提交 README（约 10 分钟）
3. 安装 Git、完成初始配置（约 10 分钟）
4. 克隆到本地，完成 `add → commit → push`（约 15 分钟）
5. 创建分支、提交 Pull Request、合并（约 20 分钟）
6. 学 Issue 和 Fork，去别人的项目里提第一个 PR（约 15 分钟）
7. 记住常见报错的解决办法和仓库安全规则

**先记住一句话：网页上能完成的事，先别急着装工具；但真正写项目，本地 Git 是必修课。**

---

## 0. 先用人话搞懂 Git 和 GitHub

- **Git**：装在你电脑上的版本管理工具。它记录“谁在什么时候改了什么”，可以随时回看、对比、恢复。
- **GitHub**：托管 Git 仓库的网站，也是一个协作平台。别人可以看到你的公开项目，你也可以参与开源项目。

打个比方：**Git 是相机和相册管理软件，GitHub 是云端相册兼协作社区。**

### 必须认识的词

| 词 | 一句话理解 |
|---|---|
| Repository（仓库） | 一个带完整修改历史的项目文件夹 |
| Commit（提交） | 给当前改动拍一张快照并永久存档，带作者、时间、说明和一串编号 |
| Branch（分支） | 从主线分出来的独立工作区，用来开发新功能或修 bug，不影响主线 |
| `main` | GitHub 新仓库默认的主分支名，通常要保持随时可用 |
| Remote（远程仓库） | 放在 GitHub 上的仓库；默认名字叫 `origin` |
| Clone（克隆） | 把远程仓库连同历史记录复制到本地 |
| Pull（拉取） | 把 GitHub 上的新提交取回本地并更新当前分支 |
| Push（推送） | 把本地的新提交上传到 GitHub |
| Pull request（PR，拉取请求） | “我改好了，请把我的分支合并到目标分支”的申请，同时用于评审、讨论和运行自动测试 |
| Merge（合并） | 把一个分支的改动并入另一个分支 |
| Fork（复刻） | 在 GitHub 上把别人的仓库复制一份到自己账号下 |
| Issue（议题） | 项目里的 bug、需求、任务或讨论帖 |
| Conflict（冲突） | 两边改了同一处，Git 无法替你决定，需要人手动选择 |

### 改动是怎样流动的

```text
工作区（你正在编辑的文件）
   │  git add
   ▼
暂存区（这次准备提交哪些改动）
   │  git commit
   ▼
本地仓库（.git 中保存的提交历史）
   │  git push
   ▼
GitHub 远程仓库
```

- **只按 Ctrl+S 保存文件，不算提交。**
- **只 `git commit`，GitHub 上还看不到；必须 `git push`。**
- **`git pull` 负责把远程的新内容取回来。** 多人协作时，每次开工前先拉取。

---

## 1. 注册账号，先把账号保护好

### 1.1 注册

1. 浏览器打开 <https://github.com/signup>。
2. 按提示填写邮箱、密码、用户名，完成邮箱验证，然后登录。
3. 用户名会出现在公开链接里（例如 `github.com/你的用户名`），建议取一个以后也愿意长期使用的名字。不要放身份证号、手机号等敏感信息。

> 免费账号足够学习和个人使用。**Public（公开）**仓库所有人都能看；**Private（私有）**仓库只有你和你授权的人能看。无论公开还是私有，都绝对不要上传密码、密钥、Token 等机密。

### 1.2 开启双重验证（强烈建议）

1. 点击右上角头像 → **Settings**。
2. 找到 **Password and authentication**（可以用设置页的搜索框搜 `two-factor`）。
3. 开启 **Two-factor authentication**，推荐用手机验证器 App、通行密钥（Passkey）或安全密钥。
4. **把恢复码（recovery codes）离线保存好**，例如打印出来或放进可信的密码管理器。手机丢了时，它可能是你找回账号的唯一办法。

### 1.3 三个安全底线

- GitHub 工作人员**永远不会**向你索要密码、短信验证码、恢复码。
- 不要把密码、验证码、Personal Access Token（PAT）、SSH 私钥发给任何人，也不要贴进 Issue、聊天群或代码里。
- 在陌生网页登录前先看地址是不是 `github.com`。收到“账号异常，请点链接登录”的邮件时不要直接点，自己手动打开 GitHub 查看。

---

## 2. 第一站：只用网页创建仓库并完成一次提交

### 2.1 创建仓库

登录后点击右上角 **+ → New repository**，填写：

| 选项 | 怎么填 |
|---|---|
| Owner | 默认是你自己 |
| Repository name | 例如 `hello-github`，建议用英文小写和短横线，不要有空格 |
| Description | 可选，一句话介绍，例如“我的第一个 GitHub 仓库” |
| Public / Private | 练习用 Public，不想公开就选 Private，两者都免费 |
| Add a README file | **勾选**，它会生成 `README.md`，也就是仓库首页的说明书 |
| Add .gitignore | 如果已经有项目语言，选对应模板（如 Python、Node）；以后也能加 |
| Choose a license | 想开源又不知道选什么，可以选 MIT；私人练习可以先不选 |

点击 **Create repository**。

你看到的仓库页面里：

- **Code**：文件列表，也是复制克隆地址的地方
- **README.md**：自动显示在文件列表下方，别人打开项目首先看到的内容
- **Issues**：问题与任务追踪
- **Pull requests**：评审和合并改动的地方
- **Actions**：自动测试、自动部署等工作流
- **Settings**：仓库设置（你的仓库才有权限）

### 2.2 在网页上修改 README

1. 点击文件列表里的 `README.md`。
2. 点击右上角铅笔图标（Edit this file）。
3. 在 Markdown 文本里加一行，例如：

   ```markdown
   # hello-github

   我的第一个 GitHub 仓库。

   我正在学习 GitHub：2026-12-21
   ```

4. 点 **Preview** 可以预览效果。
5. 点右上角 **Commit changes…**。
6. 在弹窗里写提交说明，例如 `docs: 补充学习记录`，说明可以不填。
7. 第一次练习选 **Commit directly to the main branch**，然后点 **Commit changes**。

恭喜，你完成了第一个 **commit（提交）**。点击文件列表右上方的时钟图标或 **commits**，可以看到历史记录、作者、时间和那一串提交编号（commit hash）。

> 以后在真实项目里，更推荐选“Create a new branch for this commit and start a pull request”，走分支 + PR 流程。这个选项会在第 6 节详细介绍。

### 2.3 新建文件、上传文件、下载 ZIP

- **新建文件**：**Add file → Create new file**，填文件名和内容，写提交说明，点 **Commit changes**。
- **上传文件**：**Add file → Upload files**，把文件拖进去，写提交说明，点 **Commit changes**。适合少量小文件。
- **下载整个仓库的 ZIP**：**Code → Download ZIP**。注意：下载的 ZIP **不包含 Git 历史**，也不能直接 `git pull` 更新；想持续开发请用 `git clone`。

> 网页适合改错别字、补文档、上传少量文件。要运行项目、一次改很多文件、做分支协作，就该用本地 Git 了。

---

## 3. 安装 Git 并完成初始配置

### 3.1 不想敲命令？可以用 GitHub Desktop

先去 <https://desktop.github.com/> 安装 **GitHub Desktop**：登录账号 → **Clone repository** 选择仓库 → 用编辑器改文件 → 左侧看改动 → 写 Summary 和 Description → **Commit to main** → **Push origin**。

它完全可以用来学习。但建议至少学完本节的 Git 基本命令，因为排错、自动化、服务器环境和大多数教程都使用命令行。下面继续讲 Git 命令行。

### 3.2 安装 Git

- **Windows**：打开 <https://git-scm.com/downloads> 下载 Git for Windows 并安装。安装选项保持默认通常就可以，但确认包含了 **Git Credential Manager**（用来登录 GitHub 的凭据管理器）。装完关闭并重新打开终端。
- **macOS**：在“终端”输入 `git --version`，系统可能会提示安装命令行开发者工具；也可以 `brew install git`。
- **Linux**：用系统包管理器安装，例如 Debian/Ubuntu：`sudo apt install git`。

打开终端的方法：

- Windows：开始菜单搜 **Git Bash** 或 **PowerShell**；也可以安装 VS Code 后按 `` Ctrl + ` `` 打开内置终端。
- macOS：启动台搜 **终端 / Terminal**。

检查是否安装成功：

```bash
git --version
```

能看到类似 `git version 2.x.x` 即可。

### 3.3 告诉 Git 你是谁

Git 的每个提交都会记录作者。把下面两行中的内容换成你的信息，然后逐行执行：

```bash
git config --global user.name "你的名字或昵称"
git config --global user.email "你注册 GitHub 用的邮箱"
git config --global init.defaultBranch main
```

查看有没有设置成功：

```bash
git config --global --list
```

说明：

- `--global` 表示对这台电脑上的所有仓库生效，只需要配置一次。
- 昵称不要求实名，会公开出现在提交记录里。
- 邮箱建议填 GitHub 已验证的邮箱。若开启了 **Settings → Emails → Keep my email addresses private**，请使用 GitHub 给你的 `数字+用户名@users.noreply.github.com` 地址，这样既能关联账号，又不暴露真实邮箱。
- 这两项只是“署名”，不是登录密码，不负责身份验证。

### 3.4 终端生存小技巧

| 目的 | 命令或按键 |
|---|---|
| 看我现在在哪个文件夹 | `pwd` |
| 看当前文件夹有哪些内容 | `ls`（Windows PowerShell 里 `dir` 也可以） |
| 进入某个文件夹 | `cd 文件夹名` |
| 回到上一级 | `cd ..` |
| 回到用户主目录 | `cd ~` |
| 自动补全路径 | 输入一部分后按 `Tab` |
| 取消正在运行的命令 | `Ctrl + C` |
| 调出上一条命令 | 按方向键 ↑ |

路径里有空格时要加引号，例如 `cd "D:\My Projects\demo"`。命令提示符里的 `$` 或 `>` 是提示符，不要跟着输入。

---

## 4. 核心流程：克隆 → 修改 → 提交 → 推送

### 4.1 把仓库克隆到本地

1. 回到你刚才的 GitHub 仓库页面。
2. 点绿色 **Code** 按钮 → 选 **Local** → 选 **HTTPS**。
3. 复制那串 `https://github.com/你的用户名/hello-github.git`。

打开终端，执行（URL 换成你复制的）：

```bash
cd ~
mkdir GitHub
cd GitHub
git clone https://github.com/你的用户名/hello-github.git
cd hello-github
```

现在这个文件夹就是你的**本地仓库**。`ls` 应该能看到 `README.md`。

### 4.2 修改文件并提交

用编辑器（推荐 VS Code，Notepad 记事本也可以）打开 `README.md`，在末尾新增一行：

```markdown
这是我通过本地 Git 推送的第一行内容。
```

**保存文件**。回到终端：

```bash
git status
```

会看到 `modified: README.md`（终端里通常显示为红色）。然后依次执行：

```bash
git diff
git add README.md
git commit -m "docs: 添加第一条本地提交"
git push
```

每一步在做什么：

| 命令 | 作用 |
|---|---|
| `git status` | 看哪些文件改了、哪些已暂存。不会修改任何东西，最安全的命令 |
| `git diff` | 看具体改了哪几行；按 `q` 退出 |
| `git add README.md` | 把 README 的改动放进“暂存区”，准备提交。`git add .` 是暂存当前仓库所有改动 |
| `git commit -m "说明"` | 把暂存区内容保存成一个本地提交 |
| `git push` | 把本地提交上传到 GitHub |

提交成功时终端会显示类似 `[main abc1234] docs: 添加第一条本地提交`。刷新 GitHub 页面，能看到新的一行；点 **commits** 能看到刚生成的提交。

### 4.3 第一次推送时的登录验证

第一次 `git push` 时通常会由 **Git Credential Manager** 自动弹出浏览器窗口，让你登录 GitHub 并授权。按浏览器提示完成即可，成功一次后会自动保存凭据。

> **重要：如果终端让你输入 GitHub 的账号密码，不要输入登录密码。** GitHub 早已不允许用账户密码进行 Git 操作。取消本次操作，回到第 11.4 节按“要求输入密码”处理。

### 4.4 关于 `origin`、`main` 和 `-u`

- `origin`：Git 给远程仓库起的默认昵称，指向你克隆的那个 GitHub 地址。可以用 `git remote -v` 查看。
- `main`：默认主分支名。
- 第一次推送某个新分支时常用 `git push -u origin 分支名`。`-u` 会把本地分支和远程同名分支关联起来；之后直接 `git push`、`git pull` 就行。
- 克隆得到的仓库通常已经自动设置好关联，因此第一次 `git push` 可能直接成功。如果报错 `The current branch main has no upstream branch`，就执行 `git push -u origin main`。

### 4.5 怎么写出像样的提交说明

格式：`类型: 一句话说明改了什么`。常见类型：

- `docs: 补充安装说明`——文档
- `feat: 添加导出功能`——新功能
- `fix: 修复登录按钮无响应`——修 bug
- `refactor: 整理用户模块代码`——重构，不改变功能
- `chore: 更新依赖版本`——杂务/维护

不要只写 `update`、`修改`，也不要把“加功能、改文档、修十个 bug”全塞进一个提交。一个提交只做一件事，以后回看和撤销会轻松很多。

---

## 5. 把已经存在的本地项目上传到 GitHub

如果你电脑里已经有一个项目文件夹：

1. 在 GitHub 上点 **+ → New repository**。
2. 填名字，**不要勾选 Add a README、.gitignore 或 license**，创建一个空仓库。
3. 进入项目文件夹，在项目根目录打开终端，先准备好 `.gitignore`（见第 9 节），然后执行：

```bash
git init
git add .
git commit -m "chore: initial commit"
git branch -M main
git remote add origin https://github.com/你的用户名/你的仓库名.git
git push -u origin main
```

注意：

- `git init` 会在当前文件夹里创建隐藏的 `.git` 目录，**一个项目只需要做一次**，不要在已经克隆的仓库里再执行。
- 第一条 `git commit` 前可以先 `git status`，确认没有把密钥、`node_modules`、`.venv` 等不该上传的东西一起加进去。
- 如果 `git remote add origin` 提示 `remote origin already exists`，说明已有远程地址，用下面的命令改地址即可：

```bash
git remote set-url origin https://github.com/你的用户名/你的仓库名.git
```

- **别把两种建库方式硬拼在一起**：远程仓库已有 README 或提交，而本地又单独 `git init` 了一个毫无关系的仓库，直接推送会被拒绝（历史不相关）。最简单的办法是重新用 `git clone` 克隆远程仓库，把项目文件复制进去，再 `add → commit → push`。

---

## 6. 进阶核心：分支 + Pull Request

这是 GitHub 协作的灵魂。**日常开发不要直接改 `main`**；正确姿势是：从 `main` 建一个分支 → 在分支上改 → 推送 → 开 PR → 检查通过并被合并 → 删掉分支。

分支就像一条平行时间线：你在上面怎么折腾都不会影响 `main`。

### 6.1 创建分支并提交

先确认主分支最新，再创建并切换到新分支：

```bash
git switch main
git pull
git switch -c docs/learning-notes
```

`-c` 表示 create（新建）。分支名可以用 `类型/简短英文描述`，如 `fix/login-timeout`、`feature/export-csv`，不能有空格。

现在修改 `README.md`，例如加一个小节：

```markdown
## 学习笔记

- 学会了 clone、commit 和 push。
- 正在练习分支和 Pull Request。
```

保存后执行：

```bash
git status
git diff
git add README.md
git commit -m "docs: 添加学习笔记小节"
git push -u origin docs/learning-notes
```

推送后，终端通常会直接显示一个创建 PR 的链接；也可以手动去 GitHub 仓库页面操作。

### 6.2 在 GitHub 上创建 PR

1. 打开仓库页面，点 **Pull requests → New pull request**。（刚推送完分支时，页面顶部通常也会出现 **Compare & pull request** 的黄色横幅。）
2. 核对两个下拉框：
   - **base（目标分支）**：`main`——改动最终要被合并到哪里。
   - **compare（来源分支）**：`docs/learning-notes`——你的改动来自哪里。
   - 如果方向反了，点 **Edit** 重新选择。
3. 填标题，例如 `docs: 添加学习笔记小节`。
4. 写描述，建议回答三个问题：

   ```markdown
   ## 改了什么
   - 在 README 中新增“学习笔记”小节

   ## 为什么改
   - 记录目前学到的 GitHub 操作

   ## 怎么验证
   - 打开 README，Preview 排版正常
   ```

   如果这次 PR 要关闭一个 Issue，可以在描述里另起一行写 `Closes #12`，并把 `12` 换成真实 Issue 编号。PR 合并后，该 Issue 会自动关闭。

5. 点 **Create pull request**。

创建后可以重点看几个标签：

- **Conversation**：描述、评论、评审讨论
- **Commits**：这个 PR 包含的提交
- **Checks**：自动测试/检查有没有通过；黄色是还在跑，红色表示失败
- **Files changed**：最终会被合并的改动逐行对比

**提交 PR 前自查 Files changed：**只包含你打算提交的改动，没有多余文件，也没有密钥。

### 6.3 回应评审、修改 PR

如果维护者或同事留下评论、要求修改：

1. 在本地**同一个分支**上继续改文件。
2. 照常 `git add 文件` → `git commit -m "fix: 按评审意见修改"` → `git push`。
3. 已有的 PR 会自动更新，**不需要重新开一个 PR**。
4. 在 PR 里回复评论；问题解决后点 **Resolve conversation**。

如果别人要求改标题/描述，直接点 **Edit**。如果只是小问题，也可以直接让 GitHub 的建议修改功能代你提交（项目允许时）。

### 6.4 合并 PR

当 Checks 通过、该有的评审都拿到后，由有权限的人点击绿色的 **Merge pull request** → **Confirm merge**。

不同仓库的合并方式可能不同：

- **Create a merge commit / Merge pull request**：保留分支提交并生成合并记录，默认常用。
- **Squash and merge**：把 PR 里多个提交压成一个提交，历史更整洁。
- **Rebase and merge**：把提交按顺序接到目标分支后面。

不确定就用该仓库的默认选项或遵循团队规范。合并完成后，页面会出现 **Delete branch**，可以删掉远程分支；合并后的主分支上已经包含你的改动。

### 6.5 回到本地，同步主分支

```bash
git switch main
git pull
git fetch --prune
git branch -d docs/learning-notes
```

- `git pull`：把刚在 GitHub 上合并进 `main` 的改动拉回本地。
- `git fetch --prune`：清理“远程已经删除”的分支引用。
- `git branch -d`：删除本地已经合并的分支。如果是用 Squash merge 合并的，Git 可能误以为分支没合并而拒绝，确认 PR 已合并后可用 `git branch -D docs/learning-notes` 强制删除本地分支。

**下次做新任务时，从最新的 `main` 重新建一个新分支，不要继续在已经合并的旧分支上开发。**

### 6.6 PR 里的冲突怎么处理

如果别人先改了 `main` 的同一处，GitHub 会提示 **This branch has conflicts that must be resolved**。最稳妥的本地处理方式：

```bash
git switch docs/learning-notes
git fetch origin
git merge origin/main
```

Git 会告诉你哪些文件冲突。打开文件，会看到这样的标记：

```text
<<<<<<< HEAD
你当前分支里的内容
=======
main 分支里的内容
>>>>>>> origin/main
```

手动把这一段改成你最终想要的内容，**删掉 `<<<<<<<`、`=======`、`>>>>>>>` 三行标记**，保存文件，然后：

```bash
git add 冲突的文件
git commit -m "merge: 解决与 main 的冲突"
git push
```

PR 上的冲突提示会消失。如果搞砸了，想回到冲突发生前：

```bash
git merge --abort
```

简单的纯文本冲突也可以在 GitHub PR 页面点 **Resolve conflicts** 在线编辑。冲突并不可怕，它只是提醒你：同一个位置有两种改法，需要人做一次决定。**解决冲突后要运行或检查项目，确认没把别人的内容改坏。**

### 6.7 让 `main` 更安全（可选）

个人项目里直接改 `main` 也能用，但为了养成好习惯，可以在仓库 **Settings → Rules → Rulesets** 给默认分支加规则，例如“必须通过 PR 才能合并”“必须通过状态检查”。团队仓库一般已经配好，直接推 `main` 被拒绝是正常保护，不是你的电脑坏了。

---

## 7. Fork：参与别人的开源项目

你能直接修改的只有自己的仓库，或者别人给了你写权限的仓库。对陌生人的公开项目，流程是 **Fork → 在自己的副本里改 → 向原项目提 PR**。

### 7.1 完整流程

1. 打开目标项目（例如 `https://github.com/某个作者/某个项目`）。
2. 点右上角 **Fork** → **Create fork**。现在你有了一个自己的副本：`github.com/你的用户名/某个项目`。
3. 小修改可以直接在网页上改：在你的 fork 里点开文件 → 铅笔编辑 → 保存时选择创建新分支并提交。
4. 较大修改建议本地操作：

   ```bash
   git clone https://github.com/你的用户名/某个项目.git
   cd 某个项目
   git switch -c fix/typo-in-readme
   # 修改文件、运行测试
   git add 修改的文件
   git commit -m "docs: 修正 README 中的拼写错误"
   git push -u origin fix/typo-in-readme
   ```

   注意：这里克隆的是**你自己的 fork**，不是原作者的仓库。

5. 回到**原作者的仓库**页面 → **Pull requests → New pull request → compare across forks**（跨 fork 比较）。
   - base repository / base：原作者的仓库，例如 `某个作者/某个项目`，分支 `main`
   - head repository / compare：你的 fork，例如 `你的用户名/某个项目`，分支 `fix/typo-in-readme`
   - 也可能在你的 fork 推送后看到 **Compare & pull request** 或 **Contribute → Open pull request**，点进去同样核对方向。
6. 写清楚改了什么、为什么改、怎么验证，特别要遵守项目的 Issue/PR 模板；点 **Create pull request**。
7. 等待维护者评审。对方要求修改时，在你本地同一个分支继续提交并 `git push`，PR 会自动更新。请保持礼貌和耐心，维护者可能很忙，也可能认为这个改动不适合项目而拒绝，这都正常。

> 关于 **Allow edits by maintainers**：允许维护者修改你的 PR 分支，方便他们帮你微调，但会放宽对你 fork 分支的写权限。第一次参与、不清楚项目规则时，可以不勾选。若 PR 涉及 GitHub Actions 工作流文件，这个选项的风险更高，更要谨慎。

### 7.2 让 fork 跟上原项目

原项目更新后，网页上打开你的 fork，点 **Sync fork → Update branch**，即可把 fork 的默认分支与上游同步（有冲突时按页面提示处理）。同步后，本地再执行：

```bash
git switch main
git pull
```

如果原项目提供了 `CONTRIBUTING.md`、`CODE_OF_CONDUCT.md`、Issue/PR 模板，**先读再动手**。常见礼仪：

- 先搜 Issue，别重复提问；大改动先开 Issue 讨论，别直接写几千行再让人审核。
- 一个 PR 只做一件事，标题清楚，改动尽量小。
- 不要提交从网上抄来的、没有署名的代码；使用 AI 辅助生成的内容时，遵守项目规则并自己检查。
- 不要催 reviewers，不要一次 @ 一堆维护者；不要在别人的 Issue 里发广告或无关内容。
- 从错别字、文档补充、小 bug 开始很好找切入点：<https://github.com/topics/good-first-issue>。

---

## 8. Issue：提问题、报 bug、做任务

Issue 不是聊天群，而是一个可以被搜索、分配、关联和关闭的工作项。

### 8.1 提一个高质量的 Issue

1. 打开仓库 → **Issues**，先用关键词搜索有没有相同问题。
2. 点 **New issue**，有模板就选合适模板（Bug report、Feature request 等）。
3. 标题要具体：`登录后点击头像没有反应` 比 `有个问题` 好得多。

Bug 报告可以这样写：

```markdown
## 问题描述
点击右上角头像后，下拉菜单不出现。

## 复现步骤
1. 登录账号
2. 在首页点击右上角头像
3. 等待 10 秒，没有任何反应

## 期望结果
下拉菜单立即显示。

## 实际结果
无任何反应，控制台出现红色报错（见下方日志）。

## 环境
- Windows 11
- Chrome 1xx
- 项目版本 v1.2.3

## 日志或截图
（粘贴必要日志；先删除 Token、邮箱、密码等敏感信息）
```

功能建议则写：遇到了什么困扰 → 建议怎么解决 → 有没有其他替代方案。**不要只写“能不能加个功能”，也不要在公开 Issue 里粘贴个人隐私、未公开漏洞、密钥或完整数据库。**

### 8.2 回复和关闭

- 别人补充信息后，回到 Issue 回复；确认解决后可以说明原因再关闭。
- 维护者可能加标签（label）、指派负责人（assignee）、加入项目看板，这些是管理手段，不用慌。
- PR 描述里写 `Closes #123` 或 `Fixes #123`（换成真实编号），PR 合并后对应 Issue 会自动关闭。只引用不关闭可以用 `Refs #123`。
- 自己提的 Issue 如果已过时，可以留言说明后关闭，别让维护者猜。

---

## 9. 仓库卫生：README、`.gitignore`、License 和密钥安全

### 9.1 写一个别人看得懂的 README

README 是项目的门面。新手先写清下面几项就够：

```markdown
# 项目名称

一句话说明这个项目是做什么的。

## 功能
- 功能一
- 功能二

## 快速开始
1. 安装依赖：`pip install -r requirements.txt`
2. 运行：`python main.py`

## 使用示例
（截图或命令输出）

## 如何贡献
欢迎提 Issue 和 Pull request。

## 许可证
MIT License，详见 LICENSE 文件。
```

Markdown 小抄：`# 标题`、`**加粗**`、`- 列表`、`[文字](链接)`、`![图片说明](图片路径)`、三个反引号包裹代码块、`- [ ] 待办`。GitHub 还支持表格和任务列表，多写几遍就熟了。

### 9.2 `.gitignore`：哪些东西不应该提交

在仓库根目录新建 `.gitignore`，每行写一个不想让 Git 跟踪的文件或文件夹模式。例如：

```gitignore
# 环境变量和密钥
.env
.env.*
!.env.example

# Python
__pycache__/
*.pyc
.venv/

# Node.js
node_modules/

# 编辑器和系统文件
.vscode/
.DS_Store
```

说明：

- `.env.example` 可以提交，但只能放占位符，不能放真实值。
- `.gitignore` 只对**尚未被跟踪**的文件生效。已经提交过的文件要先 `git rm --cached 文件名` 取消跟踪，再提交一次；它仍留在历史里。
- 下载的依赖、虚拟环境、构建产物通常不要提交，既拖慢仓库又容易冲突。

### 9.3 License：没有许可证，不等于随便用

公开仓库如果没有 LICENSE，别人在法律上并没有获得复制、修改、再发布的授权。想允许别人使用，创建仓库时可以选一个许可证；不确定选哪个，可以去 <https://choosealicense.com/> 看对比：

- **MIT**：简短宽松，几乎允许别人做任何事，只需保留版权和许可声明。
- **Apache-2.0**：同样宽松，还明确涉及专利和商标等事项。
- **GPL-3.0**：派生作品再发布时也要以 GPL 开源。

使用别人代码前先看它的 LICENSE，并保留原来的版权声明。

### 9.4 密钥泄露：先撤销，再清理

不小心把 API Key、数据库密码、`.env` 提交并推送到 GitHub：

1. **立刻去对应平台撤销/轮换密钥**（最重要！GitHub 上的历史、fork、缓存都可能已经留下副本，只删提交不够）。
2. 把文件加入 `.gitignore`，停止跟踪：

   ```bash
   git rm --cached .env
   git add .gitignore
   git commit -m "chore: 停止跟踪环境变量文件"
   git push
   ```

3. 如果密钥已进入历史，需要重写历史（如 `git filter-repo`）或使用 GitHub 的敏感信息清理手段；这有一定破坏性，重要仓库建议先查官方文档或找有经验的人帮忙，并在清理后再次确认密钥已轮换。

另外：GitHub 对单个文件大小有限制（超过 100 MB 会被拒绝，超过 50 MB 会警告），不要把大视频、安装包、模型权重直接塞进 Git。发布产物用 **Releases**，大文件版本化可了解 **Git LFS**，大型数据集用外部存储链接。

---

## 10. 每日命令速查表

| 我想…… | 命令 |
|---|---|
| 看当前状态 | `git status` |
| 看还没暂存的改动 | `git diff` |
| 看已暂存的改动 | `git diff --staged` |
| 暂存一个文件 / 全部改动 | `git add 文件名` / `git add .` |
| 提交暂存区 | `git commit -m "说明"` |
| 查看最近提交 | `git log --oneline -5` |
| 把远程更新拉回本地 | `git pull` |
| 把本地提交推到远程 | `git push` |
| 看本地有哪些分支 | `git branch` |
| 切换分支 | `git switch 分支名` |
| 新建并切换到分支 | `git switch -c 分支名` |
| 看远程地址 | `git remote -v` |
| 更新远程分支信息并清理已删除分支 | `git fetch --prune` |
| 看某个提交的详情 | `git show 提交编号` |

### 最常用的完整循环

```bash
# 1. 从最新的主分支开始
git switch main
git pull

# 2. 新建任务分支
git switch -c feat/my-new-feature

# 3. 编辑文件、保存，然后检查
git status
git diff

# 4. 提交并推送
git add .
git commit -m "feat: 描述这次改动"
git push -u origin feat/my-new-feature

# 5. 到 GitHub 创建 PR，等待检查和评审，合并
# 6. 回到本地更新主分支并清理
git switch main
git pull
git fetch --prune
git branch -d feat/my-new-feature
```

### 写错了怎么撤销（后悔药）

| 情况 | 办法 |
|---|---|
| 改了文件但还没 `add`，想恢复原样 | `git restore 文件名`（**会丢弃修改，不可恢复**） |
| 已 `add`，想取消暂存但保留修改 | `git restore --staged 文件名` |
| 最近一次提交说明写错，且还没推送 | `git commit --amend -m "新的说明"` |
| 最近一次提交想撤销，但保留改动 | `git reset --soft HEAD~1` |
| 想撤销一个已经推送的提交 | `git revert 提交编号`，会产生一个新提交来抵消改动，适合共享分支 |

> **不要轻易使用 `git reset --hard`、`git clean -fd`、`git push --force`**：前两个会丢掉本地内容，第三个可能覆盖别人的提交。出问题先停手，用 `git status` 查看状态，再做任何“重置”。

---

## 11. 常见报错：先对号入座

### 11.1 `git : command not found` / `不是内部或外部命令`

Git 没装好或终端没重新打开。重新安装 Git for Windows 后关闭终端再开一个；macOS 可先执行 `xcode-select --install`。

### 11.2 `fatal: not a git repository (or any of the parent directories): .git`

你当前不在一个 Git 仓库里，或者目录不对。用 `pwd`、`ls` 检查，`cd` 到克隆下来的仓库根目录再执行命令。普通文件夹要先 `git init`（或者直接克隆现有仓库）。

### 11.3 `Please tell me who you are` / `unable to auto-detect email address`

还没配置名字和邮箱。回到第 3.3 节执行那两条 `git config --global ...`。

### 11.4 推送到 GitHub 时要求输入用户名和密码

**不要输 GitHub 网页登录密码，它不会成功。** GitHub 已移除对账户密码做 Git 认证的支持。按优先级处理：

1. 用 **Git Credential Manager** 的浏览器授权：Windows 安装 Git for Windows 时通常自带。可以重新运行安装程序确认勾选，或直接使用 GitHub Desktop 完成推送。
2. 配置 **SSH 密钥**（见第 12 节）。
3. 最后才考虑使用 **Personal Access Token（PAT）** 当密码：GitHub 头像 → Settings → Developer settings → Personal access tokens。优先选权限更小的 Fine-grained token，限定仓库和权限，设置到期日；把它当作密码妥善保管，不要写进代码或仓库。密码输入框里填的是 token，不是账户密码。

如果之前保存了错误凭据导致反复失败：Windows 打开“凭据管理器 → Windows 凭据”，删除与 GitHub 相关的凭据后重试；macOS 在“钥匙串访问”里删除 GitHub 条目。也可以在终端执行 `git credential-manager github login` 重新授权（若你的版本支持该命令）。

### 11.5 `Updates were rejected because the remote contains work that you do not have` / `failed to push some refs`

原因：远程有你本地没有的新提交（例如你在网页改过 README，或者协作者先推送了）。**不要直接 `git push --force`。**

如果是正常的远程领先，先拉取并变基，再推送：

```bash
git pull --rebase
git push
```

如果拉取时出现冲突：先按第 6.6 节的方法编辑冲突文件，再执行 `git add 冲突的文件` 和 `git rebase --continue`（变基冲突解决后是 continue，不是再 `git commit`）；想取消这次变基就执行 `git rebase --abort`。

如果这是你刚“本地 `git init` + 远程空仓库带 README”造成的无关历史，新手最简单是重新走 clone 流程，把本地文件复制到克隆下来的仓库里再提交，不要硬凑。

### 11.6 `fatal: The current branch xxx has no upstream branch`

这个本地分支还没关联远程分支：

```bash
git push -u origin 当前分支名
```

之后普通 `git push` 即可。也可以完全照抄 GitHub 推完代码时终端给出的提示命令。

### 11.7 `remote origin already exists`

已经存在名为 `origin` 的远程地址。查看并改地址：

```bash
git remote -v
git remote set-url origin https://github.com/你的用户名/你的仓库名.git
```

### 11.8 `Permission denied (publickey)` / `Repository not found`

- `Permission denied (publickey)`：你用了 SSH 地址但没配好 SSH 密钥；先用 HTTPS 地址（或按第 12 节配置 SSH）。
- `Repository not found`：检查用户名和仓库名是否拼对；私有仓库还需要有访问权限，并且已登录正确账号。

### 11.9 `CONFLICT (content): Merge conflict in 某文件`

合并或变基发生冲突。按第 6.6 节手动编辑冲突文件 → `git add` → 提交/继续变基。变基冲突时解决后执行 `git rebase --continue`；想放弃就 `git rebase --abort`。

### 11.10 `Changes must be made through a pull request` / `protected branch hook declined`

`main` 有保护规则，不能直接推。这是好事情：把你当前的提交移到新分支再推：

```bash
git switch -c fix/my-change
git push -u origin fix/my-change
```

然后按第 6 节创建 PR。注意：先 `switch -c` 会把当前提交带到新分支；原来的 `main` 还停在旧位置，之后可以 `git switch main` 对齐远程。

### 11.11 `nothing to commit, working tree clean`

没有检测到新改动。常见原因：文件没保存；改的不是当前目录里的仓库；或者你已经在之前提交过了。用 `git status` 和 `pwd` 核对。

### 11.12 提交里混进了 `node_modules`、`.venv` 或大文件

先修正 `.gitignore`，再从 Git 跟踪中移除并提交：

```bash
git rm -r --cached node_modules
git rm -r --cached .venv
git add .gitignore
git commit -m "chore: 停止跟踪依赖目录"
git push
```

如果大文件已经进入历史且推送被拒绝，需要从历史中清理（可能需要 `git filter-repo` 等工具）。避免这个麻烦的最好办法：**`git add .` 之前先 `git status`，第一次提交前就准备好 `.gitignore`。**

---

## 12. 可选：配置 SSH 密钥，告别每次授权

Git Credential Manager 已经很好用；想学 SSH 就看这节。

1. 生成密钥（邮箱只是注释，可替换）：

   ```bash
   ssh-keygen -t ed25519 -C "你的 GitHub 邮箱"
   ```

   一路回车使用默认路径；愿意的话设置一个密钥口令（passphrase），更安全。

2. 查看并复制**公钥**（以 `.pub` 结尾的那个文件，只有一行）：

   ```bash
   # macOS / Linux / Git Bash
   cat ~/.ssh/id_ed25519.pub

   # Windows PowerShell
   Get-Content $HOME\.ssh\id_ed25519.pub
   ```

3. GitHub 头像 → **Settings → SSH and GPG keys → New SSH key**，Title 随便写，例如“我的 Windows 电脑”，Key 粘贴刚才那一行，点 **Add SSH key**。
4. 测试连接：

   ```bash
   ssh -T git@github.com
   ```

   第一次会问是否信任主机，确认后输入 `yes`。成功时显示 `Hi 你的用户名! You've successfully authenticated, but GitHub does not provide shell access.`
5. 把仓库地址改成 SSH 格式：

   ```bash
   git remote set-url origin git@github.com:你的用户名/你的仓库名.git
   ```

**绝对不要把 `~/.ssh/id_ed25519`（没有 `.pub` 后缀的私钥）发给任何人或上传到 GitHub。** 只复制 `.pub` 公钥。

---

## 13. 接下来学什么

先把下面的基础练熟，再碰高级功能：

- **GitHub Docs（中文）**：<https://docs.github.com/zh>
- **官方 Hello World 互动教程**：<https://docs.github.com/zh/get-started/using-github/hello-world>
- **GitHub Skills 互动课程**：<https://learn.github.com/skills>
- **Pro Git 中文版（免费书）**：<https://git-scm.com/book/zh/v2>
- **Learn Git Branching（游戏化学分支）**：<https://learngitbranching.js.org/?locale=zh_CN>
- **GitHub 官方 Git 速查表**：<https://docs.github.com/zh/get-started/git-basics/git-cheatsheet>
- **选择开源许可证**：<https://choosealicense.com/>
- **找新手友好的开源 Issue**：<https://github.com/topics/good-first-issue>

### 推荐学习顺序

1. 独立走通 `clone → add → commit → push → pull`。
2. 独立走通 `分支 → 推送 → PR → 合并 → 删除分支`。
3. 学会看 `git status`、`git diff`、`git log`，学会处理简单冲突。
4. 熟练后了解：**GitHub Actions**（自动测试/部署）、**GitHub Pages**（免费托管静态网站）、**Releases**（发布版本）、**Projects**（任务看板）、**Git LFS**（大文件）、**rebase / cherry-pick**。

### 七天小计划

| 天 | 任务 |
|---|---|
| 第 1 天 | 注册、开 2FA、建 `hello-github` 仓库、网页修改 README 并提交 |
| 第 2 天 | 安装 Git、配置名字邮箱、克隆仓库、本地改文件并 push |
| 第 3 天 | 切新分支、改文件、push、创建 PR、合并、回到 main 拉取 |
| 第 4 天 | 写 Issue、给 README 加目录/截图、加入 `.gitignore` 和 LICENSE |
| 第 5 天 | 找一个真实开源项目，Fork 后修正文档错别字并提一个小 PR |
| 第 6 天 | 练习查看 diff、撤销未提交修改、处理一次合并冲突、读一遍密钥安全 |
| 第 7 天 | 从零新建自己的小项目，按“main 保持可用 + 分支开发 + PR 合并”完整做一遍 |

最后给自己打个勾：

- [ ] 能区分 Git 和 GitHub
- [ ] 账号已开启双重验证并保存恢复码
- [ ] 能在网页上建仓库、改文件、写提交说明
- [ ] 能在本地完成 `clone / status / add / commit / push / pull`
- [ ] 能独立完成“建分支 → 推送 → 开 PR → 合并 → 清理分支”
- [ ] 知道不能提交密钥，知道 `git push --force` 的风险
- [ ] 知道遇到冲突、推送被拒、要求输入密码时该查哪一节

**教程只能帮你开始，真正的熟练来自把自己的小项目完整走几遍。**
