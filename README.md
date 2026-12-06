# Multimoon Lab Website

纯静态 HTML + CSS 的经典 jemdoc 学术风实验室官网，部署于 [https://multimoonlab.github.io](https://multimoonlab.github.io)。

## 目录结构

```text
multimoonlab.github.io/
├── index.html                           # 首页（Multimoon Lab 简介、三大方向、代表手稿、联系方式）
├── manuscripts.html                     # 手稿与专著总目录
├── projects.html                        # 三大研究项目总览
├── style.css                            # 全局 jemdoc 风格样式表
├── files/
│   ├── witsenhausen-comb.pdf            # Witsenhausen 手稿 PDF
│   └── zero-delay-gaussian-jscc.pdf     # Zero-Delay Vector Gaussian JSCC 手稿 PDF
├── manuscripts/
│   ├── marton-suboptimality.html        # Marton 反例介绍页
│   ├── zero-delay-gaussian.html         # Zero-Delay Gaussian 介绍页
│   └── witsenhausen-comb.html           # Witsenhausen 介绍页
└── projects/
    ├── ai-assisted-theory.html          # AI-Assisted Theoretical Research 项目页
    ├── elimination-geometry.html        # Elimination Geometry 项目页与专著介绍
    └── ai-life.html                     # AI Life 项目页
```

## 日常更新方式

1. **新增手稿**：
   - 将 PDF 放入 `files/`（或直接使用 arXiv 链接）；
   - 复制 `manuscripts/` 下任一页面修改为新手稿介绍页；
   - 在 `manuscripts.html`（以及需要的 `index.html` / 对应项目页）里新增一条 `<li>`。
2. **发布上线**：
   - 在 Mac 的 **GitHub Desktop** 中检查左侧改动 → 填写摘要 → 点 **Commit to main** → 点 **Push origin**，约 1 分钟自动生效。
