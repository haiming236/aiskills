# ✍️ EdgeOne Blog Starter

一键生成精美全栈博客网站并部署到 EdgeOne Pages。

## ✨ 特性

- 🎨 **5 种精美主题** — 极简 / 科技 / 温暖 / 暗黑 / 优雅
- ⚡ **EdgeOne 全栈** — Edge Functions API + KV Storage + Middleware
- 💬 **评论系统** — 基于 KV 的轻量级评论
- ❤️ **点赞功能** — IP 去重，防刷赞
- 🔍 **全文搜索** — 标题 + 摘要搜索
- 📊 **浏览量统计** — 自动计数
- 📧 **Newsletter** — 邮箱订阅（可选）
- 🌍 **SEO 优化** — Open Graph + Sitemap（可选）
- 🚀 **一键部署** — 集成 edgeone-pages-deploy

## 🚀 快速开始

### 方式一：通过 AI 编程工具安装（推荐）

在 WorkBuddy / Claude Code / Cursor 中：

> 帮我搭一个博客部署到 EdgeOne Pages

AI Agent 会自动引导你完成所有步骤。

### 方式二：手动安装

```bash
# 1. 安装 EdgeOne CLI
npm install -g edgeone@latest

# 2. 创建项目（由 AI Agent 生成）
# ... 参见 SKILL.md 中的 6 步流程

# 3. 关联项目（KV 必需）
edgeone pages link

# 4. 本地开发
edgeone pages dev

# 5. 部署上线
# 通过 edgeone-pages-deploy Skill 自动部署
```

## 📁 项目结构

```
├── middleware.js              # 边缘中间件（限流 + 鉴权）
├── edge-functions/            # V8 边缘函数
│   └── api/
│       ├── posts/             # 文章 API
│       ├── comments/          # 评论 API（KV）
│       ├── likes/             # 点赞 API（KV）
│       ├── tags/              # 标签 API
│       ├── search/            # 搜索 API
│       └── newsletter/        # 订阅 API（KV）
├── content/posts/             # Markdown 文章源
└── src/                       # React 前端
    ├── components/            # UI 组件
    ├── pages/                 # 页面
    └── hooks/                 # 自定义 hooks
```

## 🎨 主题预览

| 主题 | 特征 |
|------|------|
| **极简** | 白底、大留白、衬线字体、黑白配图 |
| **科技** | 深色背景、霓虹渐变、网格线、等宽字体 |
| **温暖** | 暖白底、棕色调、圆角卡片、柔和阴影 |
| **暗黑** | 极深灰/黑底、高对比度、发光效果 |
| **优雅** | 深蓝/墨绿、金色点缀、精致分隔线 |

## 🔗 EdgeOne Pages 能力使用

| 能力 | 用途 | 文件位置 |
|------|------|---------|
| **Edge Functions** | 文章 API、评论、点赞、搜索 | `edge-functions/api/` |
| **KV Storage** | 评论、点赞、浏览量、订阅、限流 | 全局变量 `BLOG_KV` |
| **Middleware** | API 限流、管理后台鉴权、Geo 路由 | `middleware.js` |
| **一键部署** | 自动构建 + 上传 + CDN 分发 | edgeone-pages-deploy Skill |

## 🤝 与其他 Skill 的关系

| Skill | 职责 |
|-------|------|
| **edgeone-blog-starter**（本 Skill） | 从 0 生成博客网站 |
| `edgeone-pages-dev` | 给已有项目加函数/KV（可选） |
| `edgeone-pages-deploy` | 部署上线（**强烈推荐一起装**） |

## 📄 License

MIT
