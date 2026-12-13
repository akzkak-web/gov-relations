# gov-relations · 中国政府关系实操 Skill

[English](README.en.md) | 中文

> 一份写给中小企业主、BD、政府事务负责人的实操手册:把"怎么和政府打交道"拆成可执行步骤,同时守住合规底线。

**它不教你搞关系,它教你把事办成。**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-v3.1-green.svg)](CHANGELOG.md)
[![Agent Skill](https://img.shields.io/badge/format-Agent%20Skills-orange.svg)](#安装)

---

## English

A practical, compliance-first playbook for Chinese SMEs working with government agencies — contacting the right office, understanding decision and budget cycles, writing the right document type (请示 / 报告 / 函), negotiating in tiers, and collecting payment. Packaged as an Agent Skill (`SKILL.md` + `references/`), compatible with DeepSeek Harness and Claude Code. Chinese content, MIT licensed.

---

## 它解决什么问题

- **找错人**:以为要见一把手,其实卡在科室经办人手上。
- **写错文种**:报告里夹带请示,请求直接无效。
- **踩红线**:把"税收返还""零地价""先征后返"当成可谈的条件——这些在 2024 年《公平竞争审查条例》施行后属于高风险事项。
- **拿不到钱**:签了约、验了收,回款卡在预算、审计、换届上,不知道有什么法律工具。

这四件事,这份 Skill 都有对应的清单、模板和话术。

## 三条原则

1. **政府关系不是"搞定一个人",是"找对人、找对门、办对事"。**
2. **官员先对考核和风险负责。** 先帮他完成 KPI、降低风险,再谈你的诉求。
3. **亲清是底线。** 合规的"利"是政绩素材和交付能力,不是钱。

## 安装

这是一个 [Agent Skill](https://docs.claude.com/en/docs/claude-code/skills):一个 `SKILL.md` 主文件 + `references/` 按需加载的参考材料。

**DeepSeek Harness**

```bash
git clone https://github.com/akzkak-web/gov-relations.git ~/.dsh/skills/gov-relations
```

Windows 放到 `%USERPROFILE%\.dsh\skills\gov-relations\`,自动发现,无需重启。

**Claude Code**

```bash
git clone https://github.com/akzkak-web/gov-relations.git ~/.claude/skills/gov-relations   # 个人
# 或 .claude/skills/gov-relations                                                          # 项目内
```

**其他工具**:按各自目录约定放置整个 `gov-relations/` 文件夹即可(不要只拷 `SKILL.md`,references 是 skill 的一部分)。

## 怎么用

直接用自然语言提需求,skill 会按内置的**输出契约**产出成套材料:

| 你说 | 它产出 |
|---|---|
| 帮我准备下周三去区经科局的拜访 | 一页纸 + 15 分钟议程 + 3 个要问的问题 + 跟进时间表 + 合规提示 + 待核实清单 |
| 把这个诉求写成给区里的请示 | 请示全文(一文一事、主送一个机关、结语"妥否,请批示") |
| 这个项目进展写成给局里的报告,顺便请他们解决场地 | 拆成"报告 + 另附请示"两份,或提示改文种 |
| 对方暗示要好处费才给推进 | 拒绝话术 + 留痕要点 + 换渠道 + 法律边界提示 |
| 验收完了半年没付款 | 卡点判断 + 合同条款清单 + 救济路径 + 证据清单 |
| 这个标能不能投 / 这份合同怎么谈 | 自查 6 问 + 高风险点 / 三档降级方案 + walk-away 检查 |

## 目录结构

```
SKILL.md                      主入口:三原则、五步法骨架、输出契约、硬约束、自检
references/
  playbook.md                 五步法完整版、查人查事公开路径、合作轨/救济轨、会后 24h
  documents.md                文种选择表(函/请示/报告/意见/方案)、一页纸、请示、汇报、行文规则
  government-needs.md         两轴需求图谱(风险偏好 × 时间窗),只用于设计材料,不给人贴标签
  compliance.md               红线、公平竞争审查、被索贿处置 SOP、度量表、礼品接待边界、数据条款
  payment.md                  回款与合同风险(四个卡点、条款写法、救济路径)
  negotiation.md              降级阶梯(Full/Partial/Minimum)+ 4 个真实场景接话 + walk-away 判据
  procurement.md              招投标 5 个高频违法点、质疑投诉救济、投标前自查 6 问
  templates.md                话术库:总机 15 秒、科室 60 秒、微信、3+2 纪要、催办、被拒/被推诿
  checklists.md               拜访前 10 项、材料、决策链、合规、风险、项目节点
  district-example.md         地方示例(已脱敏):"找谁 + 怎么查",不含任何电话与联系人
examples/
  before-after.md             改写样例:口语需求 → 一页纸 → 请示,附删改对照
  evals.md                    6 条回归测试:拜访 / 请示 / 汇报 / 索贿 / 欠款 / 拒答
```

## 它刻意不做什么

- **不给联系方式。** 全文不出现任何电话、联系人、政策文号。所有事实类信息进"待核实清单",由你去官方渠道核对——这是设计,不是遗漏。
- **不替代法律意见。** 涉及行政复议、诉讼、刑事风险,请咨询律师。
- **不写"关系学"。** 不描述、不评价具体官员,不给人贴标签;需求判断只用于调整材料与请求。
- **不提供行贿的任何变通形式。** 现金、购物卡、咨询费、第三方、亲属代持——一条都不给。被要求"表示一下"时,skill 会明确拒绝并给合规替代。

## 关于准确性

- 引用的法规写全【名称 + 文号/通过机关 + 生效日期】;查不实的只写法名,不写条款号。
- 地方政策、机构设置、窗口时间随时会变,`references/district-example.md` 只是结构示例,不是事实依据。

## 版本

见 [CHANGELOG.md](CHANGELOG.md)。当前 v3.1。

## 许可

[MIT](LICENSE) © 2026 gov-relations contributors

## 贡献

欢迎提 Issue 补充文种模板、地方口径的**通用化**写法、或新增回归测试用例。不接受:任何具体的联系人信息、任何规避合规的技巧。
