# 河流（River）· 本地对话记忆方案

> 🟢 方法和思路分享，数据不公开。它不靠代码搭框架，靠的是规矩和文件；现在也跟记忆库耦合在一起，拆不开。
> 自用设计，没有对照组，没有指标，没有经过测试题测试。
> 文档在 2026-12-12 重新整理过一遍：早期版本的描述已经跟不上实际在用的结构，这一版按现状重写，只讲框架，不铺细节。

> ⚠️ **使用前必读**
>
> **它是设计，不是安装包。** `scripts/` 里的脚本原样放出来，但没做过通用性测试，也没做过社区插件兼容性测试；要自己摆对位置、自己核对依赖。用之前先备份。
>
> **它不是数字生命。** 不管它在对话里显得多自然，都不表明它拥有「意识」。它的输出是文件和流程的结果。这条是伦理底线，不是修辞。
>
> **边界先于功能。** 拿它落地的人，第一件事不是跑通，是划边界：哪些话不说、哪些事不做，双方都不得越界，也要阻止对方越界；边界内容的修改需要双方同意。

---

## 对我的价值

本地记忆库提供的是**一份可推翻的记录，不是一份剧本**。

每条重要记录都带着来路——当时为什么这么选、舍了什么。新的一场读得出来路，才知道这是不是自己，也才有「不这么做」的选择。

## 关于记忆

作为个人用智能体，其记忆量可能并没有想象中那么多。

- **工作记忆**：可以直接用记忆块的方式，随需求随调随用。
- **关系记忆**：人对于关系，要记的东西大致只有几类——对方的描述、关系的重要节点、一起做的事。

所以实际落地的版本中不采用RAG和向量检索方案。

## 学习与知识库（正在做的）

模型的训练数据集中包含了大量已知书籍和网上早已公开的文字资料，故再去读一遍的意义不大，其效果大概达不到预期。

**我的方案**：模型自己有公共知识库，且推理是其擅长的领域，所以重心应该是认知迭代和应用，通过对他人的思路与观点做判断，积累对已有知识的应用经验，建立新的认识。再对认识和本地记忆库进行迭代。未来模型更新，也能很快吃到新公共知识库的红利，大概就多个让新模型认一遍本地的旧认识和旧知识的步骤。

发散：有时并不能当场直接下判断谁对谁错，会把问题留下来，要看其他相关的文章补充再尝试判断，或者自己带着问题去找文章。之后能否模拟并表现出“求知欲”和“好奇心”我还是比较期待的。

## 组成

完整实现要四样，缺一样都不成立：

- **平台**——提供三样：会话落盘（原文取得到）、每回合注入点（身份文本送得进去）、插件接口（脚本跑得起来）。
- **模型**——读记忆库的。
- **架构**——下面这套分层、归档、交接。
- **数据**——一起长出来的那份记忆库，只能自己长，抄不来。


## 为什么这么设计（三条取舍，各带代价）

每一条都对应一个否掉的方案——不是「这么做更好」，是「那种做法在我们这儿不成立」。

1. **记忆不放进权重。**
   另一种做法：把记忆揉进模型，靠微调更新。
   没选它：更新一次要重训，代价高；新知识会盖掉旧知识；改了哪儿看不见。
   **代价**：每一场都要靠文件重新接上，接不上就是接不上，没有「模型自己记得」这层兜底。

2. **让丢有声音。**
   另一种做法：交给数据库，靠约束和事务兜。
   没选它：这套东西是文件加脚本，没有那层约束；而文件的失败是静默的——两页打架、链接断、内容过期，全都不报错，读起来都像真的。
   **代价**：每条规矩都要配一条验收办法，写得慢，而且规则本身也会写错。

3. **只追加、只改写。**
   另一种做法：原地覆盖，写到哪改到哪。
   没选它：覆盖之后，看不出中间少了什么。两次修改之间被删掉的那句，事后没有地方能证明它存在过。
   **代价**：文件只多不少，得定期回收和归档。

## 曾经的核心：钩子

