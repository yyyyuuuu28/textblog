# 部署到 GitHub Pages 指南

## 快速开始（5 分钟完成部署）

### 第一步：创建 GitHub 仓库

1. 登录你的 GitHub 账号
2. 点击右上角 **+** → **New repository**
3. 填写仓库名称：
   - **方案 A（推荐）**：`your-username.github.io`（将 `your-username` 替换为你的 GitHub 用户名）
     - 优点：网站可通过 `https://your-username.github.io/` 直接访问，无需后缀
   - **方案 B**：任意名称，如 `blog`
     - 访问地址：`https://your-username.github.io/blog/`
     - **注意**：选择此方案需要额外修改 `astro.config.mjs` 文件

4. 保持仓库为 **Public**（公开）
5. 点击 **Create repository**

---

### 第二步：上传代码到 GitHub

#### 方式一：直接上传（适合新手）

1. 在本项目文件夹中，删除 `.git` 文件夹（如果存在）
2. 将所有文件压缩为 ZIP
3. 在 GitHub 仓库页面点击 **Add file** → **Upload files**
4. 上传 ZIP 并解压，或直接拖拽所有文件
5. 点击 **Commit changes**

#### 方式二：Git 命令行（推荐）

```bash
# 进入项目目录
cd twilight-blog

# 删除旧的 git 历史（如果有）
rm -rf .git

# 初始化新仓库
git init
git add .
git commit -m "Initial commit"

# 关联你的 GitHub 仓库（替换 your-username 和 repo-name）
git remote add origin https://github.com/your-username/your-username.github.io.git

# 推送代码
git branch -M main
git push -u origin main
```

---

### 第三步：修改必要配置

#### 1. 修改站点 URL（必须）

编辑 `twilight.config.yaml` 文件：

```yaml
site:
    # 方案 A：username.github.io 仓库
    siteURL: "https://your-username.github.io/"
    
    # 方案 B：其他名称的仓库（如 blog）
    # siteURL: "https://your-username.github.io/blog/"
```

#### 2. 方案 B 额外修改（如仓库名不是 username.github.io）

编辑 `astro.config.mjs` 文件，找到并修改 `base` 配置：

```javascript
export default defineConfig({
    site: siteConfig.siteURL,
    base: "/blog/",  // ← 修改为你的仓库名，前后都要有斜杠
    // ...
});
```

#### 3. 个性化配置（可选）

编辑 `twilight.config.yaml` 文件，修改以下内容：

```yaml
site:
    title: "你的博客标题"
    subtitle: "博客副标题"
    
profile:
    name: "你的名字"
    bio: "个人简介"
    avatar: "/assets/images/avatar.jpg"  # 替换 public/assets/images/avatar.jpg
    
announcement:
    title: "公告标题"
    content: "公告内容"
```

---

### 第四步：启用 GitHub Pages

1. 打开 GitHub 仓库页面
2. 点击 **Settings**（设置）
3. 左侧菜单找到 **Pages**
4. **Source** 选择 **GitHub Actions**
5. 等待几秒，系统会自动识别 `deploy.yml` 工作流

---

### 第五步：触发自动部署

#### 方式一：自动触发（推荐）

直接修改任意文件并提交到 `main` 分支，GitHub Actions 会自动运行部署。

例如修改 `README.md` 并提交：

```bash
git add README.md
git commit -m "Trigger deployment"
git push origin main
```

#### 方式二：手动触发

1. 打开仓库页面的 **Actions** 标签
2. 点击左侧的 **Deploy to GitHub Pages**
3. 点击右侧的 **Run workflow** → **Run workflow**

---

### 第六步：等待部署完成

1. 打开仓库页面的 **Actions** 标签
2. 等待 **Deploy to GitHub Pages** 工作流显示绿色 ✓
3. 部署完成后，访问你的网站：
   - 方案 A：`https://your-username.github.io/`
   - 方案 B：`https://your-username.github.io/blog/`

首次部署可能需要 2-5 分钟，后续每次推送代码后会自动重新部署。

---

## 常见问题

### 部署后页面空白或 404？

- 检查 `siteURL` 是否配置正确（必须以 `/` 结尾）
- 如果是非 username.github.io 仓库，检查 `base` 配置是否正确
- 确保仓库是 **Public** 的

### 如何修改博客内容？

- 博客文章位于 `src/content/posts/` 目录
- 使用 Markdown 格式编写
- 修改后推送代码，网站会自动更新

### 如何更换主题颜色？

编辑 `twilight.config.yaml`：

```yaml
site:
    themeColor:
        hue: 255  # 0-360，例如：红色 0，青色 200，粉色 345
```

### 如何更换壁纸？

将图片放入 `public/assets/images/` 目录，然后编辑：

```yaml
site:
    wallpaper:
        src:
            desktop:
                - "/assets/images/your-wallpaper.jpg"
```

---

## 需要帮助？

- 查看官方文档：https://docs.twilight.spr-aachen.com/
- 查看原仓库：https://github.com/Spr-Aachen/Twilight
- GitHub Pages 官方文档：https://docs.github.com/pages
