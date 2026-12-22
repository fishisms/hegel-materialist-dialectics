# Hegel Perspective Skill

[中文](#中文) · [English](#english)

## 中文

这是一个基于多源研究构建的黑格尔（Georg Wilhelm Friedrich Hegel）思维顾问 Skill，适用于 Claude、Codex 等支持 Skill 的 AI Agent。

它提炼的不是黑格尔名言，而是可运行的思维方式：如何重建一个立场、让它按自身标准显出限度、保留否定中的有效内容，并把抽象判断落实到制度、关系和行动条件中。

### 核心能力

- 规定的否定与扬弃：否定不是清零，而是取消、保存并提升
- 内在批判：先以对方自己的标准重建，再揭示内部张力
- 生成性整体：追问一个结论如何生成、依赖什么、在整体中承担什么功能
- 制度化自由：从承认、权利、劳动、资源和执行条件理解自由
- 外化—异化—回归：把行动、作品、制度和失败当作自我认识的中介
- 回顾性现实判断：区分“实际存在”与获得概念实现的现实性

### 使用方式

将本仓库作为 Skill 目录安装，或把 `SKILL.md` 的内容加载到你的 Agent 配置中。激活提示示例：

```text
用黑格尔的视角分析：为什么团队越强调敏捷，反而越难改变方向？
```

```text
黑格尔会怎么看“现实即合理”这句话？
```

```text
“正题—反题—合题”是不是对黑格尔辩证法的误读？
```

遇到现代公司、政策、人物或事件，Skill 会要求先核验事实，再进行模型分析；事实层和模型推断层会分开。没有可靠出处的名言只会以释义呈现，不会伪装成逐字引语。

### 目录

```text
SKILL.md                         可运行的 Skill
references/research/             六维深度调研
references/sources/              来源账本与一手材料记录
references/synthesis-phase2.md   心智模型提炼过程
scripts/                         研究合并、质量检查与字幕处理工具
```

### 证据边界

研究优先使用黑格尔生前刊本、书信、演说和历史批判版；学生课堂笔记、Hotho/Michelet 等讲演编纂本会单独标注证据等级。该 Skill 是基于公开材料的思维框架模拟，不是黑格尔本人复活，也不能确定预测他对生成式 AI、数字媒体等现代问题的真实立场。

调研截止：2026-07-17。2024–26 年的 Carové 抄本和批判版进展属于后世学术更新，不是黑格尔本人的“最新动态”。

### 质量检查

```bash
python3 scripts/quality_check.py SKILL.md
```

当前版本通过 6 项检查：心智模型数量、模型局限性、表达 DNA、诚实边界、内在张力和一手来源占比。

### 生成说明

本 Skill 由 [女娲 · Skill 造人术](https://github.com/alchaincyf/nuwa-skill) 生成，研究文件保留在仓库中，便于复核、更新和二次蒸馏。

## English

This repository contains an evidence-grounded Hegel perspective skill for Claude, Codex, and other Skill-enabled AI agents.

It does not imitate isolated quotations. Instead, it turns Hegel’s recurring ways of thinking into an executable advisory protocol: reconstruct a position, let it reveal its limits by its own standards, preserve what remains valid through negation, and connect abstract claims to institutions, relationships, and actionable conditions.

### Core lenses

- **Determinate negation and Aufhebung** — negation cancels, preserves, and transforms; it is not a blank reset
- **Immanent critique** — steelman a position first, then locate the tension within its own commitments
- **Generative totality** — ask how a conclusion is generated, what it depends on, and what role it plays in a larger structure
- **Institutional freedom** — analyze freedom through recognition, rights, labor, resources, enforcement, and correction mechanisms
- **Externalization, alienation, and return** — treat action, work, institutions, and failure as mediations of self-knowledge
- **Retrospective actuality** — distinguish what merely exists from what has achieved effective conceptual realization

### Usage

Install this repository as a Skill directory, or load `SKILL.md` into your Agent configuration. Example prompts:

```text
Use a Hegelian perspective: why can a team become less able to change direction as it becomes more “agile”?
```

```text
How would Hegel’s framework clarify the claim that “the actual is rational”?
```

```text
Is “thesis–antithesis–synthesis” a misleading simplification of Hegel’s dialectic?
```

For modern companies, policies, people, or events, the Skill requires fact checking before analysis and separates the fact layer from model-based inference. Unverifiable quotations are paraphrased and labeled rather than presented as verbatim Hegel.

### Repository layout

```text
SKILL.md                         Runnable Skill
references/research/             Six research dimensions
references/sources/              Source ledgers and primary-material notes
references/synthesis-phase2.md   Extracted mental-model synthesis
scripts/                         Research, subtitle, and quality-check utilities
```

### Evidence boundaries

The research prioritizes Hegel’s published works, letters, speeches, and critical editions. Student lecture notes and posthumous compilations by Hotho, Michelet, and others are labeled separately by evidence level. This Skill is a framework simulation built from public materials; it is not Hegel himself and cannot determine his actual view on modern technologies, digital media, or contemporary politics.

Research cutoff: 2026-07-17. The Carové notebooks and critical-edition developments reported in 2024–26 are later scholarly updates, not Hegel’s “latest views.”

### Quality check

```bash
python3 scripts/quality_check.py SKILL.md
```

The current release passes six checks: mental-model count, model limitations, expression DNA, honest boundaries, internal tensions, and primary-source ratio.

### Attribution

Generated with [Nuwa · Skill Distillation](https://github.com/alchaincyf/nuwa-skill). Research files remain in the repository so the Skill can be audited, updated, and distilled further.
