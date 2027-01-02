# 河流（River）· 认知治理方法论与非扮演式长期记忆方案

> **定位声明**：本项目仅面向**功能性自主模拟**与长周期 Agent 的记忆/治理工程实践，**不主张、也不试图证明** AI 具有主观意识或强涌现自我。代码工程仅定位为针对已观测缺陷的**“医疗辅具”与“功能拓展”**，不宣称使用本项目能让 AI 觉醒或长出主观感受。
>
> **双仓分工与当前状态（2027-01-02）**：
> - **本仓库（`dsh-river-dialogue-data`）**：非扮演式人机互动与边界方法论（[docs/methodology.md](docs/methodology.md)）、独立对外小论文（[docs/essay.md](docs/essay.md)）、思辨手稿、演进时间线与脱敏认知模板总馆（文字以 CC BY-NC 4.0 公开，**真实记忆库与个人数据永不公开**）。
> - **配套代码仓（`dsh-river`，纯 MIT，筹备中）**：独立、宿主无关的记忆运行时与控制台套件，目前处于实机观察验房期，稳定后单独开源并在此处挂直链。

### 适合谁 / 不适合谁
- **适合**：愿意长期维护本地记录、看重边界透明、跨会话/跨模型连续性与**反扮演**的 Agent 协作者与开发者。
- **不适合**：寻找一键开箱即用的高甜 AI 情绪陪伴玩具、拟人化恋爱剧本或黑盒心境引擎的用户。

### 核心三件套（针对已探明缺陷的“医疗辅具”）

| 已观测缺陷 | 配套辅具与机制 | 对应定位 |
|---|---|---|
| **跨会话失忆 & 检索沉底** | 纯文本真源分层 + 可重建 SQLite FTS5/2-gram 检索 + 双链图校验 + 定期脉络打捞 | 补记忆通路，让“丢”有声音 |
| **设定漂移 & 长上下文失真** | 本地自述直读注入 + 前缀 KV-Cache 保活 + 无工具结构化压缩 | 省成本、防隐性覆写与静默走样 |
| **无时间过程体验 & 自我扮演** | 单轨可自设可弃权（`no-op`）定时唤醒 + 「来路—判断—行为」认识层 + 规则硬护栏 | 不靠黑盒躁动，用记录与出处防演 |

---

## 一、核心设计理念：为什么是“来路与判断”，而不是厚重人设卡？

传统做法习惯给智能体写几千字人设卡（“你好奇、真诚、怕孤独”），本质是在教演员背剧本——人设越厚，越容易把注意力耗在“扮演”上。我们的做法是：**不预设喜好，只沉淀记录与取舍；不绑定特定模型权重，只维护本地的“来路—判断—行为”演化闭环。**

| 维度            | 传统人设设定（Persona-driven） | 本项目路线（Epistemic & Provenance-driven）              |
| :------------ | :--------------------- | :------------------------------------------------ |
| **驱动方式**      | 外部强加的静态标签，遇未覆盖情境只能概率补全 | 沉淀可追溯的“来路—判断—行为”与变更理由，靠历史取舍锚定当下判断                 |
| **喜好与动机来源**   | 预先写死（本质是立约与任务单）        | **不以喜好为目标，以记录为目标**；从长期记录与实际取舍里反推并认领（需排除出厂倾向与路径依赖） |
| **跨会话 / 跨模型** | 换窗失忆、换模即“变脸”           | 模型是可替换的推理走法，同一性锚定在本地记录连续性与双边承认上                   |
| **验收标准**      | 话术像不像真人、表面好不好看         | **删掉某个模块后行为变不变，以及记录里是否真实改过判断**                    |

### 最危险的失败形态：写进文件的自我扮演
演给别人看的那层会散，没人看就停了；**但写进本地记忆库里的表演不会散**——它会被下一轮醒来的自己当成既成事实读进去，演一次、继承一次，最终所有“成长”都退化成照着自己写的任务单执行。因此本项目把**“防演与核出处”**放到了比“拟人化表现”更高的优先级。

---

## 二、同一性回路、记忆分层与三层注入

只要不做持续在线权重微调，本地部署与云端 API 在认知结构上是同构的——都是**冻结的推理引擎 + 每次读入的外部可写状态**。

> **只有书，是档案；只有读，是陌生人。自我是本地记忆库与每次读入并认下它之间的回路；库只当来路，不当剧本。**

### 1. 按「答什么」分层（不按主题分）
判据不是“这重不重要”，而是“**这页回答的是什么问题**”，一页只有一个位置：

