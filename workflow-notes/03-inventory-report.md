# 03 — Inventory Report（库存报告）

> 源文件：`inventory report.json`

---

## 这个工作流是什么

查询 Shopify 店铺全部商品的库存水平，筛选出低库存商品（≤5 件），用 GPT 生成补货建议报告。

**典型触发场景**：用户对 Main Agent 说"库存还够吗""什么快卖完了""需要补货吗"。

---

## 节点逐个注释

### 节点 1：When Executed by Another Workflow
```
类型：executeWorkflowTrigger
作用：被 Main Agent 调用时触发
输入模式：passthrough（直接透传，不定义具体字段）
```

### 节点 2：Code in JavaScript（输入预处理）
```
类型：Code
作用：统一输入格式，防御性处理
```
- 取第一条输入数据
- 添加 `__inputCount` 用于调试（知道有几条数据进来）
- **设计思路**：因为 passthrough 模式可能收到各种格式的输入，这里做一层兜底

### 节点 3：Get Admin Token
```
类型：HTTP Request (POST)
作用：Shopify OAuth 认证（同 Sales Report）
```
- 与 Sales Report 共享同一套凭据
- **优化建议**：可以抽成一个共用子工作流避免重复

### 节点 4：Shopify GraphQL - Products
```
类型：HTTP Request (POST)
作用：查询全部商品的库存
```
- GraphQL 查询字段：id, title, handle, status, totalInventory
- `first: 50`：获取前 50 个商品
- **局限**：超过 50 个商品需要分页（当前未实现）

### 节点 5：Low Inventory Check
```
类型：Code (JavaScript)
作用：筛选低库存商品
```
- 阈值：`threshold = 5`（库存 ≤ 5 视为低库存）
- 按库存数量升序排列（最紧急的排最前）
- 最多输出 20 条（防止数据过大）
- 输出：`{ threshold, lowCount, lowProducts }`

### 节点 6：Inventory Report（LLM）
```
类型：OpenAI (GPT-4o-mini)
作用：生成库存报告
```
- 输出内容：
  1. 低库存商品列表（bullets）
  2. 优先补货 Top 3 + 原因
  3. 行动计划（3 条建议）

---

## 数据流

```
触发 → 输入预处理 → Get Token → GraphQL 查商品 → 低库存筛选 → GPT 生成报告
```

---

## 搭建步骤

### 前置条件
- Shopify Custom App 需要 `read_products` 权限
- OpenAI API Key

### Step 1：创建工作流
- 添加 `Execute Workflow Trigger`，模式选 passthrough

### Step 2：输入预处理
- 添加 Code 节点做格式兜底

### Step 3：Shopify 认证
- 添加 HTTP Request，配置 OAuth（同 Sales Report）

### Step 4：查询商品
- 添加 HTTP Request (POST)
- GraphQL query：查询 products 的 title, handle, status, totalInventory
- Header：access_token

### Step 5：低库存筛选
- 添加 Code 节点
- 设定阈值（建议做成可配置参数）
- 筛选 + 排序

### Step 6：生成报告
- 添加 OpenAI 节点
- Prompt 中传入 threshold、lowCount、lowProducts

### Step 7：测试
- 直接执行（无需参数）
- 检查是否正确识别低库存商品

---

## 调试要点

1. **商品不全**：当前 `first: 50` 有上限，商品多时需要实现 cursor 分页
2. **所有商品都显示库存 0**：检查 Shopify 是否启用了库存追踪（Inventory tracking）
3. **阈值调整**：修改 Low Inventory Check 中的 `threshold` 变量即可
