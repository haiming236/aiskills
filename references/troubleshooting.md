# Troubleshooting — 常见问题排查

## KV Storage 问题

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| `BLOG_KV is not defined` | KV 未启用或未绑定 | 控制台启用 KV → 创建命名空间 → 绑定到项目（变量名 `BLOG_KV`） |
| `context.env.BLOG_KV` 返回 undefined | KV 是全局变量不是 env 属性 | 直接使用 `BLOG_KV.get()` / `BLOG_KV.put()` |
| `get()` 返回 Promise 对象 | 缺少 `await` | 所有 KV 操作必须 `await` |
| 本地开发 KV 不可用 | 项目未关联 | 运行 `edgeone pages link` |

## Edge Functions 问题

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| `require is not defined` | Edge Functions 是 V8 运行时，不是 Node.js | 禁止使用 `require()`、`fs`、`path` 等 Node.js API |
| `Response.json is not a function` | V8 环境不支持 `Response.json()` | 使用 `new Response(JSON.stringify(data), { headers: { 'Content-Type': 'application/json' } })` |
| 函数返回 500 | 代码语法错误或运行时异常 | 检查 `edgeone pages dev` 终端输出的错误日志 |
| 路由 404 | 文件路径与路由不匹配 | `cloud-functions/api/hello.js` → `/api/hello`，注意大小写 |

## 部署问题

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| `command not found: edgeone` | CLI 未安装 | `npm install -g edgeone@latest` |
| 登录浏览器未弹出 | 环境不支持浏览器 | 切换到 Token 登录 |
| 部署后 401 | 域名备案问题 | 绑定已备案的自定义域名 |
| 构建失败 | 依赖缺失 | 检查 `npm install` 输出，修复依赖 |

## 前端问题

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| CSS 变量不生效 | Tailwind 配置未引用 CSS 变量 | 确认 `globals.css` 中 `@layer base { :root { ... } }` 存在 |
| 图片不显示 | 外链图片或路径错误 | 确认图片 URL 可访问，或使用本地 `public/` 目录 |
| API 调用 404 | Edge Functions 未部署或路由不匹配 | 确认 `edgeone pages dev` 中函数已正确加载 |
| 页面空白 | JS 报错 | 检查浏览器控制台错误日志 |

## 快速诊断命令

```bash
# 检查 CLI 版本
edgeone -v

# 检查登录状态
edgeone whoami

# 检查项目关联
cat edgeone.json

# 本地开发（查看完整日志）
edgeone pages dev

# 构建测试
npm run build
```
