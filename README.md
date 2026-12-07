# 青砚阁 · 古风个人博客

一个纯静态、零依赖的古风个人博客网站，已部署到 GitHub Pages。

**线上地址：https://yii828.github.io/qingyan-blog/**
**仓库地址：https://github.com/yii828/qingyan-blog**

## 页面结构

| 文件 | 说明 |
| --- | --- |
| `index.html` | 首页：水墨封面、近期文章、旧卷重翻、题记、关于小阁 |
| `articles.html` | 文章列表与分类索引 |
| `article-1.html` ~ `article-4.html` | 四篇完整文章 |
| `about.html` | 关于页 |
| `assets/css/style.css` | 全站样式（宣纸配色、印章、响应式） |
| `assets/js/main.js` | 移动端菜单、导航高亮、滚动渐显 |
| `assets/img/hero-mountains.svg` | 手绘水墨远山封面图（SVG，无外部依赖） |

## 本地预览

在本目录执行：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 部署到 GitHub Pages

1. 在 GitHub 上新建一个公开仓库，名称建议 `qingyan-blog`（任意名称均可）。
2. 不要勾选 README / .gitignore / License 初始化选项，保持空仓库。
3. 在本地执行（把 `<用户名>` 和 `<仓库名>` 换成你自己的）：

```bash
git remote add origin https://github.com/<用户名>/<仓库名>.git
git branch -M main
git push -u origin main
```

4. 进入仓库页面 → **Settings** → **Pages** → Source 选择 **Deploy from a branch**，分支选 `main`，目录选 `/ (root)`，保存。
5. 等待 1–2 分钟，访问 `https://<用户名>.github.io/<仓库名>/` 即可公开访问。

> `.nojekyll` 文件已包含，可确保 GitHub Pages 不跳过以点开头的资源文件。

## 修改内容

- **改站名**：搜索全部 HTML 中的 `青砚阁` 替换即可。
- **改文章**：直接编辑对应 `article-*.html` 的正文区域；首页与列表页的摘要也需同步修改。
- **改配色**：编辑 `assets/css/style.css` 顶部的 `:root` 变量。
- **换封面**：替换 `assets/img/hero-mountains.svg`，或把 `index.html` 中 `hero-bg` 的 `src` 改成你自己的图片路径。
