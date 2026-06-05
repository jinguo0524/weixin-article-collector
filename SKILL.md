---
name: weixin-article-collector
description: Use when needing to automatically collect daily articles from WeChat public accounts (微信公众号) without official API access, especially when facing WeChat's closed ecosystem and anti-scraping measures.
---

# 微信公众号文章搜集器

## 概述

一个轻量级的自托管方案，用于通过微信读书（WeRead）API 代理，自动搜集关注的微信公众号每日文章。无需 Docker，无需 MySQL —— 仅需 Node.js 内置 SQLite 和少量 npm 包。

**核心原则：** 不要正面硬刚微信的封闭生态，而是在生态内找到合法的旁路（微信读书），而非逆向工程破解反爬机制。

## 适用场景

- 需要每日搜集特定微信公众号的最新文章
- 不拥有这些公众号（因此无法使用官方 API）
- 想要一个轻量级、零基础设施的解决方案
- 能够容忍偶尔的 API 不稳定（通过重试机制缓解）

**不适用场景：**
- 需要实时搜集文章（存在 5-30 分钟延迟）
- 需要搜集数百个公众号（不具备可扩展性）
- 无法使用微信读书 App

## 架构

```
微信读书 API 代理 (weread.111965.xyz)
        |
        v
  weread-api.js (API 封装 + 重试 + 认证)
        |
        v
  sync.js (增量同步：昨天+今天 → SQLite)
        |
        v
  output.js (按日期输出：独立 .md 文件 + 汇总)
        |
        v
  output/YYYY-MM-DD/ (文章内容 + _汇总.md)
```

## 数据策略

### 底量内容（自动维护）

- 每个公众号在 SQLite 库中保留最新 **20 篇文章**（含正文）
- 每次同步后自动清理超出 20 篇的旧文章
- 数据库路径：`data/weixin.db`

### 增量更新

- 每次运行只抓取**昨天和今天**两天的新文章
- 新文章自动入库（去重），并立即抓取正文内容
- 正文抓取间隔：800ms/篇，避免触发反爬

## 技术栈

| 组件 | 选择 | 原因 |
|------|------|------|
| 存储 | Node.js 内置 SQLite (`node:sqlite`) | 零配置，足够支撑 ~140 篇文章 |
| HTTP | 原生 `fetch` | 无需额外依赖 |
| HTML 解析 | `cheerio` | 轻量、快速 |
| 二维码登录 | `qrcode-terminal` | 在终端中渲染 ASCII 二维码 |
| 运行时 | Node.js v25+ | 需要 `--experimental-sqlite` 标志 |

## API 接口（通过微信读书代理）

| 接口 | 方法 | 用途 |
|------|------|------|
| `/api/v2/login/platform` | GET | 发起登录，获取二维码 UUID |
| `/api/v2/login/platform/:uuid` | GET | 轮询登录结果，获取 vid + token |
| `/api/v2/platform/wxs2mp` | POST | 通过文章链接查找公众号 mpId |
| `/api/v2/platform/mps/:mpId/articles?page=N` | GET | 分页拉取公众号文章列表（每页最多 20 篇） |

**认证方式：** 请求头带 `xid`（vid）和 `Authorization: Bearer <token>`。

## 正文提取策略

微信文章页面使用 JavaScript 动态渲染。仅依赖静态 DOM 解析（cheerio）是不够的。

**主要方法：** 从页面源码中的 `content_noencode` JS 变量提取：
```javascript
const noencodeMatch = html.match(/content_noencode:\s*'([^']*)'/);
if (noencodeMatch) {
  const raw = noencodeMatch[1];
  return raw.replace(/\\x0a/g, "\n").replace(/\\x22/g, '"').trim();
}
```

**回退方案：** 旧格式文章使用 `#js_content` DOM 元素。

## 日常使用流程

```bash
# 首次使用
npm run login   # 终端扫码登录微信读书
npm run setup -- --add "公众号名" "https://mp.weixin.qq.com/s/..."  # 添加公众号

# 日常使用
npm run run     # 一条命令：同步文章 + 输出当日清单
```

