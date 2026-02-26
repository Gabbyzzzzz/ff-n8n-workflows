# 06 — Content Strategy（内容增长策略）

> 源文件：`Content Strategy workflow.json`

---

## 这个工作流是什么

汇聚 SERP 研究、SEO 审计、社交内容等多维数据，用 AI 生成一份完整的内容增长策略。

**典型触发场景**：用户说"帮我制定内容策略""我该写什么内容来提高排名"。

**定位**：这是整套系统中最"高级"的工作流——它不直接获取数据，而是**综合其他工作流的产出**来做战略规划。

---

## 节点逐个注释

### 节点 1：When Executed by Another Workflow
```
类型：executeWorkflowTrigger
输入参数：keyword, serp_insights, seo_audit, social_content（均为字符串）
```
- 这些输入通常由 Main Agent 在调用 SERP/SEO/Social 之后，把结果作为参数传入
- 也可以由用户直接提供关键词，其他字段留空

### 节点 2：Message a model（Gemini 策略生成）
```
类型：Google Gemini (gemini-2.5-flash)
作用：根据多维输入生成内容策略
```
- **角色设定**：ForeverFurEver 的增长策略师
- **输入注入**：将 keyword, serp_insights, seo_audit, social_content 全部嵌入 prompt
- **输出要求**：
  1. 主 SEO 关键词聚焦
  2. 副关键词 & 长尾词
  3. 推荐页面结构（H1-H3）
  4. 超越竞品的内容角度
  5. 配合 SEO 的社交内容主题

### 节点 3：Edit Fields
```
类型：Set
作用：标准化输出为 final_text
```
- 取 `text` 字段，兜底 `JSON.stringify`

---

## 数据流

```
(keyword + serp_insights + seo_audit + social_content) → Gemini → final_text
```

这是所有子工作流中**最简单**的一个：3 个节点，一条直线。

---

## 搭建步骤

### 前置条件
- Google Gemini API Key

### Step 1：创建工作流
- 添加 Trigger，输入 4 个字段

### Step 2：添加 Gemini 节点
- 配置 prompt，注入 4 个输入字段
- 角色：growth strategist for ecommerce brand

### Step 3：输出标准化
- Set 节点，输出 final_text

### Step 4：测试
- pinData 提供 keyword（如 "pet memorial"）
- 其他字段可以给空字符串或之前 SERP/SEO 的真实输出

---

## 设计思路与扩展建议

**为什么做成独立工作流而不是在 Main Agent prompt 里直接让 Gemini 生成？**
- 分离关注点：Agent 负责路由，子工作流负责执行
- 可以独立调用和测试
- 未来可以增加更复杂的逻辑（如先调 SERP → 再调 SEO → 最后调 Content Strategy 的链式调用）

**扩展方向**：
- 可以增加一个节点：先判断 serp_insights/seo_audit 是否为空，如果空则自动调用对应的子工作流补充数据
- 可以增加输出到 Google Docs 或 Notion 的步骤

---

## 调试要点

1. **输出内容太泛**：确保传入了具体的 serp_insights 和 seo_audit 数据，而不是空字符串
2. **Agent 不传参数**：检查 Main Agent 的 Content Strategy tool 配置中 `$fromAI()` 字段是否匹配
