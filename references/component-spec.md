# Component Spec — 组件规范与代码模板

## 组件架构

所有组件遵循以下原则：
- React 18 函数式组件 + hooks
- TypeScript 类型安全
- Tailwind CSS 样式（className 为主）
- 语义化 HTML
- 动效：fade-in / slide-up / hover scale / active press
- 响应式：mobile-first

---

## Layout 组件

### Navbar.tsx

```tsx
import { useState, useEffect } from 'react'
import { Link, useLocation } from 'react-router-dom'

interface NavItem {
  label: string
  href: string
}

const navItems: NavItem[] = [
  { label: '首页', href: '/' },
  { label: '文章', href: '/posts' },
  { label: '关于', href: '/about' },
]

export function Navbar({ blogName, author }: { blogName: string; author: { name: string; avatar: string } }) {
  const [scrolled, setScrolled] = useState(false)
  const [mobileOpen, setMobileOpen] = useState(false)
  const location = useLocation()

  useEffect(() => {
    const handleScroll = () => setScrolled(window.scrollY > 20)
    window.addEventListener('scroll', handleScroll)
    return () => window.removeEventListener('scroll', handleScroll)
  }, [])

  return (
    <nav className={`fixed top-0 left-0 right-0 z-50 transition-all duration-300 ${
      scrolled
        ? 'bg-[hsl(var(--background)/0.85)] backdrop-blur-lg shadow-sm border-b border-[hsl(var(--border))]'
        : 'bg-transparent'
    }`}>
      <div className="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex items-center justify-between h-16">
          {/* Logo */}
          <Link to="/" className="flex items-center gap-3 group">
            {author.avatar && (
              <img src={author.avatar} alt={author.name}
                className="w-8 h-8 rounded-full ring-2 ring-[hsl(var(--primary)/0.3)] group-hover:ring-[hsl(var(--primary))] transition-all duration-200" />
            )}
            <span className="font-bold text-lg text-[hsl(var(--foreground))] group-hover:text-[hsl(var(--primary))] transition-colors">
              {blogName}
            </span>
          </Link>

          {/* Desktop Nav */}
          <div className="hidden md:flex items-center gap-1">
            {navItems.map(item => (
              <Link key={item.href} to={item.href}
                className={`px-4 py-2 rounded-lg text-sm font-medium transition-all duration-200 ${
                  location.pathname === item.href
                    ? 'text-[hsl(var(--primary))] bg-[hsl(var(--primary)/0.1)]'
                    : 'text-[hsl(var(--muted-foreground))] hover:text-[hsl(var(--foreground))] hover:bg-[hsl(var(--muted)/0.5)]'
                }`}>
                {item.label}
              </Link>
            ))}
          </div>

          {/* Mobile Menu Button */}
          <button onClick={() => setMobileOpen(!mobileOpen)}
            className="md:hidden p-2 rounded-lg hover:bg-[hsl(var(--muted)/0.5)] transition-colors"
            aria-label="Toggle menu">
            <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              {mobileOpen
                ? <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M6 18L18 6M6 6l12 12" />
                : <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M4 6h16M4 12h16M4 18h16" />}
            </svg>
          </button>
        </div>
      </div>

      {/* Mobile Menu */}
      <div className={`md:hidden transition-all duration-300 overflow-hidden ${
        mobileOpen ? 'max-h-64 opacity-100' : 'max-h-0 opacity-0'
      }`}>
        <div className="px-4 py-3 space-y-1 border-t border-[hsl(var(--border))] bg-[hsl(var(--background)/0.95)] backdrop-blur-lg">
          {navItems.map(item => (
            <Link key={item.href} to={item.href} onClick={() => setMobileOpen(false)}
              className={`block px-4 py-2 rounded-lg text-sm font-medium transition-colors ${
                location.pathname === item.href
                  ? 'text-[hsl(var(--primary))] bg-[hsl(var(--primary)/0.1)]'
                  : 'text-[hsl(var(--muted-foreground))] hover:bg-[hsl(var(--muted)/0.5)]'
              }`}>
              {item.label}
            </Link>
          ))}
        </div>
      </div>
    </nav>
  )
}
```

### Footer.tsx

