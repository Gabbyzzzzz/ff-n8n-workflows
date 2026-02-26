# 01 — ForeverFurEver Main Agent（中枢调度）

> 源文件：`ForeverFurEver Main Agent.json`

---

## 这个工作流是什么

整套系统的"大脑"。用户通过聊天发送任意自然语言问题，这个 Agent 负责：
1. 理解用户意图
2. 决定调用哪个子工作流
3. 把子工作流返回的数据整理成人话
4. 记住对话上下文

**它自己不做任何数据查询或内容生成**，一切都委托给子工作流。

---

## 节点逐个注释

### 节点 1：When chat message received
```
类型：chatTrigger
作用：对话入口，接收用户输入
```
- 这是整个系统的唯一入口
- 可嵌入网页（n8n 提供 Chat Widget），也可在 n8n 编辑器内直接测试
- 用户输入存储在 `chatInput` 字段

### 节点 2：Load Memory
```
类型：Code (JavaScript)
作用：从 n8n 全局静态数据中加载对话历史
```
- 使用 `$getWorkflowStaticData('global')` 做持久化
- thread_id 硬编码为 `'ff_self'`（单用户场景）
- 输出 `history_text`（拼接好的对话文本）供 Agent 的 system prompt 使用
- **设计思路**：不用数据库，直接利用 n8n 内置静态数据，轻量但只适合单实例

### 节点 3：AI Agent
```
类型：LangChain Agent (v3.1)
作用：核心决策引擎
```
- **prompt 模式**：define（手动定义，不用自动）
- **user message**：直接透传 chatInput
- **system message** 包含：
  - 品牌定位与语气规范（温暖、不激进）
  - 对话记忆注入（从 Load Memory 读取）
  - 6 个工具的描述 + 路由规则
  - 响应格式要求
- **关键设计**：system prompt 里写了非常详细的路由决策树，确保 Agent 不会"自己编数据"

### 节点 4：Google Gemini Chat Model
```
类型：LLM Provider
作用：为 AI Agent 提供语言模型
```
- 挂载到 AI Agent 的 `ai_languageModel` 插槽
- 使用 Google PaLM API 凭据

### 节点 5-10：6 个 Tool Workflow 节点
```
类型：toolWorkflow (v2.2)
作用：把子工作流注册为 Agent 可调用的工具
```

各工具的参数映射：

| 工具 | 参数 | 来源 |
|------|------|------|
| sales_report | date, start_date, end_date | Agent 从用户对话中提取（$fromAI） |
| inventory_report | 无参数 | 直接调用 |
| serp_research | keyword | Agent 提取关键词 |
| seo_audit | url | Agent 提取 URL |
| content_strategy | keyword, serp_insights, seo_audit, social_content | Agent 综合传入 |
| social_draft | （未在此文件中直接看到，可能通过 daily ops 关联） | — |

### 节点 11：Save Memory
```
类型：Code (JavaScript)
作用：保存本轮对话到持久化存储
```
- 拼接格式：`User: xxx\nAgent: xxx`
- 截断策略：保留最后 8000 字符（`.slice(-8000)`）
- 同时把 Agent 回复透传到输出，让 Chat UI 能显示

---

## 数据流

```
chatInput → Load Memory → AI Agent → Save Memory → 回复显示
                            ↑↓
                    6 个子工作流 (as Tools)
```

---

## 搭建步骤

### 前置条件
- 6 个子工作流已搭建并激活
- Google Gemini API 凭据已配置

### Step 1：创建工作流
- 新建空白工作流，命名为 "ForeverFurEver Main Agent"

### Step 2：添加 Chat Trigger
- 添加 `Chat Trigger` 节点，保持默认配置

### Step 3：添加 Load Memory 代码节点
- 添加 Code 节点
- 粘贴 Load Memory 代码
- 连接：Chat Trigger → Load Memory

### Step 4：添加 AI Agent
- 添加 `AI Agent` 节点（LangChain 类型）
- Prompt Type 设为 `define`
- User Message：`={{ $('When chat message received').item.json.chatInput }}`
- System Message：粘贴完整的 system prompt（包含品牌信息 + 工具描述 + 路由规则）
- 连接：Load Memory → AI Agent

### Step 5：挂载 LLM
- 添加 Google Gemini Chat Model 节点
- 配置 API 凭据
- 连接到 AI Agent 的 `ai_languageModel` 插槽

### Step 6：挂载 6 个 Tool Workflow
- 为每个子工作流添加一个 `Call n8n Workflow Tool` 节点
- 选择对应的子工作流
- 配置参数映射（哪些字段让 AI 自动填充用 `$fromAI()`）
- 全部连接到 AI Agent 的 `ai_tool` 插槽

### Step 7：添加 Save Memory
- 添加 Code 节点，粘贴 Save Memory 代码
- 连接：AI Agent → Save Memory

### Step 8：测试
- 点击 "Chat" 按钮
- 输入 "今天的销售怎么样？" → 应该调用 Sales Report
- 输入 "库存还够吗？" → 应该调用 Inventory Report
- 输入 "帮我写一条 Instagram 帖子" → 应该调用 Social Draft

---

## 调试要点

1. **Agent 不调用工具，自己编数据**：检查 system prompt 中工具描述是否足够明确
2. **记忆丢失**：检查 Load Memory / Save Memory 中的 thread_id 是否一致
3. **子工作流报错**：先在子工作流中用 pinData 单独测试
4. **Tool 参数为空**：检查 `$fromAI()` 的字段名是否与子工作流的输入一致
