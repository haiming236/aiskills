# Theme Design — 主题风格设计系统

## 5 种主题的完整 CSS 变量定义

---

## 主题 1：minimal（极简）

```css
:root {
  --background: 0 0% 100%;
  --foreground: 220 14% 10%;
  --primary: 220 51% 48%;
  --primary-dark: 220 51% 38%;
  --accent: 225 51% 58%;
  --accent-dark: 225 51% 48%;
  --muted: 220 14% 96%;
  --muted-foreground: 220 9% 46%;
  --card: 0 0% 100%;
  --card-foreground: 220 14% 10%;
  --border: 220 13% 91%;
  --ring: 220 51% 48%;
  --radius: 0.5rem;
  --hero-gradient: linear-gradient(135deg, hsl(220 14% 96%) 0%, hsl(0 0% 100%) 100%);
  --card-shadow: 0 1px 3px 0 rgb(0 0 0 / 0.05), 0 1px 2px -1px rgb(0 0 0 / 0.05);
  --card-hover-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.08), 0 4px 6px -4px rgb(0 0 0 / 0.05);
}

.dark {
  --background: 220 14% 6%;
  --foreground: 210 20% 98%;
  --primary: 220 51% 58%;
  --primary-dark: 220 51% 68%;
  --accent: 225 51% 68%;
  --accent-dark: 225 51% 58%;
  --muted: 220 14% 14%;
  --muted-foreground: 220 9% 60%;
  --card: 220 14% 10%;
  --card-foreground: 210 20% 98%;
  --border: 220 13% 18%;
  --ring: 220 51% 58%;
  --hero-gradient: linear-gradient(135deg, hsl(220 14% 10%) 0%, hsl(220 14% 6%) 100%);
  --card-shadow: 0 1px 3px 0 rgb(0 0 0 / 0.2);
  --card-hover-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.3);
}
```

**视觉特征**：大留白、细线分隔、衬线字体标题、黑白配图、优雅过渡

---

## 主题 2：tech（科技）

```css
:root {
  --background: 230 25% 6%;
  --foreground: 210 20% 98%;
  --primary: 250 51% 58%;
  --primary-dark: 250 51% 48%;
  --accent: 280 51% 58%;
  --accent-dark: 280 51% 48%;
  --muted: 230 15% 14%;
  --muted-foreground: 220 9% 60%;
  --card: 230 20% 10%;
  --card-foreground: 210 20% 98%;
  --border: 230 15% 20%;
  --ring: 250 51% 58%;
  --radius: 0.75rem;
  --hero-gradient: linear-gradient(135deg, hsl(250 51% 15%) 0%, hsl(230 25% 6%) 50%, hsl(280 30% 12%) 100%);
  --glow-primary: 0 0 20px hsl(250 51% 58% / 0.3);
  --glow-accent: 0 0 20px hsl(280 51% 58% / 0.3);
  --card-shadow: 0 0 0 1px hsl(250 51% 20%), 0 4px 16px hsl(0 0% 0% / 0.3);
  --card-hover-shadow: 0 0 0 1px hsl(250 51% 40%), 0 8px 32px hsl(250 51% 58% / 0.1);
  --grid-bg: linear-gradient(hsl(250 51% 15% / 0.3) 1px, transparent 1px),
             linear-gradient(90deg, hsl(250 51% 15% / 0.3) 1px, transparent 1px);
  --grid-size: 40px;
}
```

**视觉特征**：深色背景、霓虹渐变光晕、网格线背景、等宽代码字体、发光边框

---

## 主题 3：warm（温暖）

```css
:root {
  --background: 30 50% 97%;
  --foreground: 20 14% 10%;
  --primary: 20 51% 48%;
  --primary-dark: 20 51% 38%;
  --accent: 35 51% 58%;
  --accent-dark: 35 51% 48%;
  --muted: 30 30% 92%;
  --muted-foreground: 20 9% 46%;
  --card: 30 50% 100%;
  --card-foreground: 20 14% 10%;
  --border: 30 20% 88%;
  --ring: 20 51% 48%;
  --radius: 1rem;
  --hero-gradient: linear-gradient(135deg, hsl(30 50% 93%) 0%, hsl(35 40% 96%) 100%);
  --card-shadow: 0 2px 8px 0 hsl(20 30% 20% / 0.06);
  --card-hover-shadow: 0 12px 24px hsl(20 30% 20% / 0.1);
}
```

**视觉特征**：暖白/米色底、棕色调、圆角卡片（1rem）、柔和阴影、手写感装饰

---

## 主题 4：dark（暗黑）

```css
:root {
  --background: 230 15% 5%;
  --foreground: 0 0% 98%;
  --primary: 350 60% 55%;
  --primary-dark: 350 60% 45%;
  --accent: 280 60% 60%;
  --accent-dark: 280 60% 50%;
  --muted: 230 10% 15%;
  --muted-foreground: 0 0% 60%;
  --card: 230 12% 10%;
  --card-foreground: 0 0% 98%;
  --border: 230 10% 20%;
  --ring: 350 60% 55%;
  --radius: 0.5rem;
  --hero-gradient: linear-gradient(180deg, hsl(230 15% 8%) 0%, hsl(350 20% 8%) 100%);
  --glow-primary: 0 0 30px hsl(350 60% 55% / 0.2);
  --card-shadow: 0 0 0 1px hsl(230 10% 18%), 0 4px 16px hsl(0 0% 0% / 0.4);
  --card-hover-shadow: 0 0 0 1px hsl(350 60% 35%), 0 8px 32px hsl(350 60% 55% / 0.08);
}
```

