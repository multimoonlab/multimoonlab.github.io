# Lab Website (Minimal jemdoc Style)

纯静态 HTML + CSS 的经典 jemdoc 学术风实验室主页，无框架、无构建步骤、无外部依赖，直接双击 `index.html` 即可预览，也可直接推送到 GitHub Pages 上线。

## 目录结构

```text
multimoonlab.github.io/
├── index.html                        # 首页（实验室简介、更新动态、精选手稿、项目入口、联系方式）
├── manuscripts.html                  # 研究手稿 / 论文 / 技术笔记目录页
├── projects.html                     # 研究项目总览页
├── style.css                         # 全局样式表（经典 jemdoc 配色与排版）
├── manuscripts/
│   └── sample-manuscript.html        # 单篇手稿介绍页模板（含摘要、要点、资源、BibTeX）
└── projects/
    └── sample-project.html           # 单个项目介绍页模板（含概览、方法、关联手稿、命令示例）
```

## 日常更新方式

### 1. 新增一篇研究手稿
1. （可选）如果需要独立介绍页，复制 `manuscripts/sample-manuscript.html` 改名为 `manuscripts/your-paper.html`，修改标题、作者、摘要和 BibTeX。
2. 如果直接挂 PDF，新建一个 `files/` 目录放 PDF，链接写 `files/your-paper.pdf`（在子页内写 `../files/your-paper.pdf`）。
3. 在 `manuscripts.html`（以及需要的 `index.html`）的 `<ul>` 里加一条 `<li>`：

```html
<li>
  <a class="item-title" href="manuscripts/your-paper.html">Paper Title</a>
  <span class="item-links">
    <a href="manuscripts/your-paper.html">[Page]</a>
    <a href="files/your-paper.pdf">[PDF]</a>
    <a href="https://arxiv.org/abs/xxxx.xxxxx">[arXiv]</a>
  </span>
  <span class="item-meta">Author 1, Author 2. Working manuscript, Month Year.</span>
</li>
```

### 2. 新增一个项目介绍
1. 复制 `projects/sample-project.html` 改名为 `projects/your-project.html` 并填写内容。
2. 在 `projects.html` 和 `index.html` 中添加对应链接。

### 3. 本地预览与发布
- **本地预览**：直接用浏览器打开 `index.html`，或在 `multimoonlab.github.io/` 下运行 `python3 -m http.server 8000` 访问 `http://localhost:8000`。
- **GitHub Pages**：在 GitHub Desktop 中 Commit 并 Push 到 `main` 分支后，访问 `https://multimoonlab.github.io` 即可（首次需在仓库 `Settings -> Pages` 确认已启用）。
