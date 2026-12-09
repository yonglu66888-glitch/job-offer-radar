# 🚨 应届生职场排雷雷达

> 给应届生的一份「求职避坑」工具：输入公司基础数据，自动完成 **数据核验 → 风险打分 → 大白话翻译**，输出一份直白到扎心的排雷报告。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 它解决什么问题

应届生看 Offer 时，容易被「注册资本 5000 万」「公司规模大」这类表面信息迷惑。这套工具用**确定性规则**替代主观判断，把公开可查的硬指标（社保人数、注册资金、岗位挂载时长、劳动争议数）变成一句能听懂的结论。

**它不做**：预测公司好坏、提供法律或财务建议、引入行业/薪资/口碑等主观维度。
**它只做**：按固定规则匹配 → 给出风险评级 → 翻译成大白话。

---

## 工作原理

主控大脑依次调度三个专家，中间过程不外显，最终只输出一份报告：

```
用户输入的公司描述
       │
       ▼
① 数据核验员  ── 必填项缺失？──▶ [FAIL] 反馈缺失项并终止
       │ PASS / WARN
       ▼
② 规则打分员  ── 四条固定规则逐条匹配，多命中取最严重
       │ 【综合评级】+【命中规则】+【核心依据】
       ▼
③ 白话翻译员  ── 翻译成 50 字以内的职场大白话
       │
       ▼
   📋 排雷报告
```

### 打分规则库（不可篡改）

| 规则 | 触发条件 | 评级 |
|---|---|---|
| 规则 1【皮包公司】 | 社保人数 < 5 **且** 注册资金 > 1000 万 | 🔴 连夜逃跑 |
| 规则 2【高流失/假招】 | 岗位挂载时长 > 6 个月 | 🟠 谨慎考虑 |
| 规则 3【合规黑历史】 | 劳动争议案件数 ≥ 3 件 | 🟠 谨慎考虑 |
| 规则 4【安全区】 | 社保 ≥ 20 人 **且** 争议 < 3 件 **且** 招聘 < 3 个月 | 🟢 建议入职 |

严重程度：**连夜逃跑 > 谨慎考虑 > 建议入职**。命中多条取最严重；未命中任何规则默认「谨慎考虑」。

---

## 快速开始

### 输出示例

输入：
> 云启未来科技有限公司，社保缴纳人数 4 人，注册资本 8000 万元，该岗位自发布至今已挂了 7 个月，近两年涉及劳动争议案件 4 起。

输出：

```markdown
### 🚨 排雷报告：云启未来科技有限公司
- **综合评级**：连夜逃跑
- **致命依据**：社保4人/注册金8000万（皮包公司）；挂岗7个月（假招）；争议4起（合规风险）
- **老HR点评**：8000万连4个人社保都交不起？就是个空壳！挂岗7个月纯刷KPI，还背着4起劳动纠纷，进去就是当炮灰！
```

---

## 目录结构

```
career-risk-radar/
├── README.md                       # 本文件
├── LICENSE                         # MIT 协议
├── rules/
│   └── career-risk-radar.md        # ⭐ 核心：项目级编排规则（自动生效）
├── experts/
│   ├── data-verifier/              # ① 数据核验员（核验官 Veritas）
│   ├── career-risk-auditor/        # ② 规则打分员（排雷官 Risk Radar）
│   └── snarky-hr-translator/       # ③ 白话翻译员（毒舌老HR）
└── releases/                       # 各专家的分发 zip 包
```

每个专家包内部结构：

```
<expert>/
├── .codebuddy-plugin/plugin.json   # 专家元数据（名称/花名/分类/提示词）
├── agents/<expert>.md              # ⭐ 专家核心 Prompt（规则都在这里）
├── avatars/expert.png              # 头像（512×512，<500KB）
└── README.md                       # 专家说明
```

---

## 安装指南（WorkBuddy）

本仓库提供两种用法，可任选其一或同时启用。

### 用法一：项目级规则（推荐，自动编排）

把 `rules/career-risk-radar.md` 复制到你的工作空间：

```bash
mkdir -p <你的工作空间>/.codebuddy/rules
cp rules/career-risk-radar.md <你的工作空间>/.codebuddy/rules/
```

文件带 `alwaysApply: true`，会被自动注入该工作空间的**每个新对话**首轮。之后直接发一段公司描述，就会自动跑完整流程并输出报告——**无需手动召唤专家**。

### 用法二：单独安装三个专家

把三个专家包复制到你的 WorkBuddy 专家目录：

```bash
cp -r experts/* ~/.workbuddy/plugins/marketplaces/my-experts/plugins/
```

让专家在「我的专家」可见（写会话标记）：

```bash
python3 <WorkBuddy 安装目录>/skills/expert-manager/scripts/register_expert.py \
  ~/.workbuddy/plugins/marketplaces/my-experts/plugins/<expert-name>
```

安装后可在专家中心单独召唤某个专家对话（适合只想用其中一步，比如只做数据核验）。

> 💡 说明：用法二里每个新对话只能启用一个专家做主对话。想要「一次跑完三步出一份报告」，请用用法一。

---

## 自定义

- **改判定规则**：编辑 `rules/career-risk-radar.md` 的「规则打分员」章节，以及 `experts/career-risk-auditor/agents/career-risk-auditor.md`。注意两处需保持同步。
- **改翻译风格**：编辑 `rules/career-risk-radar.md` 的「白话翻译员」章节，以及 `experts/snarky-hr-translator/agents/snarky-hr-translator.md`。
- **换头像**：替换 `avatars/expert.png`（PNG/JPG，512×512，≤500KB）。
- **GitHub 链接**：输出模板里的 `[链接]` 占位符，替换为你自己的规则库地址。

---

## 免责声明

本工具基于公开可查的企业基础数据做规则匹配，仅供求职参考，**不构成任何法律、财务或职业建议**。评级结果不应作为唯一决策依据。规则库为固定设计，不随个体情况调整。

---

## License

[MIT](LICENSE) © Alex