```tsx
import { Link } from 'react-router-dom'

export function Footer({ blogName, author, socials }: {
  blogName: string
  author: { name: string }
  socials: { github?: string; twitter?: string; email?: string }
}) {
  return (
    <footer className="border-t border-[hsl(var(--border))] mt-20">
      <div className="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
        <div className="flex flex-col md:flex-row items-center justify-between gap-6">
          <div className="text-center md:text-left">
            <p className="font-semibold text-[hsl(var(--foreground))]">{blogName}</p>
            <p className="text-sm text-[hsl(var(--muted-foreground))] mt-1">
              &copy; {new Date().getFullYear()} {author.name}. All rights reserved.
            </p>
          </div>
          <div className="flex items-center gap-4">
            {socials.github && (
              <a href={socials.github} target="_blank" rel="noopener noreferrer"
                className="text-[hsl(var(--muted-foreground))] hover:text-[hsl(var(--foreground))] transition-colors">
                <svg className="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
              </a>
            )}
            {socials.twitter && (
              <a href={socials.twitter} target="_blank" rel="noopener noreferrer"
                className="text-[hsl(var(--muted-foreground))] hover:text-[hsl(var(--foreground))] transition-colors">
                <svg className="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M23.953 4.57a10 10 0 01-2.825.775 4.958 4.958 0 002.163-2.723c-.951.555-2.005.959-3.127 1.184a4.92 4.92 0 00-8.384 4.482C7.69 8.095 4.067 6.13 1.64 3.162a4.822 4.822 0 00-.666 2.475c0 1.71.87 3.213 2.188 4.096a4.904 4.904 0 01-2.228-.616v.06a4.923 4.923 0 003.946 4.827 4.996 4.996 0 01-2.212.085 4.936 4.936 0 004.604 3.417 9.867 9.867 0 01-6.102 2.105c-.39 0-.779-.023-1.17-.067a13.995 13.995 0 007.557 2.209c9.053 0 13.998-7.496 13.998-13.985 0-.21 0-.42-.015-.63A9.935 9.935 0 0024 4.59z"/></svg>
              </a>
            )}
            {socials.email && (
              <a href={`mailto:${socials.email}`}
                className="text-[hsl(var(--muted-foreground))] hover:text-[hsl(var(--foreground))] transition-colors">
                <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" /></svg>
              </a>
            )}
          </div>
        </div>
      </div>
    </footer>
  )
}
```

---

## Home 组件

### HeroSection.tsx

```tsx
import { Link } from 'react-router-dom'

export function HeroSection({ tagline, author }: {
  tagline: string
  author: { name: string; bio: string; avatar: string }
}) {
  return (
    <section className="relative min-h-[80vh] flex items-center justify-center overflow-hidden">
      {/* Background gradient */}
      <div className="absolute inset-0 bg-[var(--hero-gradient)]" />

      {/* Theme-specific decorative elements (tech theme: grid lines) */}
      <div className="absolute inset-0 opacity-[var(--deco-opacity, 0)]"
        style={{
          backgroundImage: 'var(--grid-bg)',
          backgroundSize: 'var(--grid-size)',
        }} />

      <div className="relative z-10 max-w-3xl mx-auto px-4 text-center animate-fade-in">
        {/* Avatar */}
        {author.avatar && (
          <img src={author.avatar} alt={author.name}
            className="w-24 h-24 rounded-full mx-auto mb-6 ring-4 ring-[hsl(var(--primary)/0.3)] shadow-lg" />
        )}

        {/* Blog name / Author name */}
        <h1 className="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight mb-4">
          <span className="gradient-text">{author.name}</span>
        </h1>

        {/* Tagline */}
        <p className="text-xl sm:text-2xl text-[hsl(var(--muted-foreground))] mb-4 animate-slide-up"
          style={{ animationDelay: '0.1s' }}>
          {tagline}
        </p>

        {/* Bio */}
        {author.bio && (
          <p className="text-base text-[hsl(var(--muted-foreground))] mb-8 max-w-lg mx-auto animate-slide-up"
            style={{ animationDelay: '0.2s' }}>
            {author.bio}
          </p>
        )}

        {/* CTA */}
        <div className="flex items-center justify-center gap-4 animate-slide-up" style={{ animationDelay: '0.3s' }}>
          <Link to="/posts" className="btn-primary">
            <svg className="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
            </svg>
            阅读文章
          </Link>
          <Link to="/about" className="btn-outline">了解更多</Link>
        </div>
      </div>
    </section>
  )
}
```

---

## Post 组件

### PostCard.tsx

```tsx
import { Link } from 'react-router-dom'

interface Post {
  slug: string
  title: string
  excerpt: string
  coverImage?: string
  date: string
  tags: string[]
  readTime: number
  views?: number
  likes?: number
}

export function PostCard({ post, index }: { post: Post; index: number }) {
  return (
    <article className="card overflow-hidden group animate-on-scroll"
      style={{ animationDelay: `${index * 0.1}s` }}>
      {/* Cover Image */}
      {post.coverImage && (
        <Link to={`/posts/${post.slug}`} className="block aspect-video overflow-hidden">
          <img src={post.coverImage} alt={post.title}
            className="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" />
        </Link>
      )}

      <div className="p-5">
        {/* Tags */}
        <div className="flex flex-wrap gap-2 mb-3">
          {post.tags.map(tag => (
            <Link key={tag} to={`/posts?tag=${tag}`} className="tag">{tag}</Link>
          ))}
        </div>

        {/* Title */}
        <Link to={`/posts/${post.slug}`}>
          <h2 className="text-xl font-bold text-[hsl(var(--card-foreground))] group-hover:text-[hsl(var(--primary))] transition-colors duration-200 line-clamp-2 mb-2">
            {post.title}
          </h2>
        </Link>

        {/* Excerpt */}
        <p className="text-sm text-[hsl(var(--muted-foreground))] line-clamp-3 mb-4">
          {post.excerpt}
        </p>

        {/* Meta */}
        <div className="flex items-center gap-4 text-xs text-[hsl(var(--muted-foreground))]">
          <time>{new Date(post.date).toLocaleDateString('zh-CN', { year: 'numeric', month: 'long', day: 'numeric' })}</time>
          <span>{post.readTime} 分钟阅读</span>
          {post.views !== undefined && <span>{post.views} 次阅读</span>}
          {post.likes !== undefined && <span>♥ {post.likes}</span>}
        </div>
      </div>
    </article>
  )
}
```