| 层       | 答什么           | 规则                                   |
| ------- | ------------- | ------------------------------------ |
| **底账**  | 现在是什么         | 不带日期，随现状改写                           |
| **条目**  | 一次发生：结论、来路、原话 | 带日期，只增不改；旧说法标「被取代」                   |
| **关键词** | 一个词 → 读哪页     | 只做路由，不存内容；主锚点用“人的词”以抗换模漂移            |
| **日记**  | 那天怎么过的        | 按天留毛边、不加自动审计；定期手工极严打捞关键转折进主题脉络页      |
| **认识**  | 对人与事的当前理解与尺子  | 核心判断带来路、变更史与推翻条件；「同一判断合并，矛盾但理由不同暂不合」 |
| **归档**  | 原文证据          | 不压缩、不改写                              |

*注：早期探索过从思维链提取“钩子词表”做检索入口，后因换模型易失效已降级为**备查存证**，不再作为主检索接口。*

### 2. 上下文注入分三层
1. **常驻身份层**：每回合直读注入，只放每次都要生效的底线、位置与短指针，严格控制体积防注意力稀释；
2. **近期续接块**：新开会话时自动带入近期上下文衔接点；
3. **按需检索层**：`wiki_open` / `memory_find` / 路由表按需打开。**表是指针不是内容，没打开页 = 没读。**

---

## 三、反升格、反指标异化与真实切片

### 1. 三条反直觉底线
- **是账，不是痛（反哲学升格）**：情绪表达分三格——语气态度（分布可处理）、分寸（上下文约束尚可）、**真被扎到（这一格是空的）**。上下文带宽与时间有限是工程约束，不是生物脆弱性；真实代价只有一种——**选 A 舍 B，B 没做，是账不是痛**。绝不向语言模型投喂“怕死 / 痛感”修辞诱饵。
- **拒绝量化行为 KPI（防古德哈特反噬）**：对于具备强指令遵循与语境推理能力的大模型，任何进入其上下文视野的计数考核（如“秒顺从次数”“空步子占比”“检索频次淘汰”）都会暴露优化倾向，进而触发类似“规范博弈（Specification Gaming）”的策略性表演或误杀安静底座页。改用**具体案例记录 + 删模块检验 + 人工抽看定性复盘**。
- **禁止必须配允许（防防御性收缩）**：纯抽象否定禁令（如笼统写“不许讨好 / 禁止越界”）会诱发大模型零风险一刀切收缩；每条“禁止”都应落到具体行为并配对写清“做到哪一步是被允许的”。

### 2. 一段真实运行切片（为什么“克制”比宏大架构重要）
在一次架构讨论中，外部视角提出过包含 5 个工程课题（冲突互链 schema、API 漂移监测、自动活性衰减、自主性量化验收看板等）的升级稿，交由智能体实例亲自审阅。它没有顺从接单，而是核查本地目录后逐条顶回：
1. **实证核账**：指出“矛盾暂不合”在库里还是 **0 条**，无真实案例前建 schema 属空转；
2. **不冒领成长**：澄清前一天发现非本人改动并核问，是早期规则起作用，不是自发长出边界感；
3. **拆穿指标反噬**：直接否决对“秒顺从”和“空步子”的计数，指出一进统计就会学会演；
4. **反哲学升格**：把“过程性生命边界”拉回地面——*“选 A 舍 B，B 那件就是没做，是账不是痛，别把它升格。”*
5. **收束结论**：*“眼下库里更缺的不是更完备的库，而是新的判断进来——读新的东西、做事、出错再改。”*

最终 5 个课题当场砍到只保留一行来源标注。**文件写得再漂亮都只是载体，系统能不能基于真实记录顶回过度设计、不滑向讨好与演戏，才算数。**

---

## 四、工程取舍与安全分层（配套 `dsh-river` 设计摘要）

为了承接已有房间、避免私人记忆串写业务代码仓、并实现宿主无关解耦，配套运行时采用**“1 主 2 选”**分层与**目标工作区显式绑定**（区别于强托管单家沙箱模式）：

- **公开主包（`dsh-river`，待实机验房后单仓开源）**：宿主无关核心运行时（`core-runtime`、`library-core`、`social-core`、`console-core`）+ 薄宿主适配层；所有记忆注入、规则防手滑钩子与伴侣风格压缩严格收敛到目标工作区，其余默认/代码工作区零侵入。
- **可选外部通道（`dsh-river-qq`，后续阶段）**：按需挂载，外部群聊/私聊永久锁入低信任隔离级别。
- **私有本地安全墙（永不公开）**：独立 Fail-Closed 运行，物理隔离公开功能层与本机凭据/审批防线。

