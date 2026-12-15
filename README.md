# my-docs

本项目是《开源软件开发》课程实验七的MkDocs静态文档项目，使用Markdown编写文档，并通过GitHub Actions自动构建和部署到GitHub Pages。

- 项目地址：https://github.com/2603284329/my-docs
- 网站地址：https://2603284329.github.io/my-docs/

## 目录结构

```text
my-docs/
├── docs/
│   ├── index.md
│   ├── about.md
│   ├── guide.md
│   └── api.md
├── .github/
│   └── workflows/
│       └── deploy.yml
├── mkdocs.yml
└── README.md
```

## 本地预览与构建

```bash
python -m pip install mkdocs-material
mkdocs serve
mkdocs build
```
