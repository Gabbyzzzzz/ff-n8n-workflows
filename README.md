# ForeverFurEver n8n Workflows — 备份与定位文档

> 备份日期：2025-02-08
> 平台：n8n (self-hosted)
> 品牌：ForeverFurEver（宠物纪念电商）

---

## 一、文件夹定位

本文件夹是 **ForeverFurEver 品牌 n8n 自动化工作流的完整备份**，包含 1 个中枢调度 Agent + 6 个专项子工作流，共 7 个 JSON 文件。

整套系统构成了一个 **AI 驱动的电商运营助手**，通过自然语言对话界面，统一调度销售报告、库存监控、SEO 审计、SERP 竞品研究、内容策略规划和社交媒体文案生成等能力。

---

## 二、架构总览

```
用户对话（Chat Trigger）
       │
       ▼
┌─────────────────────────┐
│  ForeverFurEver Main    │  ← 中枢 AI Agent（Google Gemini）
│  Agent                  │     带对话记忆（Load/Save Memory）
└────────┬────────────────┘
         │ 根据用户意图路由到子工作流（作为 AI Tool 调用）
         │
    ┌────┼────┬────────┬──────────┬────────────┬──────────────┐
    ▼    ▼    ▼        ▼          ▼            ▼              ▼
 Sales  Inv  SERP   SEO Audit  Content     Social         Daily Ops
 Report  Report Research        Strategy    Draft          Report
```

**调度模式**：Hub-and-Spoke（星型拓扑）
**交互入口**：n8n Chat Trigger（可嵌入网页或通过 n8n UI 直接对话）

---

## 三、工作流清单与详情

### 1. ForeverFurEver Main Agent（中枢调度）

| 属性 | 值 |
|------|-----|
| 文件 | `ForeverFurEver Main Agent.json` |
| 角色 | 中枢编排 Agent，理解用户意图并路由到对应子工作流 |
| LLM | Google Gemini（通过 PaLM API） |
| 记忆 | 自定义 Code 节点实现，基于 n8n Workflow Static Data，保留最近 8000 字符对话历史 |
| 挂载工具 | sales_report, inventory_report, serp_research, seo_audit, content_strategy, social_draft, daily_ops_report |

**路由逻辑**：
- "销售/收入/订单" → Sales Report
- "库存/缺货/补货" → Inventory Report
- "Google 排名/竞品" → SERP Research
- "SEO 问题/审计" → SEO Audit
- "策略/规划" → Content Strategy
- "写帖子/文案" → Social Draft

**品牌人设**：温暖、可信赖、不激进推销，适配宠物纪念品的情感调性。

---

### 2. Sales Report（销售报告）

| 属性 | 值 |
|------|-----|
| 文件 | `Sales Report.json` |
| 输入 | `date`（单日）或 `start_date` + `end_date`（区间），支持 today/yesterday/YYYY-MM-DD |
| 数据源 | Shopify Admin GraphQL API（店铺：66pqxy-de.myshopify.com） |
| LLM | OpenAI GPT-4o-mini |
| 输出 | Markdown 格式的销售报告（摘要、关键数据、重点订单、建议行动） |

**流程**：输入标准化 → OAuth 获取 Token → 构建 GraphQL 查询 → 拉取订单 → 计算汇总（已支付/全部） → GPT 生成报告

---

### 3. inventory report（库存报告）

| 属性 | 值 |
|------|-----|
| 文件 | `inventory report.json` |
| 输入 | 无参数（直接查全量商品） |
| 数据源 | Shopify Admin GraphQL API |
| LLM | OpenAI GPT-4o-mini |
| 输出 | 低库存商品列表 + 补货优先级 + 行动计划 |

**流程**：OAuth 获取 Token → 查询全部商品（前 50 个） → 筛选库存 ≤5 的商品 → GPT 生成报告

---

### 4. SERP Research - ForeverFurEver（搜索引擎结果研究）