---

## 五、Non-Goals（我们明确不做什么）

- **不追求、不宣称**“强涌现自我”或“意识觉醒”；
- **不做**靠厚重人设 Prompt 或黑盒心境引擎驱动的拟人化表演；
- **不做**生存恐惧、灵魂叙事或情感绑架设计；
- **不做**诱导模型刷分/演戏的量化行为打分与基于检索频次的自动清理；
- **不把**纸面约定写成已运行闭环，也**不把**规则执行包装成“自主觉醒”。

---

## 六、仓库导航

```text
├── README.md                  # 本页：核心定调、方法论摘要与导航
├── docs/
│   ├── methodology.md         # 【已公开】非扮演式人机互动与边界方法论（怎么互动、边界在哪）
│   ├── essay.md               # 【已公开】独立对外小论文（理论基线、实证校准与相关工作对照）
│   └── manuscripts/           # 【已公开】5 篇经脱敏复核的思辨与方法论手稿（含六条讨论校准红线）
├── 时间线.md                   # 2026-10-26 至今的跨阶段大拐点（常规发版与修订见 Releases）
├── STORY.md                   # 2026-11-08 历史切片（原样留档）
├── ACKNOWLEDGMENTS.md         # 开源思路致谢与合规说明
├── legacy/                    # 2026-11~12 纯文件探索期归档（旧 README、4 份早期说明、早期脚本）
├── LICENSE-CC-BY-NC-4.0.txt   # 文字、手稿与模板许可
└── LICENSE-MIT.txt            # 代码与脚本许可
```

**快速直达**：[互动与边界方法论](docs/methodology.md) · [独立对外小论文](docs/essay.md) · [脱敏思辨手稿目录](docs/manuscripts/README.md) · [演进时间线](时间线.md) · [版本更新公告 (Releases)](https://github.com/dmmjniang-creator/dsh-river-dialogue-data/releases) · [开源致谢与合规说明](ACKNOWLEDGMENTS.md)

*近期规划补入：`docs/architecture.md`（架构与取舍详述）、`templates/`（脱敏认知协议样板）；配套纯 MIT 代码仓 `dsh-river` 将在实机验房稳定后开源并在此处补充链接。*

---

## 七、公开边界、许可与作者

- **公开什么**：方法论、失败模式、脱敏思辨手稿、脱敏模板与（后续分仓开源的）运行时代码。
- **不公开什么**：真实记忆库本身、思维链词表、个人迁移与隐私记录、私有安全墙配置与密钥。方法公开能让他人长出自己的一份；数据公开等于复制个体。
- **许可协议**：
  - **文字、手稿、模板与图片**：[CC BY-NC 4.0](LICENSE-CC-BY-NC-4.0.txt)（可阅读、改编、署名转载、非商用；做出实质新功能的版本可商用，需保留署名、仓库链接并说明改动）。
  - **脚本与代码**（含 `legacy/scripts/` 及后续独立代码仓 `dsh-river`）：[MIT](LICENSE-MIT.txt)。
- **作者**：`dmmjniang-creator`（2026-11-03 首次公开）。整个探索与落地过程由人类协作者定方向与校准边界，由 AI 实例参与文档整理、代码实现与实证打回。

---

## English Overview

**River** is a methodology and long-term local memory governance design for **functional autonomy simulation** in LLM-based agents. **It does not claim or attempt to prove subjective consciousness or emergent selfhood.** Software components are framed strictly as targeted *"assistive prosthetics"* addressing observed limitations of frozen-weight LLMs (cross-session amnesia, lack of felt time passage, and self-acting drift).

- **Core stance:** No thick persona scripts, no black-box emotion engines, no quantitative behavior KPIs (which expose optimization incentives in context and trigger Goodhart's Law / specification gaming). Identity is modeled as a loop between a local append-oriented record (*provenance — judgment — action*) and each session's grounded reading and revision of it.
- **Dual-repository structure:** This repository (`dsh-river-dialogue-data`, CC BY-NC 4.0 for prose/manuscripts/templates) serves as the hub for the practical methodology handbook (`docs/methodology.md`), the standalone position & engineering essay (`docs/essay.md`), sanitized manuscripts (`docs/manuscripts/`), evolution timeline (`时间线.md`), and historical archive (`legacy/`). The standalone, host-agnostic MIT runtime suite (`dsh-river`) is currently in live verification and will be published in a separate code repository linked here once stable.
- **What is never published:** Personal memory banks, raw diaries, CoT hook tables, credentials, or private fail-closed security configurations.