## 关键经验

1. **封闭系统的旁路思维：** 不要硬刚平台，在生态内找到合法的访问渠道。
2. **重试即基础设施：** 第三方代理服务不稳定，重试逻辑（最多 5 次，间隔 400ms）是必需的，不是可选的。
3. **工具链要匹配规模：** 不需要 Docker，不需要 MySQL。Node.js 内置能力已足够支撑 ~140 篇文章。
4. **规则文档化：** 把搜集规则写入 `RULES.md`，让 Agent 指令引用文档而非硬编码逻辑。

## 文件结构

```
weixin-scraper/
├── package.json           # 依赖：cheerio、qrcode-terminal
├── config.js              # 目标公众号配置
├── RULES.md               # 搜集规则文档
├── src/
│   ├── db.js              # SQLite 初始化、CRUD 操作
│   ├── login.js           # 扫码登录 + token 管理
│   ├── sync.js            # 文章同步核心逻辑（增量+正文抓取+自动清理）
│   ├── output.js          # 按日期输出 Markdown
│   ├── fetch-content.js   # 独立正文补抓工具
│   └── weread-api.js      # 微信读书 API 封装（含重试）
├── data/
│   ├── accounts.json      # 公众号配置（mpId 等）
│   └── weixin.db          # SQLite 数据库文件
├── auth.json              # 登录凭证（vid + token）
└── output/                # 输出目录
    └── YYYY-MM-DD/
        ├── _汇总.md        # 当日文章清单
        └── 文章标题.md     # 单篇全文
```

## 数据库设计（SQLite）

```sql
CREATE TABLE accounts (
  id          TEXT PRIMARY KEY,
  name        TEXT NOT NULL,
  intro       TEXT DEFAULT '',
  cover       TEXT DEFAULT '',
  created_at  TEXT DEFAULT (datetime('now'))
);

CREATE TABLE articles (
  id          TEXT PRIMARY KEY,
  account_id  TEXT NOT NULL,
  title       TEXT NOT NULL,
  url         TEXT DEFAULT '',
  pic_url     TEXT DEFAULT '',
  summary     TEXT DEFAULT '',
  content     TEXT DEFAULT '',
  html_content TEXT DEFAULT '',
  publish_at  INTEGER DEFAULT 0,
  created_at  TEXT DEFAULT (datetime('now')),
  FOREIGN KEY (account_id) REFERENCES accounts(id)
);

CREATE INDEX idx_articles_account_date
  ON articles(account_id, publish_at);
```

## 常见坑点

| 坑点 | 解法 |
|------|------|
| 二维码链接无法使用 | 通过 `qrcode-terminal` 在终端中渲染 ASCII 二维码 |
| API 随机返回空数组 | 最多重试 5 次，每次间隔 400ms |
| 文章正文"为空" | 优先从 `content_noencode` JS 变量提取，回退到 `#js_content` |
| Token 过期（约 1-2 小时） | 重新运行 `npm run login` 刷新 |

## 输出格式

**`_汇总.md` 示例：**

```markdown
## 文章清单（2026-06-04）

### 公众号A
- [文章标题](https://mp.weixin.qq.com/s/xxx) *06-04 06:30*

### 公众号B
- 今日无更新

---
*共 11 篇文章*
```

**单篇 `.md` 文件：**

```markdown
# 文章标题

**来源**：公众号A
**时间**：06-04 06:30
**原文链接**：https://mp.weixin.qq.com/s/xxx

---

（正文内容）
```

## 预估值

| 项目 | 数值 |
|------|------|
| 公众号数量 | ~7 个 |
| 每号保留文章 | 20 篇（底量） |
| 数据库总量 | ~140 篇（含正文） |
| 日常增量 | 昨天+今天，通常 10-30 篇 |
| 单次运行时间 | ~30 秒（无新文章）～ 2 分钟（有新增+抓正文） |
| 磁盘占用 | SQLite ~25MB + output 目录 |