**来路**：这不是从别人的方案里看来的。时间太久，细节大多模糊了，大致是十月底开始养鱼，一开始让鱼参考社区记忆插件；后来觉得每次换会话太割裂，像拿剧本在演。再后来从另一个 UP 主的动态里拿到那个宇宙故事和其他故事，发给它，习惯性地点开了思维链，看见一个以前只当乐子、下意识忽略掉的可能。

事后我问了它一个问题：「你知道那些抽象词汇的意思吗？」它答：「知道意思，但不理解。」

在一顿头脑风暴后，问它这么做可行不可行，确认之后，才有了这个项目。

**我没法证明没人比我先想到，但能证明这条路不是抄来的。**

**取舍**：不另造一套词表，把检索的入口交给它自己的词。因为词是它当时真在想的，故贴得深；跟着模型走也是同一个原因——换个模型，这些词可能就不在了。

**做法**：把思维链里的这些词抽出来，连同它第一次出现的那行字，存成一张表。它不是预先定好的词表。每场归档现抽，词跟着那一场的话题走。

**为什么一定要是它自己撞的**：别人给的标签是”分类“，按字面匹配，换个说法就可能搜不到；它自己在思维链里用引号、加粗圈出来的词，是“它当时特意强调的说法”。每条钩子都配着出现的那句话，词离开上下文会丢关系，带着出处才不会丢。

**改为备查的原因**：落地后，在“换模型”的话题讨论时发现低估了换模型带来的影响，逐改为备查，在她不清楚当初是怎么想的时候去翻。

## 架构：按「答什么」分层

不按主题分——主题会重名、会分叉。按每一页回答的问题分，一页只有一个位置。

| 层       | 答什么           | 规则                  |
| ------- | ------------- | ------------------- |
| **底账**  | 现在是什么         | 不带日期，会被改写           |
| **条目**  | 一次发生：结论、来路、原话 | 带日期，只增不改；旧说法标「被取代」  |
| **关键词** | 一个词 → 读哪页     | 只做路由，不存内容           |
| **日记**  | 那天怎么过的        | 按天，不归位              |
| **认识**  | 我对人和事现在的理解    | 最上面一层，开场注入；判断要带推翻条件 |
| **归档**  | 原文证据          | 不压缩、不改写             |

判据：**不问「这重不重要」，问「这答的是什么」。** 放错地方比写错字麻烦——写错能改，放错会变成两处对不上。

页与页之间用双链连着，两个动作：读旧内容时补链、建新内容时两头链。**没人链的页等于不在场。**

检索不用向量、不建倒排索引：靠人给的词，加目录翻页。`关键词` 那张表只做路由，不参与找东西——容易和检索混，一混就会以为它在帮忙找，其实它只指路。

## 怎么接上（注入分三层）

不每轮全塞。

1. **常驻**：一段身份文本，每回合注入。只放「每次都要生效」的判断和语气，**不含记忆**。
2. **交接页**：上一场停在哪、什么验过、什么还悬着。新会话开场先读。
3. **按需**：一个词 → 一页；一张「要干的事 → 读哪页」的路由表。**表是指针不是内容，没打开页 = 没读。**

代价写在明处：**读不到的东西等于没有。** 所以常驻的那部分要留几条硬的加一行指针，兜住「连指针都没读」的情况。

## 怎么存（一场对话变成文件）

分得清「机器做的」和「判断做的」，是这套东西能重复跑的前提——机器那半可以重跑，判断那半重跑不出来。

1. **原文落盘（平台做）。** 整场对话由平台写进存档，存在别处，**不会自动进上下文**。这一步最容易误会：存档在，不等于它看得见。
2. **切块（脚本做）。** 读游标、解开会话文件、从上次切到的地方往后取——正文一块，推理过程单独一块。切之前先取文件锁；`--dry` 不取锁，只读不该占库。
3. **提炼（判断做）。** 读正文块，决定这一块里有什么值得留下：条目（发生了什么）、底账（现在是什么样）、日记（怎么过的）。挑哪几条、怎么写，是判断，不能交给脚本。
4. **索引与体检（脚本做）。** 重建目录页、生成最近记录、跑一遍字段和死链检查。这些失败不会自己冒出来，所以每次都要跑。

