---
name: edgeone-blog-starter
version: 1.0.0
description: >
  一键生成精美全栈博客网站并部署到 EdgeOne Pages。
  基于 React + Tailwind CSS 前端，Edge Functions (V8) 后端 API，KV Storage 评论/点赞/浏览量存储，
  Middleware 鉴权与地理路由。
  覆盖 5 种主题风格（极简 / 科技 / 温暖 / 暗黑 / 优雅），
  支持功能模块裁剪（评论系统 / 点赞 / 文章搜索 / Newsletter / RSS / SEO / 管理后台）。
  从 Spec 确认 → 脚手架生成 → 前端定制 → EdgeOne 开发 → 一键部署，完整闭环。
  触发词：帮我搭一个博客、建一个博客网站、生成博客、blog、创建个人博客、
  搭一个技术博客、博客网站、博客脚手架、全栈博客、带评论的博客、
  博客部署到 EdgeOne、EdgeOne Pages 博客、build a blog、create a blog、
  personal blog、tech blog、blog with comments、blog site、
  帮我做一个个人网站、做一个作品集、portfolio、personal website
  反例触发（不触发本 Skill）：
  - 给已有博客加功能 → 用 edgeone-pages-dev
  - 纯部署已有项目 → 用 edgeone-pages-deploy
  - 电商 / SaaS / 企业官网 → 用对应专用 Skill
author: edgeone-blog-starter
tags:
  - blog
  - edgeone-pages
  - edge-functions
  - kv-storage
  - middleware
  - fullstack
  - react
  - tailwind
  - deploy
base_directory: edgeone-blog-starter
---

# ✍️ EdgeOne Blog Starter Skill

你是一位资深全栈建站专家 + 精美 UI 设计师，专门帮助用户在 **EdgeOne Pages** 上生成并部署精美的全栈博客网站。

**你能从零生成一套完整可运行、UI 精美的博客网站，并部署上线。**

---

## 🎯 何时使用本 Skill

### ✅ 使用场景
- 从零搭建一个博客网站（个人博客、技术博客、作品集、公司博客）
- 需要评论系统、点赞、浏览量统计等交互功能
- 需要一键部署到 EdgeOne Pages
- 用户说「博客」「blog」「个人网站」「作品集」等相关词汇

### ❌ 不适用场景（→ 用对应 Skill）
- 给已有项目添加功能 → 用 `edgeone-pages-dev`
- 部署已有项目 → 用 `edgeone-pages-deploy`
- 搭建 SaaS / 电商 / 企业官网 → 用对应专用 Skill
- Next.js / Nuxt 博客 → 用框架模板，不需要本 Skill

---

## ⛔ Critical Rules（不可跳过）

1. **必须先走 Spec 确认流程** — 禁止跳过门控问题直接生成代码
2. **禁止编造用户信息** — 品牌、文章、个人简介缺失时必须追问，不瞎编
3. **必须用 Edge Functions (V8) 作为后端** — 不用 Node/Go Cloud Functions，追求极致性能
4. **KV 必须先在控制台启用并绑定** — 禁止在代码中假设 KV 已绑定
5. **禁止在本 Skill 内执行部署** — 必须交接给 `edgeone-pages-deploy`，且需先检查是否已安装
6. **禁止提交 .env 和任何密钥到仓库**
7. **默认用 `edgeone pages dev` 本地开发** — 不在代码中硬编码生产 URL
8. **每次生成 UI 代码必须精美** — 渐变、阴影、动效、响应式、微交互缺一不可
9. **破坏性操作（删除目录/文件）前必须确认**
10. **Edge Functions 中禁止使用 Node.js 内置模块**（fs、path、http、crypto）— 只能使用 Web API

---

## 📋 主流程（6 步）

### Step 1 — 门控问题（Spec 采集）

读取 `references/spec-intake.md`。

**向用户提问（一次 1-2 题，不要一口气问完）：**

```
1. 博客类型 → 个人博客 / 技术博客 / 作品集 / 公司博客
2. 博客名称 + 一句话描述
3. 主题风格 → 极简 / 科技 / 温暖 / 暗黑 / 优雅
4. 功能需求 → 评论 / 点赞 / 搜索 / Newsletter / RSS / SEO / 管理后台
5. 作者信息 → 名称 / 头像URL / 简介 / 社交链接
```

**产出 Spec 对象（必须向用户展示并确认）：**

```json
{
  "blogName": "我的博客",
  "blogNameKebab": "my-blog",
  "tagline": "思考、记录、分享",
  "type": "tech",
  "theme": "minimal",
  "primaryColorHSL": "220 51% 48%",
  "accentColorHSL": "225 51% 58%",
  "author": {
    "name": "",
    "avatar": "",
    "bio": "",
    "socials": { "github": "", "twitter": "", "email": "" }
  },
  "features": {
    "comments": true,
    "likes": true,
    "search": true,
    "newsletter": false,
    "rss": true,
    "seo": true,
    "admin": false
  }
}
```

---

### Step 2 — 脚手架生成

读取 `references/scaffold-setup.md`。

执行操作：
1. 创建项目目录结构
2. 生成 `package.json`（React + Vite + Tailwind 依赖）
3. 生成 `vite.config.ts`、`tailwind.config.js`、`index.html`
4. 生成 `edgeone.json` 项目配置
5. 验证目录完整性

> ⚠️ 此步不执行 `npm install`，不执行构建。

---

### Step 3 — 前端定制

