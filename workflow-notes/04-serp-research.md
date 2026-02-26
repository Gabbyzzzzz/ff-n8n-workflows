# 04 — SERP Research（搜索引擎竞品研究）

> 源文件：`SERP Research - ForeverFurEver.json`

---

## 这个工作流是什么

输入一个关键词，调用 Google 搜索 API 获取排名前 10 的结果，然后用 AI 分析竞品、提取长尾词、生成内容大纲和行动计划。

**典型触发场景**：用户说"pet urn 这个词谁排在前面""帮我研究一下 dog memorial 的竞品"。

---

## 节点逐个注释

### 节点 1：When Executed by Another Workflow
```
类型：executeWorkflowTrigger
输入参数：keyword（字符串）
```
- 测试用 pinData：`{"keyword": "pet urn"}`

### 节点 2：Input - Keyword
```
类型：Set
作用：标准化关键词字段名为 Keyword（首字母大写）
```
- 简单的字段重命名，确保后续节点引用一致

### 节点 3：HTTP Request（Serper API）
```
类型：HTTP Request (POST)
作用：调用 Serper.dev 获取 Google SERP 数据
```
- URL：`https://google.serper.dev/search`
- Headers：
  - `X-API-KEY`：Serper API Key（当前硬编码）
  - `Content-Type`：application/json
- Body：`{"q": "关键词", "num": "10"}`
- 返回数据包含：organic（自然搜索结果）、peopleAlsoAsk（PAA）、relatedSearches（相关搜索）、knowledgeGraph

**Serper.dev 的选择理由**：
- 比直接用 Google Custom Search API 便宜
- 返回格式更干净（直接是 JSON，不需要解析 HTML）
- 包含 PAA 和 Related Searches（Google 官方 API 不提供）

### 节点 4：Extract SERP Core
```
类型：Code (JavaScript)
作用：从 Serper 的完整返回中提取核心数据，精简后传给 LLM
```
- 提取 Top 10 有机结果：rank, title, link, snippet
- 提取前 8 条 People Also Ask
- 提取前 10 条 Related Searches
- 提取 Knowledge Graph（如果有）
- **设计思路**：Serper 返回数据很大，直接丢给 LLM 会浪费 token 且容易混乱。先提取关键字段，给 LLM 一个干净的输入。

### 节点 5：Message a model（Gemini 分析）
```
类型：Google Gemini (v1.1)
模型：gemini-2.5-flash
作用：分析 SERP 数据，生成策略报告
```
- Prompt 要求严格 JSON 输出，包含：
  - `competitors`：竞品域名 + 策略角度
  - `title_formulas`：标题公式（从 Top 10 标题中提取模式）
  - `long_tail_keywords`：10 个长尾关键词
  - `content_outline`：H1-H2 内容大纲
  - `actions`：quick_wins + mid_term 行动清单

### 节点 6：final_text
```
类型：Set
作用：提取 LLM 返回的文本，兜底处理
```
- 优先取 `.text`，如果没有就 `JSON.stringify` 整个返回
- **这是一个标准化输出的模式**，几乎每个子工作流都有这一步

---

## 数据流

```
keyword → 标准化 → Serper API → 提取核心数据 → Gemini 分析 → 输出 final_text
```

---

## 搭建步骤

### 前置条件
- Serper.dev 账号（免费额度够测试）
- Google Gemini API Key

### Step 1：创建工作流
- 添加 Trigger，输入字段：keyword

### Step 2：关键词标准化
- 添加 Set 节点，映射 keyword → Keyword

### Step 3：调用 Serper
- 添加 HTTP Request (POST)
- 配置 URL、API Key Header、Body
- **建议**：把 API Key 放到 n8n 的 Header Auth Credential 中

### Step 4：提取核心数据
- 添加 Code 节点
- 精简 organic / PAA / related / KG

### Step 5：LLM 分析
- 添加 Google Gemini 节点
- Prompt 中注入核心数据的 JSON 字符串
- 要求严格 JSON 输出格式

### Step 6：输出标准化
- 添加 Set 节点，输出 final_text

### Step 7：测试
- pinData 输入 `{"keyword": "pet urn"}`
- 检查 Serper 返回是否正常
- 检查 Gemini 输出是否为有效 JSON

---

## 调试要点

1. **Serper 返回 401**：API Key 过期或额度用完
2. **Gemini 输出不是 JSON**：在 prompt 中强调 "Return ONLY valid JSON, no explanation"
3. **关键词为空**：检查 Main Agent 的 `$fromAI('keyword')` 是否正确传递
4. **PAA/Related 为空**：某些关键词 Google 确实不返回这些数据，属正常
