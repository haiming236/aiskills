# EdgeOne Backend — Edge Functions + KV + Middleware

## 架构概览

```
用户请求
  │
  ├── middleware.js（边缘中间件）
  │     ├── API 限流（KV 计数）
  │     ├── /admin 鉴权守卫
  │     └── Geo 语言路由（可选）
  │
  ├── edge-functions/api/（V8 边缘函数）
  │     ├── posts/（文章 API）
  │     ├── comments/（评论 API → KV）
  │     ├── likes/（点赞 API → KV）
  │     ├── tags/（标签 API → KV）
  │     ├── search/（搜索 API → KV）
  │     └── newsletter/（订阅 API → KV）
  │
  └── 静态资源（index.html + dist/）
```

> ⚠️ **所有 Edge Functions 运行在 V8 环境，不是 Node.js！**
> - 禁止使用 `fs`、`path`、`http`、`crypto` 等 Node.js 内置模块
> - 禁止使用 `require()` 或 npm 包
> - 只能使用 Web API：`fetch`、`Request`、`Response`、`URL`、`crypto.subtle`
> - `Response.json()` **不可用**，必须用 `new Response(JSON.stringify(data), headers)`

---

## KV Storage 配置

### 前置条件

1. 登录 EdgeOne Pages 控制台
2. 进入「KV Storage」页面 → 点击「申请开通」
3. 创建命名空间（如 `blog-kv`）
4. 绑定到项目，变量名设为 `BLOG_KV`
5. 运行 `edgeone pages link` 关联项目

> **BLOG_KV 是全局变量**，在 Edge Functions 中直接使用 `BLOG_KV.get()` / `BLOG_KV.put()`，**不是** `context.env.BLOG_KV`

### KV 数据结构设计

```
BLOG_KV 键空间设计（使用前缀隔离）：

post:{slug}              → 文章元数据 JSON（标题、标签、日期、阅读时间）
post:{slug}:content      → 文章正文 HTML
post:{slug}:views        → 浏览量计数（字符串数字）
post:{slug}:likes        → 点赞数计数（字符串数字）
post:{slug}:liked_ips    → 点赞 IP 集合 JSON（防重复点赞）

comment:{slug}           → 评论列表 JSON 数组
comment:{slug}:count     → 评论总数（字符串数字）

tag:{name}               → 标签下的文章 slug 列表 JSON
tags:all                 → 所有标签名 JSON 数组

newsletter:subscribers   → 订阅邮箱列表 JSON 数组

rate:{ip}:{window}       → API 限流计数（1分钟窗口）
```

---

## Edge Functions 代码

### GET /api/posts（文章列表）

**文件**：`edge-functions/api/posts/index.js`

```javascript
export async function onRequestGet(context) {
  const { searchParams } = new URL(context.request.url)
  const page = parseInt(searchParams.get('page') || '1')
  const limit = parseInt(searchParams.get('limit') || '10')
  const tag = searchParams.get('tag') || ''
  const search = searchParams.get('search') || ''

  // 从 KV 获取所有文章
  const allTags = await BLOG_KV.get('tags:all', 'json') || []
  let posts = []

  for (const slug of allTags) {
    const meta = await BLOG_KV.get(`post:${slug}`, 'json')
    if (meta) posts.push({ slug, ...meta })
  }

  // 标签筛选
  if (tag) {
    const tagPosts = await BLOG_KV.get(`tag:${tag}`, 'json') || []
    posts = posts.filter(p => tagPosts.includes(p.slug))
  }

  // 搜索（标题 + 摘要）
  if (search) {
    const q = search.toLowerCase()
    posts = posts.filter(p =>
      p.title.toLowerCase().includes(q) ||
      (p.excerpt || '').toLowerCase().includes(q)
    )
  }

  // 排序（最新优先）
  posts.sort((a, b) => new Date(b.date) - new Date(a.date))

  // 分页
  const total = posts.length
  const start = (page - 1) * limit
  const paginated = posts.slice(start, start + limit)

  // 补充浏览量和点赞数
  for (const post of paginated) {
    post.views = parseInt(await BLOG_KV.get(`post:${post.slug}:views`)) || 0
    post.likes = parseInt(await BLOG_KV.get(`post:${post.slug}:likes`)) || 0
  }

  return new Response(JSON.stringify({
    posts: paginated,
    pagination: { page, limit, total, totalPages: Math.ceil(total / limit) }
  }), {
    headers: {
      'Content-Type': 'application/json',
      'Cache-Control': 'public, max-age=60', // 缓存 60 秒
    }
  })
}
```

### GET /api/posts/[slug]（文章详情 + 浏览量+1）

**文件**：`edge-functions/api/posts/[slug].js`