### CommentSection.tsx

```tsx
import { useState } from 'react'

interface Comment {
  id: string
  author: string
  content: string
  createdAt: string
  avatar?: string
}

export function CommentSection({ slug }: { slug: string }) {
  const [comments, setComments] = useState<Comment[]>([])
  const [form, setForm] = useState({ author: '', content: '' })
  const [loading, setLoading] = useState(false)

  // 加载评论
  useState(() => {
    fetch(`/api/comments/${slug}`)
      .then(res => res.json())
      .then(data => setComments(data.comments || []))
      .catch(() => {})
  })

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    if (!form.author.trim() || !form.content.trim()) return
    setLoading(true)
    try {
      const res = await fetch('/api/comments/submit', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ slug, author: form.author, content: form.content }),
      })
      const data = await res.json()
      if (data.success) {
        setComments(prev => [{ id: Date.now().toString(), author: form.author, content: form.content, createdAt: new Date().toISOString() }, ...prev])
        setForm({ author: '', content: '' })
      }
    } catch {}
    setLoading(false)
  }

  return (
    <section className="mt-12 border-t border-[hsl(var(--border))] pt-8">
      <h2 className="text-2xl font-bold mb-6">
        评论 ({comments.length})
      </h2>

      {/* Comment Form */}
      <form onSubmit={handleSubmit} className="mb-8 space-y-4">
        <input type="text" placeholder="你的名字" value={form.author}
          onChange={e => setForm({ ...form, author: e.target.value })}
          className="w-full px-4 py-2.5 rounded-lg border border-[hsl(var(--border))] bg-[hsl(var(--background))]
                     text-[hsl(var(--foreground))] placeholder:text-[hsl(var(--muted-foreground))]
                     focus:outline-none focus:ring-2 focus:ring-[hsl(var(--ring))] transition-all duration-200"
          required />
        <textarea placeholder="写下你的想法..." rows={3} value={form.content}
          onChange={e => setForm({ ...form, content: e.target.value })}
          className="w-full px-4 py-2.5 rounded-lg border border-[hsl(var(--border))] bg-[hsl(var(--background))]
                     text-[hsl(var(--foreground))] placeholder:text-[hsl(var(--muted-foreground))]
                     focus:outline-none focus:ring-2 focus:ring-[hsl(var(--ring))] transition-all duration-200 resize-none"
          required />
        <button type="submit" disabled={loading}
          className="btn-primary disabled:opacity-50 disabled:cursor-not-allowed">
          {loading ? '提交中...' : '发表评论'}
        </button>
      </form>

      {/* Comments List */}
      <div className="space-y-6">
        {comments.map(comment => (
          <div key={comment.id} className="flex gap-3 animate-fade-in">
            <div className="w-9 h-9 rounded-full bg-[hsl(var(--primary)/0.1)] flex items-center justify-center text-sm font-bold text-[hsl(var(--primary))] flex-shrink-0">
              {comment.author[0]?.toUpperCase()}
            </div>
            <div className="flex-1">
              <div className="flex items-center gap-2 mb-1">
                <span className="font-medium text-sm text-[hsl(var(--foreground))]">{comment.author}</span>
                <time className="text-xs text-[hsl(var(--muted-foreground))]">
                  {new Date(comment.createdAt).toLocaleDateString('zh-CN')}
                </time>
              </div>
              <p className="text-sm text-[hsl(var(--muted-foreground))] leading-relaxed">{comment.content}</p>
            </div>
          </div>
        ))}
        {comments.length === 0 && (
          <p className="text-center text-[hsl(var(--muted-foreground))] py-8">暂无评论，来抢沙发吧~</p>
        )}
      </div>
    </section>
  )
}
```

---

## UI 质量检查清单

每个页面/组件生成后必须通过以下检查：

- [ ] 使用 `hsl(var(--xxx))` CSS 变量（不硬编码颜色值）
- [ ] `transition-all duration-200/300` 过渡动画
- [ ] hover 态有视觉反馈（颜色变化/阴影/位移）
- [ ] active 态有 `scale-[0.98]` 按压反馈
- [ ] 响应式布局（检查 390px / 768px / 1024px）
- [ ] `line-clamp-*` 控制文本截断
- [ ] 图片有 `object-cover` + `aspect-ratio`
- [ ] 语义化 HTML（section / article / nav / main / aside）
- [ ] 焦点可见性（`focus:ring-2 focus:ring-[hsl(var(--ring))]`）
- [ ] 至少一个 `animate-*` 入场动画