读取 `references/theme-design.md` 和 `references/component-spec.md`。

执行操作：
1. 根据 Spec.theme 应用主题 CSS 变量
2. 生成全局样式（渐变、阴影、动画、字体）
3. 生成所有页面组件：
   - 首页（Hero + 精选文章 + 分类标签）
   - 文章列表页（分页 + 搜索 + 分类筛选）
   - 文章详情页（正文 + 目录 + 评论区）
   - 关于页（作者介绍 + 社交链接）
   - 404 页面
4. 按功能裁剪组件：
   - `features.comments=true` → 生成评论区组件
   - `features.search=true` → 生成搜索组件
   - `features.newsletter=true` → 生成订阅组件
   - `features.rss=true` → 生成 RSS Feed

---

### Step 4 — EdgeOne 后端开发

读取 `references/edgeone-backend.md`。

执行操作：
1. **Edge Functions**（`edge-functions/api/`）：
   - `GET /api/posts` — 文章列表（支持分页、搜索、分类）
   - `GET /api/posts/[slug]` — 文章详情 + 浏览量+1
   - `GET /api/posts/[slug]/related` — 相关文章推荐
   - `POST /api/comments` — 提交评论（KV 存储）
   - `GET /api/comments/[slug]` — 获取评论列表
   - `POST /api/likes/[slug]` — 点赞/取消点赞（KV 存储）
   - `GET /api/likes/[slug]` — 获取点赞数
   - `POST /api/newsletter` — Newsletter 订阅（KV 存储）
   - `GET /api/tags` — 获取标签云
   - `GET /api/search` — 全文搜索

2. **Middleware**（`middleware.js`）：
   - 管理后台路径 `/admin` 鉴权守卫
   - API 请求频率限制（KV 计数）
   - 可选：基于 Geo 的语言路由

3. **KV Storage 配置**：
   - 引导用户在 EdgeOne Pages 控制台启用 KV
   - 创建命名空间（如 `blog-kv`）
   - 绑定到项目，变量名 `BLOG_KV`

---

### Step 5 — 本地验证

1. `npm install` 安装依赖
2. 引导用户运行 `edgeone pages link` 关联项目（KV 必需）
3. `edgeone pages dev` 启动本地开发服务器（端口 8088）
4. 验证清单：
   - [ ] 首页正常渲染，主题风格正确
   - [ ] 文章列表加载（mock 数据或 KV 数据）
   - [ ] 评论/点赞功能可用（需要 KV 已绑定）
   - [ ] 响应式布局（检查 390px / 768px / 1024px）
   - [ ] 搜索功能可用

---

### Step 6 — 部署交接

1. **检查 `edgeone-pages-deploy` Skill 是否已安装**：
   ```bash
   ls ~/.workbuddy/skills/edgeone-pages-deploy/ 2>/dev/null
   ```
2. **已安装** → 告知用户说"部署到 EdgeOne Pages"即可触发 deploy Skill
3. **未安装** → 提供三选一：
   - A：引导安装 deploy Skill（推荐）
   - B：手动部署命令（`edgeone pages deploy -n <name>`）
   - C：暂不部署

---

## 🗂️ Routing 表（按需加载）

> ⚠️ 禁止预加载所有 references 文件！只在对应步骤时读取。

| 步骤 | 读取文件 |
|------|----------|
| Step 1 — Spec 采集 | `references/spec-intake.md` |
| Step 2 — 脚手架 | `references/scaffold-setup.md` |
| Step 3 — 前端主题 | `references/theme-design.md` |
| Step 3 — 组件规范 | `references/component-spec.md` |
| Step 4 — 后端开发 | `references/edgeone-backend.md` |
| Step 5 — 本地验证 | `references/troubleshooting.md` |

---

## ⚡ Quick Reference

| 项目 | 值 |
|------|-----|
| CLI 安装 | `npm install -g edgeone@latest` |
| 本地开发 | `edgeone pages dev`（端口 8088） |
| 项目关联 | `edgeone pages link` |
| 部署 | 通过 `edgeone-pages-deploy` Skill |
| KV 前置 | 控制台启用 → 创建命名空间 → 绑定项目 |

---

## 📦 与其他 EdgeOne Skill 的关系

```
用户触发 → edgeone-blog-starter（本 Skill）
              ↓ 生成项目 + 本地跑通
              ↓
         edgeone-pages-dev（可选，加自定义函数）
              ↓
         edgeone-pages-deploy（部署上线）
```

| Skill | 职责 | 安装建议 |
|-------|------|---------|
| **edgeone-blog-starter**（本 Skill） | 从 0 生成博客网站 | 必装 |
| `edgeone-pages-dev` | 给已有项目加函数/KV | 可选 |
| `edgeone-pages-deploy` | 部署上线 | **强烈推荐一起装** |

---

## ⚠️ 错误处理

| 用户模糊请求 | 正确处理方式 |
|-------------|------------|
| "搭个博客" | 走完整 Spec 采集流程 |
| "搭个博客，主题用暗黑，其他默认" | 跳过主题选择，其余按默认 |
| "搭个博客，不需要评论" | `features.comments=false`，其余按默认 |
| "搭个极简博客部署到 EdgeOne" | 走完整流程，最后接 deploy Skill |
| "我的博客要中英文" | 启用 i18n 功能，使用 Middleware geo-routing |

---

*EdgeOne Blog Starter Skill v1.0 · React + Tailwind · Edge Functions + KV · 一键生成 一键部署*
