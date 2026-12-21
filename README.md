# Ye1 临床研究方案与数据准备

[`提交 1de5e71`](https://github.com/Nzjye1/ye1-clinical-study-design/commit/1de5e7145de71b911796a478e9d622af01e272ae) · [`CC BY-NC 4.0`](LICENSING.md) · [源码](#source) · [更新](#changelog) · [反馈](https://github.com/Nzjye1/ye1-clinical-study-design/issues)

把临床记录能提供的信息、首轮统计结果和相近研究放在一起，判断一项研究能否开展。确定方案后，将研究对象、分组、结局和测量时间落实到收数表（CRF）。

[**安装**](#install) · [首轮统计](#first-pass) · [文献比较](#evidence) · [方案和收数表](#crf) · [相关 Skill](#related)

## 从已有材料开始

| 已有材料 | Agent 如何推进 |
| --- | --- |
| 科室情况和常见诊疗流程 | 根据病历、检查和随访记录可能保留的内容检索文献。先找出决定可行性的少数几个字段，再判断是否值得调取更多资料。 |
| Excel 或 CSV | 在本机生成工作副本，核对患者编号、重复就诊、编码和单位。分组与结局明确时先做描述和比较，再围绕实际发现检索。 |
| 研究问题或初步方案 | 对照文献检查人群、分组、主要结局和观察时间，列出当前设计与实际可获取资料之间的缺口。 |
| 已定稿的方案或旧版 CRF | 沿用已确认的定义和版本。修改结局或观察时间时，回查受影响的字段、收数计划和分析安排。 |

<a name="first-pass"></a>

## 数据清洗与首轮统计

| 数据情况 | 处理方式 |
| --- | --- |
| 同一患者出现多条记录 | 先分清多次就诊与重复导入。保留就诊顺序和时间关系，有记录证明重复导入时才从工作副本去重。 |
| 数值、标签或单位格式不同 | 只统一含义明确、换算关系已知的项目。涉及观察间隔等派生值时另建字段，保留原始时间。 |
| 特殊值、异常值或不明编码 | 先查字典与现有说明。无法确认零值、缺失码或单位的含义时保留原值，单列受影响的统计。 |

### 分母、组间差异和可行性

分组、结局和数据条件允许时，Agent 可调用本机已有的 [Ye1 临床分析](https://github.com/Nzjye1/ye1-clinical-analysis-python)，给出三类结果。

- **可用样本**　逐项报告各组人数、可用分母，以及因缺失或条件不符未纳入的人数。
- **组间差异**　报告数值或比例、适用检验实际算出的 P 值，以及可计算的差异或效应量与区间。
- **可行性判断**　结合人数、缺失和结局记录，说明现有资料能支持到哪一步，哪些字段值得补调，哪些缺口会影响原计划。

首轮比较属于探索性分析。预先提出的问题与查看数据后发现的线索会分开记录。正式分析仍按确认后的研究方案执行，选题也不能单凭 P 值决定。

<a name="evidence"></a>

## 相近文献与研究可行性

检索 PubMed 等可访问来源，保留检索时间和论文链接，区分已读摘要与已读全文。比较时也纳入结论相反的研究。

1. **可比性**　逐项核对研究对象、样本量、分组方法、结局定义和测量时间。把设计差异与结果差异分开说明。
2. **新增价值**　结合已有结论，说明当前资料能补充哪部分证据。仅更换医院或重新组合常规指标，依据仍然不足。
3. **完成条件**　优先给出一个有文献支持、资料可获得的方案。关键结局无法取得时，说明能否补调记录、重新收集或调整设计。

无法实际检索时，保留待查内容和需要核实的数据条件，不对新颖性作确定判断。

<a name="crf"></a>

## 方案和收数表

| 交付内容 | 包含的信息 |
| --- | --- |
| 研究方案 | 研究问题、病例来源、研究类型、纳排条件、分组或暴露、主要结局、观察时间与拟用分析方法。 |
| 字段说明 | 各指标的定义、来源、单位或编码、采集时间点，以及仍需确认的取值规则。 |
| 收数表（CRF） | 确定要收数或明确需要表格时，按现有资料格式生成工作表。环境无法写入表格时提供可复制的字段表。 |
| 时间安排 | 依据合格病例量、记录完整性和必要随访期估算收数时间。将收数完成、初稿、投稿、接收和见刊分开，标明估算缺少的依据。 |

需要申请伦理或登记时，可将方案版本、CRF、团队资料、已知审批状态和待核条目交给 [Ye1 医学研究伦理与登记](https://github.com/Nzjye1/ye1-research-ethics-registration)。回收资料后，[Ye1 临床医学数据整理](https://github.com/Nzjye1/ye1-clinical-data-organizing) 可沿用相同字段和时间窗。

<a name="install"></a>

## 安装

### 方式一 · 执行命令

```bash
npx skills add Nzjye1/ye1-clinical-study-design
```

### 方式二 · 直接交给 Agent

```text
请安装这个 Skill https://github.com/Nzjye1/ye1-clinical-study-design
```

命令行需要 [Node.js 22.20.0 或更高版本](https://github.com/vercel-labs/skills#readme)。交给 Agent 时，需要它能访问 GitHub 并导入 Skill。[指定 Agent](https://github.com/Nzjye1/ye1-clinical-article-assistant#agents) · [检查与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#manage)

<details>
<summary>手动导入</summary>

[下载通用 ZIP](https://raw.githubusercontent.com/Nzjye1/ye1-clinical-study-design/main/downloads/ye1-clinical-study-design-skill.zip)，解压后导入完整的 `ye1-clinical-study-design` 文件夹。

</details>

## 运行条件与患者资料

本仓库提供研究设计指引。检索、表格读写和统计计算分别使用当前 Agent 可用的网络、本地工具和分析模块。单独安装本项目不会同时安装统计程序。

Excel 或 CSV 在获准的本机环境处理。工作副本去除姓名、手机号和身份证号列，保留原始日期时间。其他字段仍可能识别个人。逐行记录、身份对照表和日志留在本机，对话只接收允许查看的字段信息与汇总。无法满足这些条件时，仍可继续文献比较和方案设计。

<a name="related"></a>

## 相关 Skill

| 项目 | 可接续的工作 |
| --- | --- |
| [Ye1 病例选题助手](https://github.com/Nzjye1/ye1-case-research-topics) | 有病例、还没定题时，先判断哪些问题值得单做、哪些适合合写，再为选定的问题准备方案。 |
| [Ye1 医学文献调研](https://github.com/Nzjye1/ye1-medical-literature-research) | 补查与拟议设计最接近的研究，比较人群、主要结局和观察时间。 |
| [Ye1 医学研究伦理与登记](https://github.com/Nzjye1/ye1-research-ethics-registration) | 沿用已确认的研究方案和 CRF 准备申请表与登记字段。 |
| [Ye1 临床医学数据整理](https://github.com/Nzjye1/ye1-clinical-data-organizing) | 按收数方案提取分散在临床记录中的变量。 |
| [Ye1 临床分析](https://github.com/Nzjye1/ye1-clinical-analysis-python) | 有可用工作表后，按实际分组、结局和观察单位计算汇总。 |

[临床文章助手 · 全部 15 项](https://github.com/Nzjye1/ye1-clinical-article-assistant#tools) · [安装与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#install)

<a name="source"></a>

## 仓库目录

[文字指引](https://github.com/Nzjye1/ye1-clinical-study-design/tree/main/skills/ye1-clinical-study-design)位于 `skills/ye1-clinical-study-design/`。

- [`SKILL.md`](skills/ye1-clinical-study-design/SKILL.md)　研究可行性、处理顺序、收数表生成与研究资料衔接。
- [`references/clinical-analysis.md`](skills/ye1-clinical-study-design/references/clinical-analysis.md)　本机统计模块的识别、调用条件与结果回传。

<a name="changelog"></a>

## 更新记录

- [2026-11-11](https://github.com/Nzjye1/ye1-clinical-study-design/commit/1de5e7145de71b911796a478e9d622af01e272ae)　为 SkillHub 导入保留完整的许可文本。
- [2026-11-05](https://github.com/Nzjye1/ye1-clinical-study-design/commit/be9a460418e988f7a85be982d649b44997288ea3)　发布临床文章系列的独立 Skill。

[查看完整提交记录](https://github.com/Nzjye1/ye1-clinical-study-design/commits/main/)

## 许可

Ye1 有权授权的自有内容采用 [CC BY-NC 4.0](LICENSE)（署名、非商业性使用）。第三方材料保留原许可，历史 MIT 授权继续有效。详见[许可说明](LICENSING.md)。

反馈请附系统、Agent、版本和脱敏后的问题描述。请勿提交患者记录、未公开稿件、账号信息或原始日志。

[查看仓库](https://github.com/Nzjye1/ye1-clinical-study-design/tree/main) · [浏览 Issues](https://github.com/Nzjye1/ye1-clinical-study-design/issues) · [报告问题或建议功能](https://github.com/Nzjye1/ye1-clinical-study-design/issues/new) · [Ye1 主页](https://github.com/Nzjye1/Nzjye1)