```javascript
export async function onRequestGet(context) {
  const { slug } = context.params

  // 获取文章元数据
  const meta = await BLOG_KV.get(`post:${slug}`, 'json')
  if (!meta) {
    return new Response(JSON.stringify({ error: 'Post not found' }), {
      status: 404,
      headers: { 'Content-Type': 'application/json' }
    })
  }

  // 获取文章内容
  const content = await BLOG_KV.get(`post:${slug}:content`) || ''

  // 浏览量 +1
  const views = (parseInt(await BLOG_KV.get(`post:${slug}:views`)) || 0) + 1
  await BLOG_KV.put(`post:${slug}:views`, String(views))

  // 点赞数
  const likes = parseInt(await BLOG_KV.get(`post:${slug}:likes`)) || 0

  // 评论数
  const commentCount = parseInt(await BLOG_KV.get(`comment:${slug}:count`)) || 0

  // 相关文章（同标签）
  const related = []
  if (meta.tags && meta.tags.length > 0) {
    const tagPosts = await BLOG_KV.get(`tag:${meta.tags[0]}`, 'json') || []
    for (const rSlug of tagPosts.slice(0, 4)) {
      if (rSlug !== slug) {
        const rMeta = await BLOG_KV.get(`post:${rSlug}`, 'json')
        if (rMeta) related.push({ slug: rSlug, ...rMeta })
      }
    }
  }

  return new Response(JSON.stringify({
    slug, ...meta, content, views, likes, commentCount, related
  }), {
    headers: {
      'Content-Type': 'application/json',
      'Cache-Control': 'no-cache', // 每次都需要更新浏览量
    }
  })
}
```

### POST /api/comments（提交评论）

**文件**：`edge-functions/api/comments/submit.js`

```javascript
export async function onRequestPost(context) {
  const body = await context.request.json()
  const { slug, author, content } = body

  // 校验
  if (!slug || !author?.trim() || !content?.trim()) {
    return new Response(JSON.stringify({ error: 'Missing required fields: slug, author, content' }), {
      status: 400,
      headers: { 'Content-Type': 'application/json' }
    })
  }

  // 内容长度限制
  if (content.length > 2000) {
    return new Response(JSON.stringify({ error: 'Comment too long (max 2000 characters)' }), {
      status: 400,
      headers: { 'Content-Type': 'application/json' }
    })
  }

  // 获取现有评论
  const comments = await BLOG_KV.get(`comment:${slug}`, 'json') || []

  // 创建新评论
  const newComment = {
    id: `c_${Date.now()}_${Math.random().toString(36).slice(2, 8)}`,
    author: author.trim(),
    content: content.trim(),
    createdAt: new Date().toISOString(),
  }

  // 追加评论
  comments.unshift(newComment)
  await BLOG_KV.put(`comment:${slug}`, JSON.stringify(comments))
  await BLOG_KV.put(`comment:${slug}:count`, String(comments.length))

  return new Response(JSON.stringify({ success: true, comment: newComment }), {
    status: 201,
    headers: { 'Content-Type': 'application/json' }
  })
}
```

### GET /api/comments/[slug]（获取评论）

**文件**：`edge-functions/api/comments/[slug].js`

```javascript
export async function onRequestGet(context) {
  const { slug } = context.params
  const comments = await BLOG_KV.get(`comment:${slug}`, 'json') || []
  const count = parseInt(await BLOG_KV.get(`comment:${slug}:count`)) || 0

  return new Response(JSON.stringify({ comments, count }), {
    headers: {
      'Content-Type': 'application/json',
      'Cache-Control': 'public, max-age=30',
    }
  })
}
```

### POST/GET /api/likes/[slug]（点赞）

**文件**：`edge-functions/api/likes/[slug].js`

```javascript
// 点赞（POST）
export async function onRequestPost(context) {
  const { slug } = context.params
  const body = await context.request.json().catch(() => ({}))
  const ip = context.request.headers.get('CF-Connecting-IP') || 'unknown'

  // 检查是否已点赞
  const likedIps = await BLOG_KV.get(`post:${slug}:liked_ips`, 'json') || []
  if (likedIps.includes(ip)) {
    // 取消点赞
    const filtered = likedIps.filter(i => i !== ip)
    await BLOG_KV.put(`post:${slug}:liked_ips`, JSON.stringify(filtered))
    const likes = Math.max(0, (parseInt(await BLOG_KV.get(`post:${slug}:likes`)) || 0) - 1)
    await BLOG_KV.put(`post:${slug}:likes`, String(likes))
    return new Response(JSON.stringify({ liked: false, likes }), {
      headers: { 'Content-Type': 'application/json' }
    })
  }

  // 添加点赞
  likedIps.push(ip)
  await BLOG_KV.put(`post:${slug}:liked_ips`, JSON.stringify(likedIps))
  const likes = (parseInt(await BLOG_KV.get(`post:${slug}:likes`)) || 0) + 1
  await BLOG_KV.put(`post:${slug}:likes`, String(likes))
  return new Response(JSON.stringify({ liked: true, likes }), {
    status: 201,
    headers: { 'Content-Type': 'application/json' }
  })
}

// 获取点赞数（GET）
export async function onRequestGet(context) {
  const { slug } = context.params
  const likes = parseInt(await BLOG_KV.get(`post:${slug}:likes`)) || 0
  const ip = context.request.headers.get('CF-Connecting-IP') || ''
  const likedIps = await BLOG_KV.get(`post:${slug}:liked_ips`, 'json') || []
  return new Response(JSON.stringify({ likes, liked: likedIps.includes(ip) }), {
    headers: { 'Content-Type': 'application/json', 'Cache-Control': 'public, max-age=30' }
  })
}
```

