# 如何创建个人介绍页面并部署到 GitHub Pages

本文档介绍如何从零开始创建一个简单的个人介绍 HTML 页面，并使用 GitHub Pages 免费托管。

## 目录

1. [准备工作](#准备工作)
2. [创建本地项目](#创建本地项目)
3. [创建 HTML 页面](#创建-html-页面)
4. [推送到 GitHub](#推送到-github)
5. [启用 GitHub Pages](#启用-github-pages)
6. [访问你的网站](#访问你的网站)

---

## 准备工作

### 需要的工具

- **Git**: 版本控制工具
- **GitHub 账号**: 用于托管代码和网站
- **代码编辑器**: 如 VS Code、Sublime Text 等
- **Terminal / 命令行**: 用于执行命令

### 安装 Git

**Mac:**
```bash
# 使用 Homebrew 安装
brew install git

# 或使用 Xcode Command Line Tools（推荐）
xcode-select --install
```

**Windows:**
下载并安装 [Git for Windows](https://git-scm.com/download/win)

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install git
```

### 配置 Git

首次使用 Git 前，需要配置用户信息：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

---

## 创建本地项目

### 1. 创建项目目录

在命令行中进入你想要存放项目的目录，然后创建新文件夹：

```bash
mkdir personal-intro
cd personal-intro
```

### 2. 初始化 Git 仓库

```bash
git init
```

---

## 创建 HTML 页面

### 1. 创建 `index.html` 文件

在项目目录下创建一个名为 `index.html` 的文件。这是网站的入口页面。

### 2. 编写 HTML 代码

以下是一个简单但美观的个人介绍页面示例：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>你的名字 - 个人介绍</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            max-width: 800px;
            width: 100%;
            padding: 60px 40px;
            text-align: center;
        }

        .avatar {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            margin: 0 auto 30px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 60px;
            color: white;
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
        }

        h1 {
            font-size: 3em;
            margin-bottom: 10px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .title {
            font-size: 1.3em;
            color: #666;
            margin-bottom: 40px;
        }

        .bio {
            font-size: 1.1em;
            color: #555;
            margin-bottom: 40px;
            line-height: 1.8;
        }

        .skills {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 12px;
            margin-bottom: 40px;
        }

        .skill {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 10px 20px;
            border-radius: 25px;
            font-size: 0.95em;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .skill:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(102, 126, 234, 0.4);
        }

        .links {
            display: flex;
            justify-content: center;
            gap: 20px;
        }

        .link {
            display: inline-block;
            padding: 15px 30px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            text-decoration: none;
            border-radius: 10px;
            font-weight: 600;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .link:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.5);
        }

        @media (max-width: 600px) {
            .container {
                padding: 40px 20px;
            }

            h1 {
                font-size: 2em;
            }

            .links {
                flex-direction: column;
            }

            .link {
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="avatar">👨‍💻</div>
        <h1>你的名字</h1>
        <p class="title">开发者 | 技术爱好者</p>
        <p class="bio">
            你好！我是你的名字，一名热爱技术的开发者。<br>
            专注于创造优雅的解决方案，享受探索新技术的乐趣。
        </p>
        <div class="skills">
            <span class="skill">Web开发</span>
            <span class="skill">Python</span>
            <span class="skill">JavaScript</span>
            <span class="skill">AI/ML</span>
            <span class="skill">开源贡献</span>
        </div>
        <div class="links">
            <a href="https://github.com/你的用户名" target="_blank" class="link">GitHub</a>
            <a href="mailto:你的邮箱@example.com" class="link">联系我</a>
        </div>
    </div>
</body>
</html>
```

### 3. 自定义内容

根据需要修改以下内容：
- `<title>` 标签中的标题
- `<h1>` 中的名字
- `.title` 中的职业/头衔
- `.bio` 中的自我介绍
- `.skills` 中的技能标签
- `.links` 中的链接地址

### 4. 预览页面

在浏览器中直接打开 `index.html` 文件，查看效果。

---

## 推送到 GitHub

### 1. 创建 GitHub 仓库

1. 访问 [GitHub](https://github.com) 并登录
2. 点击右上角的 **+** 按钮，选择 **New repository**
3. 填写仓库信息：
   - **Repository name**: 输入仓库名称（如 `personal-intro`）
   - **Public**: 选择 Public（免费）
   - 勾选 **Add a README file**（可选）
4. 点击 **Create repository**

### 2. 连接本地仓库到 GitHub

```bash
# 添加文件到暂存区
git add index.html

# 创建提交
git commit -m "Initial commit - 添加个人介绍页面"

# 添加远程仓库地址（替换为你的仓库地址）
git remote add origin https://github.com/你的用户名/仓库名.git

# 重命名主分支为 main（如果还不是）
git branch -M main

# 推送到 GitHub
git push -u origin main
```

### 3. 输入凭证

如果首次推送到 GitHub，会要求输入用户名和密码（或 Personal Access Token）。

**提示**: 如果使用密码验证失败，需要创建 Personal Access Token：
1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. 生成新 token，勾选 `repo` 权限
3. 使用 token 作为密码输入

---

## 启用 GitHub Pages

### 方法一：通过 GitHub 网页界面（推荐）

1. 访问你的仓库页面：`https://github.com/你的用户名/仓库名`
2. 点击 **Settings** 标签
3. 在左侧菜单中找到 **Pages**（在 "Code and automation" 部分下）
4. 在 **Build and deployment** 部分：
   - **Source**: 选择 `Deploy from a branch`
   - **Branch**: 选择 `main` 分支和 `/(root)` 目录
5. 点击 **Save** 保存

### 方法二：通过 GitHub CLI (gh)

如果你安装了 GitHub CLI 工具，可以使用命令：

```bash
# 创建 GitHub Pages 站点
gh api --method POST repos/你的用户名/仓库名/pages --input - << 'EOF'
{
  "source": {
    "branch": "main",
    "path": "/"
  }
}
EOF
```

### 等待部署

GitHub Pages 通常需要 1-5 分钟来完成部署。你可以：
- 在仓库的 **Actions** 标签查看部署进度
- 刷新 **Pages** 设置页面查看部署状态

---

## 访问你的网站

### 访问地址

你的网站将在以下地址访问：

```
https://你的用户名.github.io/仓库名/
```

### 示例

如果你的用户名是 `john`，仓库名是 `personal-intro`，访问地址就是：

```
https://john.github.io/personal-intro/
```

### 启用 HTTPS

GitHub Pages 默认启用 HTTPS，无需额外配置。

---

## 高级功能

### 1. 使用自定义域名

如果你有自己的域名，可以在 GitHub Pages 设置中配置：

1. 在 **Pages** 设置页面找到 **Custom domain**
2. 输入你的域名（如 `www.example.com`）
3. 按照提示在域名提供商处配置 DNS 记录：
   - **A 记录**: 指向 `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - **CNAME 记录**: 指向 `你的用户名.github.io`

### 2. 主域名设置

如果仓库名为 `你的用户名.github.io`，该仓库将成为你的主域名，直接访问 `https://你的用户名.github.io/` 即可。

### 3. 多页面网站

- 创建 `about.html`, `contact.html` 等文件
- 使用相对链接连接页面：`<a href="about.html">关于</a>`

### 4. 使用静态网站生成器

对于更复杂的网站，可以使用：
- **Jekyll**（GitHub Pages 原生支持）
- **Hugo**
- **Hexo**
- **Astro**

### 5. 添加分析

可以集成 Google Analytics 或其他分析工具来追踪访问数据。

---

## 常见问题

### Q: 为什么访问时显示 404？

**A:** 可能原因：
1. GitHub Pages 还在部署中，等待 2-5 分钟
2. 仓库名拼写错误
3. `index.html` 文件不在根目录

### Q: 如何修改网站内容？

**A:** 编辑 `index.html` 文件，然后：

```bash
git add index.html
git commit -m "更新内容"
git push
```

等待 GitHub 自动重新部署。

### Q: 可以使用 JavaScript 吗？

**A:** 可以！GitHub Pages 支持所有前端技术：HTML、CSS、JavaScript、Vue、React 等。

### Q: 有存储限制吗？

**A:** GitHub Pages 有以下限制：
- 单个仓库最大 1GB
- 每月带宽限制 100GB（软限制）

### Q: 如何更改域名前缀？

**A:** 仓库名就是 URL 的一部分。重命名仓库会改变访问地址，但需要手动更新链接。

---

## 总结

通过以上步骤，你已经成功：

✅ 创建了一个个人介绍 HTML 页面  
✅ 推送代码到 GitHub 仓库  
✅ 启用 GitHub Pages 免费托管  
✅ 获得了一个永久可访问的网站地址  

GitHub Pages 是托管静态网站的理想选择，免费、稳定、支持 HTTPS，适合个人博客、项目展示、个人简历等多种用途。

---

## 参考资源

- [GitHub Pages 官方文档](https://docs.github.com/pages)
- [HTML 入门教程](https://developer.mozilla.org/zh-CN/docs/Learn/HTML)
- [CSS 入门教程](https://developer.mozilla.org/zh-CN/docs/Learn/CSS)
- [Git 官方文档](https://git-scm.com/doc)

---

**祝你创建出自己的精彩网站！** 🎉
