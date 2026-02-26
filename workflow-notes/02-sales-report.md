# 02 — Sales Report（销售报告）

> 源文件：`Sales Report.json`

---

## 这个工作流是什么

从 Shopify 拉取指定日期范围内的订单数据，计算销售汇总，然后用 GPT 生成一份可读的销售报告。

**典型触发场景**：用户对 Main Agent 说"今天卖了多少""上周的销售报告""昨天的业绩"。

---

## 节点逐个注释

### 节点 1：When Executed by Another Workflow
```
类型：executeWorkflowTrigger
作用：被 Main Agent 的 toolWorkflow 调用时触发
输入参数：date, start_date, end_date（均为字符串）
```

### 节点 2：Normalize Input
```
类型：Code (JavaScript)
作用：将用户输入标准化为 start_date + end_date + end_exclusive
```
**逻辑详解**：
- 支持的输入格式：`today`、`yesterday`、`YYYY-MM-DD`、`YYYY/MM/DD`
- 如果只传了 `date`，当作单日查询（start = end = date）
- `end_exclusive` = end_date + 1 天（用于 Shopify 的 `created_at:<` 查询，避免边界问题）
- 校验 start_date ≤ end_date，否则抛错

**设计思路**：把日期解析逻辑集中在一个节点，后续节点只用标准化后的字段，避免到处写解析代码。

### 节点 3：Get Admin Token
```
类型：HTTP Request (POST)
作用：通过 OAuth client_credentials 获取 Shopify Admin API 的 access_token
```
- URL：`https://66pqxy-de.myshopify.com/admin/oauth/access_token`
- Body（form-urlencoded）：grant_type, client_id, client_secret
- **注意**：client_id 和 client_secret 硬编码在节点中，生产环境应迁移到 n8n Credential

### 节点 4：Build Shopify query (code)
```
类型：Code (JavaScript)
作用：构造 Shopify Orders 的查询字符串
```
- 输出格式：`created_at:>=2025-02-08 created_at:<2025-02-09`
- 使用 end_exclusive 避免 `00:00:00Z` 被 Shopify 错误解析的边界问题

### 节点 5：Shopify GraphQL - Orders
```
类型：HTTP Request (POST)
作用：调用 Shopify Admin GraphQL API 查询订单
```
- GraphQL 查询获取：订单名、创建时间、支付状态、履约状态、金额、商品明细
- `first: 50, reverse: true`：获取最新的 50 个订单
- Header 中使用上一步获取的 access_token

### 节点 6：Compute Sales Summary
```
类型：Code (JavaScript)
作用：遍历订单数据，计算汇总指标
```
- **两组指标**：
  - `paid_orders` / `paid_revenue`：仅 `PAID` 状态的订单（作为主要销售数字）
  - `all_orders` / `all_revenue`：全部订单（含未支付、退款等）
- 输出 sample（前 20 条订单的摘要）供 LLM 在报告中引用

### 节点 7：Sales Report（LLM）
```
类型：OpenAI (GPT-4o-mini)
作用：根据汇总数据生成人类可读的销售报告
```
- System prompt：`You are an e-commerce operations analyst`
- 输出格式：Markdown，包含 Summary / Key Numbers / Notable Orders / Next Actions
- 根据日期跨度自动标记 "Daily" 或 "Range" 报告

---

## 数据流

```
输入(date) → Normalize → Get Token → Build Query → GraphQL → Compute Summary → GPT Report
```

---

## 搭建步骤

### 前置条件
- Shopify 店铺已创建 Custom App，获取 client_id 和 client_secret
- Custom App 需要 `read_orders` 权限
- OpenAI API Key 已配置

### Step 1：创建工作流
- 添加 `Execute Workflow Trigger`，配置 3 个输入字段：date, start_date, end_date

### Step 2：日期标准化
- 添加 Code 节点，粘贴 Normalize Input 代码
- 连接 Trigger → Normalize

### Step 3：Shopify 认证
- 添加 HTTP Request 节点 (POST)
- URL：你的 Shopify 店铺 admin/oauth/access_token
- Body：grant_type=client_credentials + client_id + client_secret
- 连接 Normalize → Get Token

### Step 4：构建查询
- 添加 Code 节点，使用 start_date 和 end_exclusive 构造查询字符串
- 连接 Get Token → Build Query

### Step 5：GraphQL 请求
- 添加 HTTP Request 节点 (POST)
- URL：`https://{store}.myshopify.com/admin/api/2025-10/graphql.json`
- Header：X-Shopify-Access-Token
- Body：GraphQL query + variables
- 连接 Build Query → GraphQL

### Step 6：计算汇总
- 添加 Code 节点，遍历订单计算 paid/all 两组指标
- 连接 GraphQL → Compute

### Step 7：生成报告
- 添加 OpenAI 节点，配置 system + user prompt
- 连接 Compute → Report

### Step 8：测试
- 用 pinData 固定输入 `{"date": "today"}`
- 执行工作流，检查每个节点的输出

---

## 调试要点

1. **Token 获取失败**：检查 client_id/secret 是否正确，Custom App 是否已安装
2. **GraphQL 返回空**：检查日期范围是否有订单，查询字符串格式是否正确
3. **金额为 0**：检查 `totalPriceSet.shopMoney.amount` 的路径是否匹配 Shopify API 版本
4. **报告缺少订单详情**：确保 sample 数据正确传入 GPT prompt
