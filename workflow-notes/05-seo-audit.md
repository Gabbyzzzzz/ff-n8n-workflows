# 05 — SEO Audit（SEO 审计）

> 源文件：`SEO Audit - ForeverFurEver.json`

---

## 这个工作流是什么

输入一个网页 URL，抓取 HTML，然后用 AI 分别做技术审计和内容审计，最后合并成一份带优先级的完整 SEO 报告。

**典型触发场景**：用户说"帮我审计一下首页的 SEO""检查这个产品页面有什么问题"。

---

## 节点逐个注释

### 节点 1：When Executed by Another Workflow
```
类型：executeWorkflowTrigger
输入参数：url（字符串）
```

### 节点 2：Normalize Input
```
类型：Set
作用：URL 标准化 + 默认值
```
- 如果 url 为空，默认审计 `https://foreverfurever.org/`
- **设计思路**：给一个合理的默认值，用户直接说"做个 SEO 审计"不传 URL 也能跑

### 节点 3：HTTP Request
```
类型：HTTP Request (GET)
作用：抓取目标网页的完整 HTML
```
- Response Format：text（不解析 JSON，拿原始 HTML）
- Timeout：10 秒
- 支持重定向

### 节点 4 & 5：SEO Technical Audit + SEO Content Audit（并行）
```
类型：Google Gemini (gemini-2.5-flash)
作用：两个并行的 AI 分析节点
```

**Technical Audit（技术审计）** 分析：
- 关键 SEO 问题（meta tags, canonical, robots 等）
- 性能优化机会（图片大小、脚本加载等）
- 无障碍问题（alt text, ARIA 等）
- 修复清单

**Content Audit（内容审计）** 分析：
- 页面意图摘要
- 关键词机会
- 内容缺口
- 修改建议
- 标题/meta description 建议

**并行设计思路**：
- HTTP Request 的输出同时连接到两个 Gemini 节点
- 两个审计维度独立，不互相依赖，并行执行节省时间
- 各自专注一个方向，Prompt 更聚焦，结果更好

### 节点 6：Merge
```
类型：Merge (Combine by Position)
作用：等两个并行分支都完成后，合并结果
```

### 节点 7：Edit Fields
```
类型：Set
作用：从两个审计结果中提取文本
```
- `technical` ← Technical Audit 的输出文本
- `content` ← Content Audit 的输出文本

### 节点 8：SEO Final Report
```
类型：Google Gemini (gemini-2.5-flash)
作用：将两份审计合并成一份最终报告
```
- 输出结构：
  1. Executive Summary（5 条要点）
  2. P0 修复（24 小时内必须做）
  3. P1 修复（7 天内）
  4. P2 改进（以后）
  5. 7 天行动计划表（Day / Task / Owner / Expected Impact / Effort）

### 节点 9：final_text
```
类型：Set
作用：提取最终报告文本
```

---

## 数据流

```
url → Normalize → HTTP 抓取 HTML
                       │
              ┌────────┴────────┐
              ▼                 ▼
       Technical Audit    Content Audit
              │                 │
              └────────┬────────┘
                       ▼
                     Merge
                       ▼
                  Edit Fields
                       ▼
                  Final Report
                       ▼
                   final_text
```

---

## 搭建步骤

### 前置条件
- Google Gemini API Key
- 无需其他外部服务

### Step 1：创建工作流
- 添加 Trigger，输入字段：url

### Step 2：URL 标准化
- Set 节点，设置默认 URL

### Step 3：抓取页面
- HTTP Request (GET)，Response Format = text，Timeout = 10s

### Step 4：并行审计（关键步骤）
- 从 HTTP Request 节点拉出**两条连线**，分别连接到两个 Gemini 节点
- Technical Audit：prompt 聚焦技术 SEO
- Content Audit：prompt 聚焦内容 SEO
- 两个节点使用相同的 Gemini 凭据

### Step 5：合并结果
- 添加 Merge 节点（Combine by Position）
- 两个审计节点分别连接 Merge 的 Input 1 和 Input 2

### Step 6：提取字段
- Set 节点提取 technical 和 content 两个字段

### Step 7：最终报告
- Gemini 节点，注入两份审计结果，要求生成带优先级的综合报告

### Step 8：测试
- 输入 `{"url": "https://foreverfurever.org/"}`
- 检查 HTML 是否正常抓取
- 检查两个审计是否并行执行
- 检查最终报告是否包含 P0/P1/P2 分级

---

## 调试要点

1. **HTML 抓取失败**：目标站可能有 bot 防护，可加 User-Agent header
2. **HTML 太大 LLM 超 token**：可在 Code 节点中截断 HTML（如只保留 `<head>` + `<body>` 的前 50000 字符）
3. **Merge 卡住**：确保两个分支都有输出，如果一个分支报错 Merge 会一直等
4. **final_text 取值路径不对**：Gemini 不同版本返回格式可能不同，检查 `.output[0].content[0].text` 路径
