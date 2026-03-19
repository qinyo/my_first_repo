## 一、git常用指令
```
# 1. 编辑 README.md 文件（添加一些内容）
echo "这是一个用 Git 管理的项目。" >> README.md

# 2. 查看状态（看到文件被修改）
git status

# 3. 添加修改到暂存区
git add README.md

# 4. 提交修改
git commit -m "更新README，添加项目描述"

# 5. 查看历史
git log --oneline

# 暂存当前修改
git stash   

# 切换到其他分支
git checkout master 

# 处理完回来
git checkout feature

# 恢复暂存的工作
git stash pop      

# 查看本地分支
git branch	

# 查看所有分支（包括远程）
git branch -a	

# 创建分支
git branch 分支名	

# 切换分支
git checkout 分支名	

# 切换分支（新版）
git switch 分支名	

# 创建并切换
git checkout -b 分支名	

# 创建并切换（新版）
git switch -c 分支名	

# 合并指定分支到当前分支
git merge 分支名	

# 删除分支
git branch -d 分支名	

# 强制删除分支
git branch -D 分支名	

# 以图形方式查看分支历史
git log --graph --all	

# 断开远程仓库
git remote remove origin

```

## 二、把本地仓库推送到 GitHub

### 第一步 在github上创建一个新仓库

1、登录 GitHub：打开浏览器，登录你的 GitHub 账号 -4。

2、创建仓库：点击页面右上角的 "+" 号，选择 "New repository" -2-3-4。

3、填写信息：

Repository name：仓库名称，建议和你本地的项目文件夹同名，比如 my-first-repo -4-5。

Description (可选)：简短的仓库描述。

Public / Private：根据你的需求选择公开或私有。

重要一步：不要初始化：请务必不要勾选 "Add a README file"、".gitignore" 或 "license" 这些选项。因为我们本地已经有了一个仓库，需要一个完全空的远程仓库来与之对接 -2-9。

4、完成创建：点击 "Create repository" 按钮。创建成功后，你会跳转到一个新页面，里面显示了该空仓库的 URL，请复制下来，下一步要用。


### 第二步 将本地仓库与远程仓库关联

1、打开命令行，进入你之前创建的本地仓库 my-first-repo 文件夹，将这两个仓库连接起来

    git remote add origin <你的远程仓库地址>

2、验证远程地址：

    git remote -v

    看到有 fetch 和 push 两条记录，就说明关联成功了。

### 第三步 将本地代码推送到github
1、确保分支名正确：
    git branch -M main

2、推送到远程仓库
    git push -u origin main

3、处理认证

### 第四步 远程仓库有文件怎么办
1、强制合并
    git pull origin main --allow-unrelated-histories

2、强制覆盖
    git push -u origin main --force

### 完整流程
```
# 1. 首先，检查当前是否已经有远程仓库（可选）
git remote -v

# 2. 如果之前添加失败，可以先移除（如果有的话）
git remote remove origin

# 3. 用正确的方式添加远程仓库(ssh/http)
git remote add origin git@github.com:qinyo/my_first_repo.git

# 4. 验证是否添加成功
git remote -v

# 5. 确保分支名正确
git branch -M main

# 6. 推送到远程
git push -u origin main

```

### ssh连接远程
```
# 查看 ~/.ssh 目录下是否有密钥文件
ls -al ~/.ssh/

# 生成新的 SSH 密钥
ssh-keygen -t ed25519 -C "你的邮箱@example.com"

# 查看公钥内容并复制
cat ~/.ssh/id_ed25519.pub

#添加到 GitHub
1、浏览器登录 GitHub
2、点击右上角头像 → Settings
3、左侧菜单选择 SSH and GPG keys
4、点击绿色按钮 New SSH key
5、Title：给你的密钥起个名字，比如 "My Windows PC"
6、Key：粘贴刚才复制的公钥内容
7、点击 Add SSH key

# 测试连接
ssh -T git@github.com
```

### https连接远程
```
#去 GitHub 仓库页面，点击绿色的 "Code" 按钮，选择 HTTPS 标签，复制地址
git remote remove origin

#推送代码
git push -u origin main

弹出窗口询问：
用户名：输入你的 GitHub 用户名
密码：注意！不是登录密码，而是需要输入 Personal Access Token

如何生成 Personal Access Token？
1、GitHub 右上角头像 → Settings
2、左侧最下方 → Developer settings
3、Personal access tokens → Tokens (classic)
4、Generate new token → Generate new token (classic)
5、设置：
Note：起个名字，比如 "my电脑"
Expiration：建议选 "No expiration"（不过期）
Select scopes：勾选 repo（所有仓库权限）

6、点击底部 Generate token
7、立即复制保存这个 token（页面关闭后就看不到了）

然后用这个 token 作为密码输入即可。

```

## 三、从0创建本地仓库

### 1、创建项目文件夹

```
# 创建一个新文件夹作为我们的项目
mkdir my-first-repo

# 进入这个文件夹
cd my-first-repo

```

### 2、初始化Git仓库
把这个普通文件夹变成 Git 仓库：  
```
# 初始化 Git 仓库
git init
```

### 3、创建第一个文件

```
# 创建一个 README.md 文件（用 echo 命令）
echo "# 我的第一个项目" > README.md

# 或者你也可以手动创建一个文本文件
```

### 4、查看仓库状态
```
git status

```

### 5、添加文件到暂存区
```
# 添加 README.md 到暂存区
git add README.md

# 或者添加所有文件（注意后面的点）
git add .

```

### 6、提交第一个版本
```
# 提交并添加提交信息
git commit -m "第一次提交：创建项目并添加README文件"

```

### 7、查看提交历史
```
# 查看提交日志
git log

# 或者用简洁模式查看
git log --oneline

```

### 完整流程
```
# 1. 编辑 README.md 文件（添加一些内容）
echo "这是一个用 Git 管理的项目。" >> README.md

# 2. 查看状态（看到文件被修改）
git status

# 3. 添加修改到暂存区
git add README.md

# 4. 提交修改
git commit -m "更新README，添加项目描述"

# 5. 查看历史
git log --oneline

```