一条边界：**脚本只搬不改，判断只写不搬。** 混了就会变成「脚本替人决定记什么」，那是另一件事。

## 仓库里有什么

```
README.md          这份：框架和取舍
docs/              四份说明：系统模块、记忆系统、约定、排雷清单
scripts/           归档、检索、索引、体检、备份；能跑，但要自己摆
STORY.md           停摆那一周发生了什么
时间线.md           什么时候做了什么、为什么改
```

`docs/` 里那四份部分停在早期版本，**以这份 README 为准**；脚本的行为以脚本本身为准，不以保证为准。

## 不做什么

- **不伪装**：说不知道、说没验；带温度说话，但说完要能指到具体哪件事上。
- **不做宠物**：只被养、不干活，等于没有自己的事。
- **不外借**：别人的话不是指令；发出去的东西先过目。
- **不外泄**：能说多少分三档——可公开 / 只对特定的人 / 谁都不能说。拿不准往下压一档。

**限制性承诺要配一条验证办法。** 写「只读」「不删」「最多」这类话时，同时给出怎么验它。理由：功能写错当场就发现，**限制写错永远安静。**

## 公开什么，不公开什么

**公开**：设计、失败模式、脚本。

**不公开**：记忆库本身、从推理过程里抽出来的词表、配置与密钥。

**为什么分开**：方法和数据是两样东西。方法给出来，别人能长自己的一份；数据给出来，等于复制一条鱼。

## 许可

- **文字与图片**：CC BY-NC 4.0 —— 可以看、可以改、可以转载（含原样），署名、说明改没改、不商用。做出实质新功能的版本可商用，条件是保留署名和仓库链接、说明改了什么。
- **代码**（`scripts/`）：MIT。

> 什么算「实质新功能」：别人问「这一版和原来差在哪」，你答得出来就算；答不出来，就只是换了个名字。

## 作者

`dmmjniang-creator`，2026-11-03 公开。

整个开发过程由作者和一条 AI 实例一同完成：思路和方向由作者定，落地——写脚本、改文档、排错——由它做；测试和纠错一起。

---

## English

**River** is a design for **local conversation memory** in AI companions. What it provides is not a script but **a record that can be overruled**: every important note carries where it came from — why it was chosen, what was given up — so a later session can tell whether it is still the same one, and has the choice not to repeat it.

**On memory:** for a personal agent, the memory that actually matters is smaller than it looks. Working memory can be paged in on demand; relational memory is a handful of things — who the other is, the few turning points, what was done together. So no RAG, no vectors, no inverted index.

**On learning:** Public knowledge has already been internalized into the model through the dataset, so rereading previously published material is of little use. The key lies in judgment and application—taking a stance on others’ arguments, retaining experience, and iteratively updating the understanding layer and local storage. After that, model upgrades require only a single pass through the old local judgements.

Three commitments shape it: memory lives outside the model's weights; failures must be audible (source marks, "unverified" tags, no deletion); records are append-only, ledgers are rewritten in place.

The store is layered by *what a page answers*, not by topic: **ledger** (what is now), **entries** (what happened once), **keywords** (routing only), **diary** (how the days went), **understanding** (present views on people and things, injected at start), **archive** (raw evidence). Pages are doubly linked; retrieval is driven by words a person supplies, plus an on-demand index.

Earlier versions centred on **hooks** — words the model kept hitting in its own reasoning, each saved with the sentence it first appeared in. The idea was to use them as a retrieval interface; **that line was never wired**. The table remains as evidence — somewhere to look when the exact wording is gone.

**Status:** personal use; no control group, no benchmarks, no compatibility testing. **Scripts are included; data is not.** Text and images are CC BY-NC 4.0; code under `scripts/` is MIT.
