# Scaffold Setup — 项目脚手架生成

## 执行顺序

1. 创建项目根目录（`{blogNameKebab}/`）
2. 生成 `package.json`
3. 生成 Vite + Tailwind 配置
4. 生成 EdgeOne 配置
5. 生成目录结构
6. 验证完整性

---

## 1. package.json

```json
{
  "name": "{blogNameKebab}",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "edgeone pages dev",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-router-dom": "^6.23.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.1",
    "autoprefixer": "^10.4.19",
    "postcss": "^8.4.38",
    "tailwindcss": "^3.4.4",
    "vite": "^5.3.1"
  }
}
```

---

## 2. vite.config.ts

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  build: {
    outDir: 'dist',
    sourcemap: true,
  },
  server: {
    port: 5173,
  },
})
```

---

## 3. tailwind.config.js

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  darkMode: 'class',
  theme: {
    extend: {
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        serif: ['Merriweather', 'Georgia', 'serif'],
        mono: ['JetBrains Mono', 'Fira Code', 'monospace'],
      },
      animation: {
        'fade-in': 'fadeIn 0.5s ease-out',
        'slide-up': 'slideUp 0.5s ease-out',
        'slide-in-left': 'slideInLeft 0.5s ease-out',
      },
      keyframes: {
        fadeIn: { '0%': { opacity: '0' }, '100%': { opacity: '1' } },
        slideUp: { '0%': { opacity: '0', transform: 'translateY(20px)' }, '100%': { opacity: '1', transform: 'translateY(0)' } },
        slideInLeft: { '0%': { opacity: '0', transform: 'translateX(-20px)' }, '100%': { opacity: '1', transform: 'translateX(0)' } },
      },
      typography: {
        DEFAULT: {
          css: {
            maxWidth: '72ch',
            lineHeight: '1.8',
          },
        },
      },
    },
  },
  plugins: [],
}
```

---

## 4. postcss.config.js

```javascript
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```

---

## 5. index.html

```html
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="{tagline}" />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Merriweather:ital,wght@0,400;0,700;1,400&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet" />
    <title>{blogName}</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

---

## 6. 完整目录结构

```
{blogNameKebab}/
├── index.html
├── package.json
├── vite.config.ts
├── tailwind.config.js
├── postcss.config.js
├── edgeone.json                    # EdgeOne Pages 项目配置
├── middleware.js                    # 边缘中间件（鉴权 + 限流）
├── edge-functions/                  # V8 边缘函数
│   └── api/
│       ├── posts/
│       │   ├── index.js            # GET /api/posts（列表+搜索+分页）
│       │   └── [slug].js           # GET /api/posts/:slug（详情+浏览量）
│       ├── comments/
│       │   ├── [slug].js           # GET /api/comments/:slug
│       │   └── submit.js           # POST /api/comments
│       ├── likes/
│       │   └── [slug].js           # GET/POST /api/likes/:slug
│       ├── tags/
│       │   └── index.js            # GET /api/tags
│       ├── search/
│       │   └── index.js            # GET /api/search?q=...
│       └── newsletter/
│           └── subscribe.js        # POST /api/newsletter
├── content/                         # Markdown 文章源文件
│   ├── posts/
│   │   ├── hello-world.md
│   │   └── getting-started.md
│   └── pages/
│       └── about.md
└── src/
    ├── main.tsx                     # React 入口
    ├── App.tsx                      # 路由配置
    ├── index.css                    # 全局样式 + Tailwind
    ├── components/
    │   ├── layout/
    │   │   ├── Navbar.tsx
    │   │   ├── Footer.tsx
    │   │   └── Layout.tsx
    │   ├── home/
    │   │   ├── HeroSection.tsx
    │   │   ├── FeaturedPosts.tsx
    │   │   └── TagCloud.tsx
    │   ├── post/
    │   │   ├── PostCard.tsx
    │   │   ├── PostList.tsx
    │   │   ├── PostDetail.tsx
    │   │   ├── TableOfContents.tsx
    │   │   ├── CommentSection.tsx
    │   │   └── LikeButton.tsx
    │   ├── search/
    │   │   └── SearchBar.tsx
    │   ├── newsletter/
    │   │   └── NewsletterForm.tsx
    │   └── common/
    │       ├── Tag.tsx
    │       ├── Pagination.tsx
    │       └── Loading.tsx
    ├── pages/
    │   ├── HomePage.tsx
    │   ├── PostListPage.tsx
    │   ├── PostDetailPage.tsx
    │   ├── AboutPage.tsx
    │   └── NotFoundPage.tsx
    ├── hooks/
    │   └── useApi.ts
    ├── lib/
    │   ├── markdown.ts             # Markdown 解析工具
    │   └── utils.ts                # 通用工具函数
    └── types/
        └── index.ts                # TypeScript 类型定义
```

---

## 7. edgeone.json

```json
{
  "name": "{blogNameKebab}",
  "description": "{tagline}",
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "installCommand": "npm install",
  "framework": "vite"
}
```

---

## 8. 完成确认清单

- [ ] 项目目录已创建
- [ ] `package.json` 存在且依赖正确
- [ ] `vite.config.ts` / `tailwind.config.js` / `postcss.config.js` 已生成
- [ ] `index.html` 已生成（标题和描述已替换）
- [ ] `edgeone.json` 已生成
- [ ] `src/` 目录结构完整
- [ ] `edge-functions/` 目录结构完整
- [ ] `middleware.js` 已生成（空壳）
- [ ] `content/` 目录包含示例文章

> ⚠️ 此步不执行 `npm install`，不执行构建。安装和构建在 Step 5 本地验证时进行。
