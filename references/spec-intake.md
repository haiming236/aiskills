# Spec Intake — 用户需求采集

## 目标

采集用户博客需求，产出结构化 `Spec` 对象，供后续脚手架和定制使用。

---

## 三条分支

### 分支 A：用户有详细描述

用户已描述了博客类型、风格、功能等 → 解析为 Spec → 补问缺失字段 → 确认

**解析策略：**

| Spec 字段 | 抽取策略 |
|-----------|----------|
| `blogName` | 找引号/专有名词、"叫 XX" / "called XX" |
| `tagline` | 找 slogan/tagline 附近，否则按 type 生成 |
| `type` | "技术"→`tech`；"个人"/"生活"→`personal`；"作品集"→`portfolio`；"公司"→`company` |
| `theme` | "暗黑"→`dark`；"极简"→`minimal`；"科技"→`tech`；"温暖"→`warm`；"优雅"→`elegant` |
| `primaryColorHSL` | 颜色词或 HEX → 转 HSL（见下方映射表） |

**颜色→HSL 映射表：**

| 颜色词 | HSL 值 |
|--------|--------|
| 蓝色 / blue | `220 51% 48%` |
| 紫色 / purple | `260 51% 48%` |
| 绿色 / green | `142 51% 48%` |
| 橙色 / orange | `25 51% 48%` |
| 红色 / red | `0 51% 48%` |
| 粉色 / pink | `330 51% 48%` |
| 青色 / teal | `180 51% 48%` |
| 靛蓝 / indigo | `235 51% 48%` |

**accentColorHSL 生成规则**：取 primary 色相 ±15°、饱和度 +10%、亮度 ±10%。

### 分支 B：内置问答（无详细描述）

按顺序提问，**一次 1-2 题**：

| 步骤 | 问题 | 选项/说明 | 产出字段 |
|------|------|----------|----------|
| B.1 | 博客类型是什么？ | 个人博客 / 技术博客 / 作品集 / 公司博客 | `type` |
| B.2 | 博客叫什么名字？+ 一句话描述？ | 自由输入 | `blogName` + `tagline` |
| B.3 | 喜欢什么风格？ | 极简 / 科技 / 温暖 / 暗黑 / 优雅 | `theme` |
| B.4 | 需要评论系统吗？ | 默认开启 | `features.comments` |
| B.5 | 需要点赞功能吗？ | 默认开启 | `features.likes` |
| B.6 | 需要文章搜索吗？ | 默认开启 | `features.search` |
| B.7 | 需要 Newsletter 订阅吗？ | 默认关闭 | `features.newsletter` |
| B.8 | 需要 RSS Feed 吗？ | 默认开启 | `features.rss` |
| B.9 | 需要 SEO 优化吗？ | 默认开启 | `features.seo` |
| B.10 | 需要管理后台吗？ | 默认关闭（追问管理员密码） | `features.admin` |
| B.11 | 作者信息？（名称/头像/简介/社交链接） | 自由输入 | `author.*` |
| B.12 | 汇总确认 Spec | 展示完整 Spec JSON | — |

### 分支 C：完全默认

直接使用预设规格：

```json
{
  "blogName": "My Blog",
  "blogNameKebab": "my-blog",
  "tagline": "Thoughts, stories and ideas.",
  "type": "personal",
  "theme": "minimal",
  "primaryColorHSL": "220 51% 48%",
  "accentColorHSL": "225 51% 58%",
  "author": {
    "name": "Author",
    "avatar": "",
    "bio": "A passionate writer and thinker.",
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

## 主题风格详情

| 主题 | CSS 变量 | 特征 |
|------|---------|------|
| **minimal（极简）** | 白底 + 深灰文字 + 细线分隔 | 大留白、衬线字体标题、黑白配图 |
| **tech（科技）** | 深色背景 + 霓虹渐变 | 等宽代码字体、光晕效果、网格线背景 |
| **warm（温暖）** | 暖白/米色底 + 棕色调 | 圆角卡片、柔和阴影、手写感 |
| **dark（暗黑）** | 深灰/黑底 + 明亮强调色 | 高对比度、发光效果、深色渐变 |
| **elegant（优雅）** | 深蓝/墨绿 + 金色点缀 | 衬线字体、精致分隔线、古典感 |

---

## 门控规则（依赖校验）

| 规则 | 依赖关系 |
|------|----------|
| `features.admin=true` → `features.comments=true` | 管理后台需要管理评论 |
| `features.comments=true` → 需要 KV 存储 | 评论存储在 KV 中 |
| `features.likes=true` → 需要 KV 存储 | 点赞计数存储在 KV 中 |
| `features.newsletter=true` → 需要 KV 存储 | 订阅邮箱存储在 KV 中 |
| `features.search=true` → KV 或文章索引 | 搜索需要 KV 索引 |

> ⚠️ 如果用户选择的组合违反依赖规则，提示并让用户调整。

---

## 确认话术

```
✅ 以下是为你生成的博客规格，请确认：

📝 博客名称：{blogName}
💬 描述：{tagline}
🎨 风格：{theme}
🔧 功能：评论 ✓  点赞 ✓  搜索 ✓  RSS ✓  Newsletter ✗  管理 ✗

有没有要调整的？确认后我开始生成。
```