### POST /api/newsletter（Newsletter 订阅）

**文件**：`edge-functions/api/newsletter/subscribe.js`

```javascript
export async function onRequestPost(context) {
  const body = await context.request.json()
  const { email } = body

  // 校验邮箱格式
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email)) {
    return new Response(JSON.stringify({ error: 'Invalid email address' }), {
      status: 400,
      headers: { 'Content-Type': 'application/json' }
    })
  }

  // 获取现有订阅列表
  const subscribers = await BLOG_KV.get('newsletter:subscribers', 'json') || []

  // 检查是否已订阅
  if (subscribers.includes(email.toLowerCase())) {
    return new Response(JSON.stringify({ success: true, message: 'Already subscribed' }), {
      headers: { 'Content-Type': 'application/json' }
    })
  }

  // 添加订阅
  subscribers.push(email.toLowerCase())
  await BLOG_KV.put('newsletter:subscribers', JSON.stringify(subscribers))

  return new Response(JSON.stringify({ success: true, message: 'Subscribed successfully' }), {
    status: 201,
    headers: { 'Content-Type': 'application/json' }
  })
}
```

---

## Middleware

**文件**：`middleware.js`（项目根目录）

```javascript
export const config = {
  matcher: ['/api/:path*', '/admin/:path*'],
}

export async function middleware(context) {
  const url = new URL(context.request.url)
  const ip = context.clientIp || 'unknown'

  // === API 限流（每 IP 每分钟 60 次请求）===
  if (url.pathname.startsWith('/api/')) {
    const now = Math.floor(Date.now() / 60000) // 1分钟窗口
    const rateKey = `rate:${ip}:${now}`
    const count = parseInt(await BLOG_KV.get(rateKey)) || 0

    if (count >= 60) {
      return new Response(JSON.stringify({ error: 'Rate limit exceeded' }), {
        status: 429,
        headers: {
          'Content-Type': 'application/json',
          'Retry-After': '60',
        }
      })
    }

    await BLOG_KV.put(rateKey, String(count + 1), { expirationTtl: 120 })
  }

  // === 管理后台鉴权 ===
  if (url.pathname.startsWith('/admin')) {
    const token = context.request.headers.get('Authorization')
    // 简单的 Bearer Token 鉴权（生产环境应使用更安全的方式）
    const adminToken = await BLOG_KV.get('admin:token')
    if (!token || token !== `Bearer ${adminToken}`) {
      return new Response(JSON.stringify({ error: 'Unauthorized' }), {
        status: 401,
        headers: { 'Content-Type': 'application/json' }
      })
    }
  }

  return context.next()
}
```

---

## 文章导入脚本

为了将 Markdown 文章导入 KV，提供一个辅助脚本：

**文件**：`scripts/sync-posts-to-kv.mjs`

```javascript
/**
 * 将 content/posts/*.md 同步到 EdgeOne KV
 * 用法：node scripts/sync-posts-to-kv.mjs
 *
 * 前置条件：
 * 1. edgeone pages link 已关联项目
 * 2. KV 已启用并绑定（变量名 BLOG_KV）
 * 3. 此脚本在 cloud-functions 环境中运行，或通过 EdgeOne API 调用
 */

// 注意：此脚本为概念性展示
// 实际使用需要通过 EdgeOne Pages CLI 或 API 操作 KV
// 可在 edge-functions/api/admin/sync.js 中实现同步端点
```

---

## API 汇总表

| 方法 | 路径 | 功能 | KV 键 |
|------|------|------|-------|
| GET | `/api/posts` | 文章列表（分页/搜索/标签筛选） | `tags:all`, `post:*`, `tag:*` |
| GET | `/api/posts/:slug` | 文章详情 + 浏览量+1 | `post:*` |
| GET | `/api/comments/:slug` | 评论列表 | `comment:*` |
| POST | `/api/comments/submit` | 提交评论 | `comment:*` |
| GET | `/api/likes/:slug` | 点赞状态和数量 | `post:*:likes` |
| POST | `/api/likes/:slug` | 点赞/取消点赞 | `post:*:likes`, `post:*:liked_ips` |
| POST | `/api/newsletter/subscribe` | 邮箱订阅 | `newsletter:subscribers` |
| GET | `/api/tags` | 标签云 | `tags:all` |
| GET | `/api/search?q=xxx` | 全文搜索 | `post:*`（遍历搜索） |