**视觉特征**：极深灰/黑底、高对比度、发光效果、深色渐变、赛博朋克感

---

## 主题 5：elegant（优雅）

```css
:root {
  --background: 220 20% 97%;
  --foreground: 220 25% 12%;
  --primary: 225 40% 28%;
  --primary-dark: 225 40% 20%;
  --accent: 45 60% 52%;
  --accent-dark: 45 60% 42%;
  --muted: 220 15% 93%;
  --muted-foreground: 220 10% 45%;
  --card: 220 20% 100%;
  --card-foreground: 220 25% 12%;
  --border: 220 15% 88%;
  --ring: 225 40% 28%;
  --radius: 0.375rem;
  --hero-gradient: linear-gradient(135deg, hsl(220 20% 93%) 0%, hsl(225 25% 97%) 100%);
  --card-shadow: 0 1px 4px hsl(220 20% 20% / 0.06);
  --card-hover-shadow: 0 8px 20px hsl(220 20% 20% / 0.1);
  --divider: linear-gradient(90deg, transparent, hsl(45 60% 70%) 50%, transparent);
}
```

**视觉特征**：深蓝/墨绿底色、金色点缀、衬线字体、精致分隔线、古典感排版

---

## 通用全局样式

### globals.css 基础结构

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    /* 主题变量会在这里注入 */
  }

  * {
    @apply border-[hsl(var(--border))];
  }

  body {
    @apply bg-[hsl(var(--background))] text-[hsl(var(--foreground))];
    font-feature-settings: "rlig" 1, "calt" 1;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
  }

  /* 排版优化 */
  h1, h2, h3, h4, h5, h6 {
    @apply font-bold tracking-tight leading-tight;
  }

  /* Prose 文章样式 */
  .prose {
    @apply leading-relaxed;
  }

  .prose h2 { @apply text-2xl mt-10 mb-4; }
  .prose h3 { @apply text-xl mt-8 mb-3; }
  .prose p { @apply mb-4; }
  .prose a {
    @apply text-[hsl(var(--primary))] underline decoration-[hsl(var(--primary)/0.3)]
           hover:decoration-[hsl(var(--primary))];
    @apply transition-colors duration-200;
  }
  .prose code {
    @apply bg-[hsl(var(--muted))] px-1.5 py-0.5 rounded text-sm
           font-mono text-[hsl(var(--foreground))];
  }
  .prose pre {
    @apply bg-[hsl(var(--muted))] border border-[hsl(var(--border))]
           rounded-lg p-4 overflow-x-auto;
  }
  .prose blockquote {
    @apply border-l-4 border-[hsl(var(--primary))] pl-4 italic
           text-[hsl(var(--muted-foreground))];
  }
  .prose img {
    @apply rounded-lg shadow-md;
  }
  .prose ul, .prose ol {
    @apply pl-6 mb-4;
  }
  .prose ul { @apply list-disc; }
  .prose ol { @apply list-decimal; }
  .prose li { @apply mb-1; }
}

@layer components {
  /* 渐变文字 */
  .gradient-text {
    @apply bg-clip-text text-transparent bg-gradient-to-r;
    background-image: linear-gradient(135deg, hsl(var(--primary)), hsl(var(--accent)));
  }

  /* 卡片组件 */
  .card {
    @apply bg-[hsl(var(--card))] text-[hsl(var(--card-foreground))]
           border border-[hsl(var(--border))] rounded-[var(--radius)]
           shadow-[var(--card-shadow)];
    @apply transition-all duration-300;
  }

  .card:hover {
    @apply shadow-[var(--card-hover-shadow)];
    @apply -translate-y-0.5;
  }

  /* 按钮组件 */
  .btn-primary {
    @apply inline-flex items-center justify-center gap-2
           bg-[hsl(var(--primary))] text-white
           px-5 py-2.5 rounded-[var(--radius)]
           font-medium text-sm
           hover:bg-[hsl(var(--primary-dark))]
           active:scale-[0.98]
           transition-all duration-200;
  }

  .btn-outline {
    @apply inline-flex items-center justify-center gap-2
           border border-[hsl(var(--primary))] text-[hsl(var(--primary))]
           px-5 py-2.5 rounded-[var(--radius)]
           font-medium text-sm
           hover:bg-[hsl(var(--primary)/0.1)]
           active:scale-[0.98]
           transition-all duration-200;
  }

  /* 标签组件 */
  .tag {
    @apply inline-flex items-center px-3 py-1 rounded-full text-xs font-medium
           bg-[hsl(var(--primary)/0.1)] text-[hsl(var(--primary))]
           hover:bg-[hsl(var(--primary)/0.2)]
           transition-colors duration-200 cursor-pointer;
  }

  /* 动画工具类 */
  .animate-on-scroll {
    @apply opacity-0 translate-y-4;
    animation: slideUp 0.5s ease-out forwards;
  }
}
```

---

## 响应式断点规范

```css
/* Mobile-first 策略 */
/* 默认: < 640px（手机） */
/* sm: ≥ 640px（大手机/小平板） */
/* md: ≥ 768px（平板） */
/* lg: ≥ 1024px（笔记本） */
/* xl: ≥ 1280px（桌面） */
/* 2xl: ≥ 1536px（大桌面） */
```

**必须检查的视口**：390px / 768px / 1024px / 1440px