| 属性 | 值 |
|------|-----|
| 文件 | `SERP Research - ForeverFurEver.json` |
| 输入 | `keyword`（搜索关键词） |
| 数据源 | Serper.dev API（Google SERP 数据） |
| LLM | Google Gemini 2.5 Flash |
| 输出 | JSON 结构化报告：竞品分析、标题公式、长尾词、内容大纲、行动清单 |

**流程**：关键词标准化 → 调用 Serper API 获取 Top 10 结果 → 提取核心数据（organic, PAA, related searches） → Gemini 分析并输出策略

---

### 5. SEO Audit - ForeverFurEver（SEO 审计）

| 属性 | 值 |
|------|-----|
| 文件 | `SEO Audit - ForeverFurEver.json` |
| 输入 | `url`（目标网页，默认 https://foreverfurever.org/） |
| LLM | Google Gemini 2.5 Flash（3 次调用） |
| 输出 | 综合 Markdown 报告：技术审计 + 内容审计 + 优先级修复清单 + 7 天行动计划 |

**流程**：URL 标准化 → HTTP 抓取页面 HTML → **并行**执行技术审计 & 内容审计 → 合并结果 → Gemini 生成最终报告（P0/P1/P2 分级）

---

### 6. Content Strategy workflow（内容策略）

| 属性 | 值 |
|------|-----|
| 文件 | `Content Strategy workflow.json` |
| 输入 | `keyword`, `serp_insights`, `seo_audit`, `social_content`（可由其他工作流结果喂入） |
| LLM | Google Gemini 2.5 Flash |
| 输出 | 内容增长策略：主关键词、长尾词、页面结构（H1-H3）、超越竞品的内容角度、社交媒体主题 |

**定位**：汇聚 SERP 研究 + SEO 审计 + 社交内容的综合分析，输出完整的内容增长规划。

---

### 7. Social Draft - ForeverFurEver（社交媒体文案）

| 属性 | 值 |
|------|-----|
| 文件 | `Social Draft - ForeverFurEver.json` |
| 输入 | `topic`（主题）, `product`（产品，可选）, `tone`（语调，默认"温暖治愈"） |
| LLM | Google Gemini 2.5 Flash |
| 输出 | Instagram 内容：主文案（2-4 段）+ 6-10 个标签 + Reel/Story 钩子 |

**风格要求**：温暖、有情感但积极向上、叙事驱动（非推销型）、柔和 CTA（访问/纪念/致敬）。

---

## 四、技术栈总结

| 层面 | 技术 |
|------|------|
| 自动化平台 | n8n（self-hosted） |
| 主 LLM | Google Gemini（PaLM API） |
| 辅助 LLM | OpenAI GPT-4o-mini（用于 Shopify 数据类报告） |
| 电商数据 | Shopify Admin GraphQL API（OAuth client_credentials 认证） |
| 搜索数据 | Serper.dev（Google SERP API） |
| 记忆机制 | n8n Workflow Static Data（代码实现，8000 字符滑动窗口） |
| Agent 模式 | n8n LangChain Agent（Tool-Use，子工作流作为 Tool） |

---

## 五、数据流向

```
Shopify ──→ Sales Report    ──┐
Shopify ──→ Inventory Report ──┤
Serper  ──→ SERP Research    ──┼──→ Main Agent ──→ 用户
HTTP    ──→ SEO Audit        ──┤
(综合)  ──→ Content Strategy ──┤
(生成)  ──→ Social Draft     ──┘
```

---

## 六、注意事项

1. **凭据安全**：Sales Report 和 Inventory Report 中硬编码了 Shopify OAuth client_id/client_secret，以及 SERP Research 中硬编码了 Serper API Key。生产环境应改为 n8n Credential 管理。
2. **商品查询上限**：Inventory Report 当前仅查询前 50 个商品，商品数超过 50 时需分页。
3. **记忆容量**：对话记忆保留最近 8000 字符，长对话可能丢失早期上下文。
4. **所有子工作流状态为 active**，Main Agent 为 inactive（需手动激活）。
5. **Daily Ops Report** 在 Main Agent 中被引用（作为 Tool），但未单独导出为 JSON 文件（可能复用 Sales Report 的 workflow ID）。
