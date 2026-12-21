# 也行的博客

个人技术博客，记录 Java / JavaWeb / SSM 学习笔记。

- 线上地址：<https://xing-ye.github.io>
- 技术栈：Hexo 6.1.0 + Fluid 主题（本仓库为编译后的静态产物，不含 Hexo 源工程）

## 目录结构

```
├── index.html            # 首页（page/2、page/3 为分页）
├── 2022/MM/DD/<slug>/    # 文章页面，图片与 index.html 同目录
├── archives/  categories/  tags/   # 归档、分类、标签页
├── about/  links/        # 关于、友链
├── css/  js/  img/       # 主题样式、脚本、图片
├── lib/                  # 本地化的第三方依赖（Bootstrap、jQuery、Valine 等）
├── local-search.xml      # 站内搜索索引
├── sitemap.xml  robots.txt
└── 404.html
```

## 本地预览

站点使用绝对路径，需从仓库根目录启动静态服务：

```bash
python -m http.server 8080
# 浏览器打开 http://localhost:8080/
```

## 日常维护

- 修改文章：编辑对应 `2022/MM/DD/<slug>/index.html`。
- 新增文章：仿照现有文章 HTML 模板新建目录与 `index.html`，并同步更新首页列表、`archives/`、`tags/`、`categories/` 及 `local-search.xml`。
- 上传：`git add` → `git commit` → `git push origin main`，GitHub Pages 约 1–2 分钟后自动构建。
- 第三方依赖已全部下载到 `lib/`，页面不再引用外部 CDN。

## 优化记录

- 2026-12-21：CDN 依赖本地化到 `lib/`；修正站点域名（原 `example.com`）；修复 Spring01 坏图；搜索索引 2.1MB → 155KB；新增 `robots.txt`、`sitemap.xml`；填充 meta keywords；删除未渲染的模板残留 `xml/local-search.xml`。
