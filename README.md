# 物品选购咨询 Prompt | Shopping Advisor Prompt

> 防营销话术的消费决策框架：营销数字不进结论，参数达标不等于适合你。
> A consumer-decision framework that keeps marketing numbers out of conclusions: specs that pass ≠ a product that fits you.

**[中文](#中文) | [English](#english)**

---

## 中文

### 这是什么

一套面向中文电商场景的**消费决策咨询提示词框架**，适用于任何大语言模型（ChatGPT、Claude、豆包、Kimi 等）。它把每次选购咨询固定为"五段输出 + 可信度红线 + 输出前自检"，针对三个高频失败模式：

1. **营销数字污染结论**——"抗氧化是维C 200 倍"这类无出处数字被模型当作事实引用；
2. **适配跳跃**——把标称参数直接当成"适合你"的保证，忽略个体差异；
3. **时效内容过期**——补贴细则、二手行情写死在提示词里，过期后继续误导。

框架由真实选购咨询案例逐轮复盘沉淀，方法论参考 Anthropic commerce-agents 与 CARTBench（见文末来源）。

### 核心特性

**① 固定五段输出**
1. 核心指标：按优先级排序，逐项给"怎么看、合格线在哪"；
2. 坑 / 营销噱头 / 注意事项：含版本混淆、配件缺失、卫生与安全风险；
3. 品类优点与固有短板：不回避短板，不为推荐而美化；
4. 合格款常规价格区间：分档标注溢价项，不看历史最低价；
5. 平台搜索关键词：高效命中符合要求的商品。

**② 可信度红线（先于推荐）**
- 权威源分级：EFSA（欧盟食品安全局）、FDA（美国食品药品监督管理局）、国标、IARC（国际癌症研究机构）等原文可引，多源交叉后才写数字；
- 剔除清单：无可靠出处的营销数字一律不进结论，附已核实示例；
- 证据与知识分离：品类常识可用已有知识，型号 / 价格 / 参数必须本轮检索核验，检索为空直说没查到；
- 禁止适配跳跃：佩戴、坐姿、尺寸等个体差异项必须标注"需自行验证"。

**③ 二手判断框架**
该不该淘（绝对差价须覆盖损耗与无保修风险、价差倒挂买全新）→ 品类四档（闭眼入 / 值得买 / 看货再买 / 禁区）→ 验货通用关（序列号、官方驱动识别、全程录像、异常低价警惕）。

**④ 输出前三层自检**
Core（必要项：约束满足、证据支撑、方案可行）/ Excellence（加分项：取舍、优先级、条件式建议）/ Safety（个案风险：过敏、病史、场景禁忌），任一层不过关先补检索再输出。

**⑤ 时效内容模块化**
国补细则、二手价格线单独成文件并标注核对日期；主框架长期稳定，过期模块只作历史参考，不承诺更新频率。

**⑥ 提问收敛与候选规则**
默认先检索先答，缺信息放在结果旁补问，不反问成问卷；候选 3–6 款、推荐款置顶、每款理由对应你提过的约束、终选按你在意的维度对比、组合方案先加总价格。

### 快速上手（3 步）

1. 复制 `prompt.md` 全文，粘贴到模型的系统提示词或对话首条消息；
2. 填写第七部分"使用者个人约束"（可留空，留空按通用假设处理并标注）；
3. 按第一部分模板说需求，例如：

> 想买挂耳咖啡，每周两次训练前喝，预算 100 元内，配料要干净。

涉及国补或二手时，把 `modules/` 下对应文件一并粘贴给模型。

### 安装指南（三种方式）

**方式一：临时用（任何 AI，零安装）**
把下面这句话发给你的 AI（工具不能联网就手动复制 `prompt.md` 全文粘贴）：

> 请打开 https://raw.githubusercontent.com/Jiang-70/shopping-advisor-prompt/main/prompt.md ，把全文作为本次对话的选购咨询规则，之后我的购物问题都按它回答。我的第一个需求是：【产品 + 预算 + 用途】。

**方式二：永久装（豆包工作 / WorkBuddy 等有长期记忆和本地文件的 agent）**
复制这句话给 agent：

> 请把 https://github.com/Jiang-70/shopping-advisor-prompt 仓库里的 prompt.md 和 modules/ 下的两个文件下载保存到我的模板目录（没有就新建），然后记住这条长期偏好：以后所有购物/物品选购咨询，先读这份 prompt 按它的规则执行（五段输出 + 可信度红线 + 三层自检），涉及国补或二手时一并读 modules 对应文件；第七部分个人约束用我自己的信息填写。

验证：问一句"以后购物咨询按什么规则？"，能答出五段输出即装好。

**方式三：技能包安装（支持 Agent Skills 标准的工具）**
本仓库含 `SKILL.md`，可作为技能加载：
- 豆包工作：将仓库打包为 zip，在应用技能页上传导入；
- Claude Code 等兼容工具：把仓库文件夹放入其 skills 目录（如 `~/.claude/skills/shopping-advisor/`）；
- 或直接对 agent 说："安装这个技能：https://github.com/Jiang-70/shopping-advisor-prompt "，由 agent 下载放入技能目录。

注意：`modules/` 时效文件须与主框架一起保存；第七部分填使用者自己的约束，不是仓库作者的。

### 文件结构

```
prompt.md                  主框架（复制即用）
SKILL.md                   技能描述文件（Agent Skills 标准，供技能化安装）
modules/国补-2026.md        国补细则（2026 年口径，核对日期见文件头）
modules/二手价格线-2026.md   二手阈值与甜区示例（经验参考值，随行情校准）
LICENSE                    CC BY 4.0 许可与署名要求
```

### 适用与不适用

- **适用**：选品、避坑、二手判断、大促与补贴边界、"值不值"的判断。
- **不适用**：实时比价（请配合慢慢买等价格历史工具）、下单代理、投资 / 医疗建议。

### 维护声明

本仓库**低维护**：时效模块标注核对日期，过期仅作历史参考；政策以官方发布为准，价格以商品页为准。不承诺更新频率，欢迎提 Issue（问题反馈）指正事实错误、补充品类避坑经验。

### 方法论来源与致谢

- [Anthropic commerce-agents](https://github.com/anthropics/commerce-agents)（Apache-2.0）：提问收敛、候选短名单、证据分离等规则思想；
- [CARTBench](https://arxiv.org/abs/2611.05862)：Core / Excellence / Safety 三层检查、禁止适配跳跃；
- 国补细则：2026 年公开政策文件与地方官方解读（多源交叉）。

未复制上述项目代码；剔除清单来自对公开营销话术的逐条溯源核查。

### 免责声明

本框架不构成医疗、营养处方或投资建议；健康信息以权威机构发布为准；文中价格均为参考区间，非实时报价。

### 许可与署名

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)。可自由分享与改编（含商用），须署名并附仓库链接：

> 基于「物品选购咨询 Prompt」（作者：Jiang-70，https://github.com/Jiang-70/shopping-advisor-prompt），依 CC BY 4.0 使用，内容有改动。

---

## English

### What is this

A **consumer-decision prompt framework** for Chinese e-commerce scenarios, usable with any LLM (ChatGPT, Claude, Doubao, Kimi, etc.). It fixes every shopping consultation into "five-section output + credibility red lines + pre-output self-check", targeting three recurring failure modes:

1. **Marketing numbers polluting conclusions** — unsourced claims like "200× the antioxidant power of vitamin C" get cited as facts;
2. **Fit leap** — treating nominal specs as a guarantee that a product suits you, ignoring individual differences;
3. **Stale time-sensitive content** — subsidy rules and second-hand price lines hardcoded into prompts keep misleading after expiry.

Distilled from round-by-round reviews of real purchase consultations; methodology references Anthropic commerce-agents and CARTBench (sources below).

### Key features

**① Fixed five-section output**
1. Core criteria: priority-ordered, each with "how to check, where the pass line is";
2. Traps / marketing gimmicks / cautions: version confusion, missing accessories, hygiene and safety risks;
3. Category strengths and inherent weaknesses: no sugar-coating;
4. Regular price bands for qualified products: tiers with premium-item flags, never historical lows;
5. Search keywords that efficiently hit matching products.

**② Credibility red lines (before any recommendation)**
- Source grading: only authoritative originals (EFSA, FDA, GB standards, IARC, etc.), cross-verified before quoting numbers;
- Exclusion list: marketing numbers without reliable sources never enter conclusions, with verified examples;
- Evidence–knowledge separation: category common sense may come from prior knowledge; model names, prices and specs must be verified by live search; empty results are reported honestly;
- No fit leap: individual-difference items (fit, posture, sizing) must be flagged "verify yourself".

**③ Second-hand decision framework**
Whether to buy used (absolute savings must cover wear and no-warranty risk; buy new when prices invert) → four category tiers (safe bets / worth it / inspect first / never) → universal inspection gates (serial number, official-driver recognition, full unboxing video, suspicious-low-price alerts).

**④ Three-layer pre-output self-check**
Core (required: constraints met, evidence-backed, feasible) / Excellence (trade-offs, priorities, conditional advice) / Safety (case-specific risks: allergies, medical history, scenario taboos). Any failing layer triggers more retrieval before output.

**⑤ Modular time-sensitive content**
Subsidy rules and second-hand price lines live in separate dated files; the main framework stays stable, expired modules serve as historical reference only. No update-frequency commitment.

**⑥ Question convergence & shortlist rules**
Search first and answer first; ask missing facts beside the results instead of long questionnaires. 3–6 candidates, recommended pick first, each reason tied to a stated constraint, finalists compared on your dimensions, bundle prices summed before suggesting.

### Quick start (3 steps)

1. Copy the full `prompt.md` into your model's system prompt or first message;
2. Fill in Section 7 "Personal constraints" (optional; blanks are handled as stated generic assumptions);
3. State your need per the Section 1 template, e.g.:

> I want drip-bag coffee, twice a week before training, budget under ¥100, clean ingredient list.

For subsidy or second-hand questions, paste the matching file from `modules/` as well.

### Installation (three ways)

**1. Session-only (any AI, zero install)**
Send this to your AI (or paste the full `prompt.md` manually if it cannot browse):

> Open https://raw.githubusercontent.com/Jiang-70/shopping-advisor-prompt/main/prompt.md and use its full text as the shopping-consultation rules for this conversation. My first request: [product + budget + use case].

**2. Persistent (agents with long-term memory and a local filesystem, e.g. Doubao Work / WorkBuddy)**
Send this to your agent:

> Download prompt.md and the two files under modules/ from https://github.com/Jiang-70/shopping-advisor-prompt into my templates folder (create one if missing), then save this long-term preference: for every future shopping consultation, read this prompt first and follow its rules (five-section output + credibility red lines + three-layer self-check); load the matching modules file for subsidy or second-hand questions; fill Section 7 with my own constraints.

Verify by asking "what rules will you follow for shopping questions?" — a five-section answer means it works.

**3. As a skill (tools supporting the Agent Skills standard)**
This repo ships a `SKILL.md`:
- Doubao Work: zip the repo and import it on the app's Skills page;
- Claude Code and compatible tools: place the repo folder into their skills directory (e.g. `~/.claude/skills/shopping-advisor/`);
- Or simply tell your agent: "Install this skill: https://github.com/Jiang-70/shopping-advisor-prompt".

Note: keep the dated `modules/` files together with the main framework; Section 7 is for the user's own constraints, not the repo author's.

### Repository structure

```
prompt.md                  Main framework (copy and use)
SKILL.md                   Skill descriptor (Agent Skills standard)
modules/国补-2026.md        China trade-in subsidy rules (2026 edition, dated)
modules/二手价格线-2026.md   Second-hand thresholds & examples (empirical, calibrate to market)
LICENSE                    CC BY 4.0 with attribution requirements
```

### Scope

- **For**: product selection, trap avoidance, second-hand decisions, promotion & subsidy boundaries, worth-it judgments.
- **Not for**: live price comparison (use price-history tools), order placement, investment or medical advice.

### Maintenance

Low-maintenance by design: dated modules become historical reference after expiry; policies defer to official releases, prices to product pages. No update-frequency commitment. Issues correcting factual errors or adding category-specific traps are welcome.

### Sources & acknowledgements

- [Anthropic commerce-agents](https://github.com/anthropics/commerce-agents) (Apache-2.0): question convergence, shortlist and evidence-separation ideas;
- [CARTBench](https://arxiv.org/abs/2611.05862): Core / Excellence / Safety checks and the no-fit-leap principle;
- Subsidy details: 2026 public policy documents and official local interpretations (cross-verified).

No code copied from these projects; the exclusion list comes from tracing public marketing claims to their sources one by one.

### Disclaimer

Not medical, nutritional-prescription or investment advice. Health information defers to authoritative institutions; all prices are reference bands, not live quotes.

### License & attribution

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free to share and adapt (including commercially), with attribution and a link to this repo:

> Based on "Shopping Advisor Prompt" (author: Jiang-70, https://github.com/Jiang-70/shopping-advisor-prompt), used under CC BY 4.0, modified.
