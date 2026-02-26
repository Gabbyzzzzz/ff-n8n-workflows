# 07 — Social Draft（社交媒体文案）

> 源文件：`Social Draft - ForeverFurEver.json`

---

## 这个工作流是什么

根据给定的主题、产品和语调，生成符合 ForeverFurEver 品牌调性的 Instagram 内容（文案 + 标签 + Reel/Story 钩子）。

**典型触发场景**：用户说"帮我写一条 Instagram 帖子""写一个关于宠物骨灰盒的内容""帮我出几个社媒文案"。

---

## 节点逐个注释

### 节点 1：When Executed by Another Workflow
```
类型：executeWorkflowTrigger
输入参数：topic, product, tone（均为字符串）
```
- 测试用 pinData：
  ```json
  {
    "topic": "honoring a pet who passed away",
    "product": "custom engraved urn necklace",
    "tone": null
  }
  ```

### 节点 2：Normalize Input
```
类型：Set
作用：填充默认值
```
- `topic` 默认：`"a comforting post about honoring a beloved pet"`
- `tone` 默认：`"warm and comforting"`
- `product` 默认：空字符串
- **设计思路**：用户可能只说"写个帖子"不给具体参数，默认值保证工作流不报错且产出合理内容

### 节点 3：Message a model（Gemini 文案生成）
```
类型：Google Gemini (gemini-2.5-flash)
作用：生成 Instagram 内容
```
**Prompt 核心规则**：
- 角色：ForeverFurEver 的社媒营销人员
- **风格要求**：
  - 温暖（Warm）
  - 有情感但积极向上（Emotional but uplifting）
  - 叙事驱动（Story-driven, not salesy）
  - 柔和 CTA（visit / remember / honor）
- **输出要求**：
  1. 主文案（2-4 段短段落）
  2. 6-10 个相关标签
  3. 可选 Reel/Story 钩子句
- **禁止事项**：
  - 不能硬推销
  - 不能提折扣（除非明确提供了折扣信息）
- 返回格式：Markdown

---

## 数据流

```
(topic + product + tone) → Normalize → Gemini → Instagram 内容
```

同样是 3 个节点的简洁工作流。

---

## 搭建步骤

### 前置条件
- Google Gemini API Key

### Step 1：创建工作流
- 添加 Trigger，输入 3 个字段：topic, product, tone

### Step 2：输入标准化
- Set 节点，为每个字段设置合理默认值

### Step 3：文案生成
- Google Gemini 节点
- Prompt 中注入 topic, product, tone
- 明确品牌调性和输出格式要求

### Step 4：测试
- 输入 `{"topic": "new product launch", "product": "crystal paw print", "tone": "excited but gentle"}`
- 检查输出是否符合品牌调性
- 检查是否包含文案 + 标签 + 钩子

---

## 品牌调性解读

ForeverFurEver 做的是宠物纪念品（骨灰盒、纪念项链等），这个品类非常特殊：

- 客户正在经历宠物离世的悲伤
- 任何"推销感"都会让人反感
- 内容应该是**陪伴和共鸣**，而不是"快来买"
- CTA 应该是"记住它""honor their memory"，而不是"立即购买"

所以 Prompt 中反复强调 warm / not salesy / gentle CTA，这是这个工作流最重要的设计决策。

---

## 调试要点

1. **文案太推销化**：加强 prompt 中的 "not salesy" 约束，或加入 few-shot 示例
2. **标签不相关**：在 prompt 中列出一些品牌固定标签（如 #ForeverFurEver #PetMemorial）
3. **没有输出 final_text**：这个工作流当前没有 final_text 输出节点，Main Agent 直接从 Gemini 节点的返回中读取。如果 Main Agent 取不到数据，可以加一个 Set 节点统一输出字段名
