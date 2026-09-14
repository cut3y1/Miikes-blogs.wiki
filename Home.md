# Miike's Blog

Miike's Blog 是一个基于 Astro 的个人静态博客，用于记录学习、开发过程和日常思考。项目由 [Fuwari](https://github.com/saicaca/fuwari) 模板二次定制而来，保留了 Fuwari 的博客布局、归档、搜索、深浅色模式和 Markdown 增强能力，并替换为 Miike 的站点信息、资源和主题偏好。

## 模板与框架

- 引用模板：[saicaca/fuwari](https://github.com/saicaca/fuwari)
- 构建框架：[Astro](https://astro.build/) 5
- 样式：Tailwind CSS 3、Stylus
- 交互：Svelte 5
- 搜索：Pagefind
- 内容：Markdown / Astro Content Collections
- 代码块与数学公式：Expressive Code、KaTeX

## 当前功能

- 首页文章列表
- 文章详情页
- 归档页
- 关于页
- Pagefind 本地全文搜索
- RSS 订阅
- sitemap 和 robots.txt
- 深浅色模式
- 四个固定主题色选项，默认淡粉色

## 主要目录

```text
src/
├─ content/posts/        # 博客文章
├─ content/spec/about.md # 关于页面
├─ components/           # Astro / Svelte 组件
├─ pages/                # 页面路由
├─ styles/               # 样式
└─ config.ts             # 站点配置

public/                  # 静态公开资源
docs/blog/               # 本项目维护说明
docs/upstream/           # Fuwari 原模板文档与示例
docs/assets/             # 文档图片素材
```

## 本地开发

建议使用 Node.js 22 或更新版本，并使用 pnpm。

```sh
pnpm install --frozen-lockfile
pnpm dev
```

本地开发地址：

```text
http://127.0.0.1:4321/
```

## 构建与检查

```sh
pnpm check
pnpm build
pnpm preview
```

`pnpm build` 会生成 Astro 静态站点和 Pagefind 搜索索引，输出目录是 `dist/`。

## 写文章

```sh
pnpm new-post my-post
```

新文章位于 `src/content/posts/`。将 frontmatter 里的 `draft` 设置为 `false` 后，文章会出现在正式构建中。

## 相关页面

- [[Mysql ER Model]]
