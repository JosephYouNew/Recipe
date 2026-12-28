# Recipe 命名与 RunBook 内容规范

**版本** v2.17 ｜ **日期** 2026-12-27

**适用字段**：`variants.*.label`、`variants.*.description`、`presets.*.label`、`presets.*.description`、`presets.*.runbook`

**适用对象**：vllm-ascend 仓库 `recipes/overlays/**/*.yaml`

**作者**：游少甫、申春辉、谭华、李一诗、蔡庆木

---

# 目录

1 概述

　　1.1 背景

　　1.2 目标和适用范围

　　1.3 对象定义

　　1.4 规则组织方式

2 命名与内容规范

　　2.1 Variant.Label

　　　　2.1.1 格式定义与字段取值范围

　　　　2.1.2 规则

　　　　2.1.3 Variant.Label 命名示例

　　2.2 Variant.Description

　　　　2.2.1 内容要求

　　　　2.2.2 规则

　　　　2.2.3 Variant.Description 示例

　　2.3 Preset.Label

　　　　2.3.1 格式定义与字段取值范围

　　　　2.3.2 规则

　　　　2.3.3 Preset.Label 命名示例

　　2.4 Preset.Description

　　　　2.4.1 内容要求

　　　　2.4.2 规则

　　　　2.4.3 Preset.Description 示例

　　2.5 Preset.Runbook

　　　　2.5.1 内容要求

　　　　2.5.2 规则

　　　　2.5.3 信息归属

　　　　2.5.4 Runbook 示例

3 GLM-5.3-Flash Recipe 示例

　　3.1 示例范围

　　3.2 完整 YAML

　　3.3 判据核对

4 效力与执行

5 版本历史

---

# 1 概述

## 1.1 背景

Recipe YAML `variants.*.label`、`variants.*.description`、`presets.*.label`、`presets.*.description`、`presets.*.runbook` 这五个字段目前没有统一规范，写法各行其是，影响 Recipe 的使用体验。当前面临的主要问题有：

1）`variants.*.label` 写法不一：同一精度在不同文件里写成 `W8A8 (Ascend)`、`W8A8 (ASCEND)`、`W8A8 MXFP8 (950DT)`、`W8A8 MTP QuaRot (Ascend)` 等多种形态，平台名大小写混乱，括号里混入硬件代际与量化方法，有的干脆不写平台。

2）`variants.*.description` 越界：把测试环境、覆盖率、启动命令写进说明（如 `The Guide was tested on one Atlas 800I A3 node … Coverage includes …`），有的缺权重地址，有的直接复述 Label。

3）`presets.*.label` 信息堆叠：把硬件、精度、拓扑、版本全塞进名字（如 `A2 W8A8C8 PD (four hosts)`、`N4_PD_NonPooled_v0.34.0rc1`），同一套 Preset 在不同量化页面写法不同；1234 条 Label 只有 16 条符合本规范（1.3%）。

4）`presets.*.description` 写错位置：写实测数字、排名与验证状态，或交叉引用其他 Preset 名称。

5）`presets.*.runbook` 缺一部分：只有一段启动说明，没有 `## Deployment` / `## Config rationale` 两部分；705 条 Runbook 中 0 条通过机检。

这些问题导致同一模型、同一硬件下的若干 Preset 命名不一致，信息堆在名字里反而更难懂，选型要靠猜，也没法用脚本检查。

制定本规范的目的就是解决这些问题：给五个文本字段规定统一的格式、取值范围、必填项与禁止项，使每条要求都能机检、违规即判；同一信息只允许有一个承载位置（见 §2.5.3）。逐条见第 2 章。

## 1.2 目标和适用范围

本规范为 Recipe 的五个文本字段规定格式、取值范围、必填项与禁止项，目标是**可读、可机检、字段之间不重复承载**：同一信息只允许有一个承载位置（见 §2.5.3）。

**适用**：Recipe YAML 中 `variants.*.label`、`variants.*.description`、`presets.*.label`、`presets.*.description`、`presets.*.runbook` 五个字段的文本内容。

参考本规范之前，应能读懂一份 Ascend Recipe Overlay 的 `variants` / `presets` / `roles` / `args` 结构。本规范适用于 vllm-ascend 仓库 `recipes/overlays/**/*.yaml`；其他仓库或下游分发若沿用同一套渲染器，可参照执行。规则有争议时由规范维护人裁定。

## 1.3 对象定义

| 对象 | 定义 | 承载内容 |
|---|---|---|
| `variants.<key>.label` | Variant 的展示名，标识一份权重的量化精度、权重日期与目标平台 | 精度（必填，P/D 精度不同时写 `P <精度> D <精度>`）、日期（可选，4 位 MMDD）、平台（可选：量化权重写 `(Ascend)`，BF16 / FP16 原生模型不写）；见 V-1..V-11（现役 9 条） |
| `variants.<key>.description` | Variant 的说明文字，说明一份权重是什么 | 权重来源与量化方式（必填）、适用硬件或限制、与其他 Variant 的选择提示、权重地址（必填，模型发布页一条）；≤ 300 字符，见 DV-1..DV-7 |
| `presets.<key>.label` | Preset 的展示名，标识该 Preset 的选型特征 | 可选 Scenario、可选 SLA、Nodenum（必填）、Mode（必填）、Pooling（可选，仅开池化时写后端名）、Context（必填，`<整数>K`）；段间单个空格，≤ 80 字符，见 P-1..P-9 |
| `presets.<key>.description` | Preset 的说明文字，描述实例组成与分工 | 实例规模与角色分工（必填）、并行与切分要点（必填）、与同名 Preset 的区分点（撞名时必须）；≤ 300 字符，见 DP-1..DP-6 |
| `presets.<key>.runbook` | Preset 的操作说明，两部分：部署指导 + 配置解释书 | 首行 `Measured on <硬件> with <镜像:tag>`；`## Deployment`（依赖门槛、启动前环境与端口、池化依赖与环境）；`## Config rationale`（切分理由、精度与 KV、池化理由）；不设长度上限，见 D-1..D-13、X-0..X-1 |

---

## 1.4 规则组织方式

**编号**：按字段前缀分六组，编号连续、不重排（删规则留空号）：

| 前缀 | 对象 | 规则数 | 机检脚本 |
|---|---|---|---|
| `V-` | `variants.*.label` | 9 | `label_lint.py lint_variant` |
| `DV-` | `variants.*.description` | 7 | `desc_lint.py lint_variant_desc` |
| `P-` | `presets.*.label` | 9 | `label_lint.py lint_preset` |
| `DP-` | `presets.*.description` | 6 | `desc_lint.py lint_preset_desc` |
| `D-` | `presets.*.runbook` 部署指导 | 8 | `runbook_lint.py deploy` |
| `X-` | `presets.*.runbook` 配置解释书 | 2 | `runbook_lint.py explain` |

**级别**：本规范只设一档「要求」——全部规则均可由脚本机检、违规即判不合规，没有「建议」档。规则编号命中即视为违规，不存在「可遵从也可不遵从」。

**规则结构**：每条规则由「编号 + 标题 + 【级别】+ 【描述】+ 【正例】/【反例】」构成；示例取自现网或改写自现网，合规示例必须能通过机检，违规示例必须被该编号判定（由 `examples_check.py` 与 `spec_tables_check.py` 回核）。

**正反例约定**：`【正例】` 写符合该规则的写法，`【反例】` 写违反该规则的写法并说明原因。

# 2 命名与内容规范

## 2.1 Variant.Label

### 2.1.1 格式定义与字段取值范围

格式定义：

```
variant-label = precision-part [ SP date ] [ SP "(" "Ascend" ")" ]
precision-part = precision [ SP precision ]                                  ; P、D 权重精度相同
               / "P" SP precision [ SP precision ] SP "D" SP precision [ SP precision ]   ; P、D 权重精度不同
precision      = "BF16" / "FP16" / "FP8" / "INT8" / "INT4" / "W8A8" / "W8A8C8"
               / "W4A8" / "W4A8C8" / "W4A4" / "W4A4C8" / "MXFP8" / "MXFP4" / "NVFP4" / "MXFP"
date           = 4DIGIT                     ; MMDD，MM 取 01-12，DD 取 01-31
```

格式说明：

| 项 | 规定 |
|---|---|
| 结构 | 由「精度」「日期（可选）」「平台（可选）」三个字段构成，顺序固定：精度在前、日期居中、平台在后 |
| 精度 | 全部大写；单个精度允许 1~2 个精度词并写，激活精度在前、权重精度在后（如 `W4A4 MXFP4`）；`MXFP` 仅可作为激活精度词与 `W8A8` / `W4A8` / `W4A8C8` 并写，不得单独出现。分两种情况：① P、D 节点权重精度相同 → 写一个精度（如 `W8A8 (Ascend)`）；② P、D 节点权重精度不同 → 写 `P <prefill 精度> D <decode 精度>`（如 `P W8A8 D W4A8 (Ascend)`），两段精度必须不同 |
| 日期 | 4 位 MMDD（如 `1017` 表示 10 月 17 日、`1214` 表示 12 月 14 日）；MM 与 DD 必须合法；**日期是权重文件自带的日期**（权重名 / checkpoint 版本里的 MMDD，如 `-0731`、`(1221)`），不是模型本身的发布时间，不得用 ModelScope 仓库的 `created` / 提交时间填写；同一模型存在多份权重版本（不同 Checkpoint）时必须写日期以区分，仅一份权重时可缺省 |
| 平台 | 量化权重写 `(Ascend)`，整段置于圆括号内（含义：该量化权重基于 Ascend 量化）；BF16 / FP16 原生模型不写平台段；不得写作 `ASCEND`、`910B`、`A2` 或其他形式 |
| 分隔 | 精度与日期之间、日期与平台之间、精度与平台之间各允许一个空格；不得出现 `·`、`-`、`,`、`/`、`+` 等符号 |
| 省略 | `default` Variant 可整体省略 Label；其余 Variant 必须提供 Label |

字段取值范围：

| # | 字段 | 必填 | 取值范围 | 取值依据 |
|---|---|---|---|---|
| F1 | 精度 | 必填 | ① P、D 精度相同：`BF16` `FP16` `FP8` `INT8` `INT4` `W8A8` `W8A8C8` `W4A8` `W4A8C8` `W4A4` `W4A4C8` `MXFP8` `MXFP4` `NVFP4` `MXFP`（可 1~2 词并写）② P、D 精度不同：`P <prefill 精度> D <decode 精度>`，两段各取左列精度词，且两段不相同 | ① 与 `variants.<key>.precision` 一致（如 `precision: mxfp4` → `MXFP4`，`precision: int8` → `W8A8`）② 与 prefill 角色所用 Variant 的 `precision`、decode 角色所用 Variant 的 `precision` 分别一致 |
| F2 | 日期 | 可选 | 4 位 MMDD，MM 01-12、DD 01-31（如 `1017`、`1214`） | 该份**权重文件自带的日期**（权重名 / checkpoint 版本里的 MMDD，如 `-0731`、`(1221)`）；不是模型发布时间，不得用 ModelScope 仓库的 `created` / 提交时间；同一模型存在多份权重（`model_id` 不同）时必须写 |
| F3 | 平台 | 可选 | `(Ascend)` 或省略 | 基于 Ascend 量化的权重写 `(Ascend)`；BF16 / FP16 原生模型省略平台段 |

### 2.1.2 规则

#### V-1 精度词位于首位且属于取值范围

**【级别】** 要求

**【描述】** 精度词必须位于首位，且属于 F1 取值范围；`MXFP` 单独出现判定为违规；P/D 双精度写法必须以 `P` 开头。

**【正例】** `W8A8 (Ascend)`、`P W8A8 D W4A8 (Ascend)`

**【反例】** `MXFP (Ascend)`、`W8A8 MTP 1214 (Ascend)`

#### V-2 平台字段必须写作 `(Ascend)`

**【级别】** 要求

**【描述】** 平台字段若出现，必须整段为 `(Ascend)`（含义：该量化权重基于 Ascend 量化）；BF16 / FP16 原生模型不写平台段。不得写作 `(ASCEND)`、`(910B)`、`(Ascend 910B)`、`(A2)`、`(Ascend A3)`，亦不得在括号内写入说明语句。

**【正例】** `W8A8 (Ascend)`、`BF16`

**【反例】** `W8A8 (ASCEND)`、`W4A8 (Ascend 910B)`、`W8A8 (Ascend A3)`

#### V-4 精度词必须与 Variant 的 precision 一致

**【级别】** 要求

**【描述】** 精度词必须与 `variants.<key>.precision` 一致；写 `P <精度> D <精度>` 时，两段分别与 prefill / decode 所用 Variant 的 `precision` 一致。

**【正例】** `precision: int8` → `W8A8 (Ascend)`

**【反例】** `precision: int8` 却写 `W4A8 (Ascend)`

#### V-6 不得写入硬件代际

**【级别】** 要求

**【描述】** 不得包含硬件代际（`A2` `A3` `A5` `950DT` `950PR` `8x`）；代际由 `supported_hardware` 与 `preset.hardware` 承载。

**【正例】** `W8A8 (Ascend)`

**【反例】** `W8A8 (Ascend A3)`、`W8A8 MXFP8 (950DT)`

#### V-7 一份权重只保留一条 Variant

**【级别】** 要求

**【描述】** 一条 Variant 对应一份权重：同一文件中 `model_id`（忽略大小写）与 `precision` 相同的 Variant 只允许存在一条；硬件或参数差异由 Preset 承载。

**【正例】** 同 `model_id` + 同 `precision` 只留一条 Variant

**【反例】** `ascend_w8a8_a2` 与 `ascend_w8a8_a3` 两条同权重

#### V-8 不得写入精度与日期之外的词

**【级别】** 要求

**【描述】** 除「精度 [+ 日期] (Ascend)」外不得出现其他词：`MTP` `QuaRot` `1M` `128K` `DFlash` `DSpark` `TP8` `PP2` `FP8 KV` `graph` 及 `W4A8-MTP` 一类连字符写法均不允许；日期必须是 4 位合法 MMDD，8 位日期（`20251214`）与非法日期（`1315`）判定为违规。

**【正例】** `W4A8 1214 (Ascend)`

**【反例】** `W4A8 MTP QuaRot (Ascend)`、`W8A8 20251214 (Ascend)`、`W8A8 1315 (Ascend)`

#### V-9 不得出现 `·` 及来源后缀

**【级别】** 要求

**【描述】** 不得出现 ` · ` 及其后的任何内容（来源、说明、别名）。

**【正例】** `BF16 (Ascend)`

**【反例】** `BF16 · Ascend A2 graph`

#### V-10 多份权重时必须写日期

**【级别】** 要求

**【描述】** 同一文件内同一 `precision` 存在多份权重（多条 Variant 且 `model_id` 不同）时，各条必须写日期以区分；日期取权重文件自带的日期（权重名 / checkpoint 版本里的 MMDD），不得用 ModelScope 仓库的 `created` / 提交时间凑；权重文件没有自带日期时判 V-10，并在整改清单里请发布方补日期。

**【正例】** `W8A8 1017 (Ascend)` 与 `W8A8 1214 (Ascend)`

**【反例】** 两份权重都只写 `W8A8 (Ascend)`

#### V-11 P/D 精度不同时写 `P <精度> D <精度>`

**【级别】** 要求

**【描述】** P/D 双精度写法只在 prefill 与 decode 权重精度不同时使用，必须写成 `P <精度> D <精度>`（两段都要有）；两段精度相同时必须写单精度，不得写 `P W8A8 D W8A8`。

**【正例】** `P W8A8 D W4A8 (Ascend)`

**【反例】** `P W8A8 D W8A8 (Ascend)`（同精度）、`P W8A8 (Ascend)`（缺 D 段）

### 2.1.3 Variant.Label 命名示例

合规示例（均通过 V-1..V-11）：

| Label | F1 精度 | F2 日期 | F3 平台 | 长度 |
|---|---|---|---|---|
| `BF16` | `BF16` | — | — | 4 |
| `W8A8 (Ascend)` | `W8A8` | — | `(Ascend)` | 13 |
| `W8A8 1214 (Ascend)` | `W8A8` | `1214` | `(Ascend)` | 18 |
| `P W8A8 D W4A8 (Ascend)` | `P W8A8 D W4A8` | — | `(Ascend)` | 22 |
| `P W4A8C8 MXFP8 D W8A8C8 MXFP8 (Ascend)` | `P W4A8C8 MXFP8 D W8A8C8 MXFP8` | — | `(Ascend)` | 38 |

违规示例与整改（取自现网，均须被对应编号判定）：

| 违规 Label | 违规编号 | 应写作 | 说明 |
|---|---|---|---|
| `MXFP (Ascend)` | V-1 | `W4A8 MXFP (Ascend)` | `MXFP` 不得单独出现 |
| `W8A8 (ASCEND)` | V-2 | `W8A8 (Ascend)` | 平台名大小写错误 |
| `W8A8 (local path required)` | V-2 | `W8A8 (Ascend)` | 括号内不得写说明；说明移入 Description |
| `W8A8 (Ascend A3)` | V-6 | `W8A8 (Ascend)` | 代际不得进 Variant |
| `BF16 · Ascend A2 graph` | V-6 V-9 | `BF16 (Ascend)` | 不得出现 ` · ` 后缀；graph 移入 Description |
| `W4A8 MTP QuaRot (Ascend)` | V-8 | `W4A8 (Ascend)` | 多余词移入 `extra_args` / `select.features.spec_decoding` |
| `W4A8-MTP (Ascend)` | V-8 | `W4A8 (Ascend)` | 不得使用连字符写法 |
| `W8A8 20251214 (Ascend)` | V-8 | `W8A8 1214 (Ascend)` | 日期只写 4 位 MMDD |
| `P W8A8 D W8A8 (Ascend)` | V-11 | `W8A8 (Ascend)` | P、D 精度相同，写单精度 |
| `P W8A8 (Ascend)` | V-11 | `P W8A8 D W4A8 (Ascend)` | 缺 `D <精度>` 段 |

## 2.2 Variant.Description

### 2.2.1 内容要求

内容要求：

| # | 项 | 必填 | 要求 | 例 |
|---|---|---|---|---|
| 1 | 权重来源与量化方式 | 必须 | 交代谁量化或发布、什么精度 | `ModelSlim W8A8 weights for 910B and 910C.` |
| 2 | 适用硬件或限制 | 可选 | 这份权重面向哪类设备、有无已知限制 | `… for 950DT with FP8 attention and indexer caches.` |
| 3 | 与其他 Variant 的选择提示 | 可选 | 指向 Preset 的选择方式 | `Select the preset for the desired KV cache format and topology.` |
| 4 | 权重的地址 | 必须 | 到模型发布页（如组织页 `https://www.modelscope.cn/organization/Eco-Tech?tab=model` 的模型列表）查到该权重后原样写入，**不得由 `model_id` 与 `hub` 拼接推断**；须与 `model_id` 指向同一份权重（以发布页为准）；只写一条，置于段末；无 `model_id` 的 Variant 不写 | `https://www.modelscope.cn/models/Eco-Tech/GLM-5.3-Flash-w8a8` |

### 2.2.2 规则

#### DV-1 Variant.Description 不得超过 300 字符

**【级别】** 要求

**【描述】** 长度不得超过 300 字符。

**【正例】** 162 字符的 `ModelSlim W8A8 weights for 910B and 910C. …`

**【反例】** 397 字符（把切分与层数说明写进 Description）

#### DV-2 必须交代权重来源或量化方式

**【级别】** 要求

**【描述】** 必须交代权重来源或量化方式（`ModelSlim` / `checkpoint` / `weights` / `quantiz` / 精度词 / `ModelScope` / `HuggingFace` 之一）。

**【正例】** `ModelSlim W8A8 weights for 910B and 910C. …`

**【反例】** `Two 950DT nodes with eight 96 GB devices each.`

#### DV-3 不得写入测试环境、覆盖度与验证状态

**【级别】** 要求

**【描述】** 不得写入测试环境、覆盖度或验证状态（`tested on` / `measured on` / `Coverage includes` / `verified on` / `first-party` / `port <数字>` / `nightly` / `not been tested`）——归 Runbook 部署指导（D-2..D-4）。

**【正例】** `BF16 checkpoint for one Atlas 800I A3 node; deployment steps and coverage live in the runbook. …`

**【反例】** `The Guide was tested on one Atlas 800I A3 node … Coverage includes …`

#### DV-4 不得写入命令、参数与外部链接

**【级别】** 要求

**【描述】** 不得写入命令行、参数与代码块；链接只允许权重地址（DV-7 那一条），其他链接（教程、issue、仓库文件）归 Runbook。

**【正例】** 只写权重地址 `https://www.modelscope.cn/models/Eco-Tech/GLM-5.3-Flash-w8a8`

**【反例】** `See https://github.com/vllm-project/vllm-ascend/blob/main/docs/source/tutorials/models/GLM5.3-Flash.md`

#### DV-5 不得使用相对时间词

**【级别】** 要求

**【描述】** 不得使用相对时间词。

**【正例】** `ModelSlim W8A8 weights. …`

**【反例】** `W8A8 (Ascend) weights, latest build.`

#### DV-6 不得复述 Variant.Label 的平台段

**【级别】** 要求

**【描述】** 不得复述 Label 的平台段（不得包含 `(Ascend)`）；精度词、日期不属于本规则的判定范围。

**【正例】** `ModelSlim W8A8 weights for 910B and 910C. …`

**【反例】** `W8A8 (Ascend) weights, latest build.`（复述了 Label）

#### DV-7 必须给出模型发布页地址

**【级别】** 要求

**【描述】** 必须给出权重地址：一条模型发布页链接（`https://www.modelscope.cn/models/<org>/<name>` 或 `https://huggingface.co/<org>/<name>`）；地址从发布页查到后原样写入，机检不拼地址、不比对 `model_id`，只判存在性、唯一性与链接形状；缺地址或给的不是模型发布页均判违规；无 `model_id` 的 Variant 不判。

**【正例】** 段末一条 `https://www.modelscope.cn/models/Eco-Tech/GLM-5.3-Flash-w8a8`

**【反例】** 无链接；或给的是教程链接而非模型发布页

### 2.2.3 Variant.Description 示例

合规示例：

| Variant.Description | 长度 | 命中项 |
|---|---|---|
| `ModelSlim W8A8 weights for 910B and 910C. Select the preset for the desired KV cache format and topology. https://www.modelscope.cn/models/Eco-Tech/GLM-5.3-Flash-w8a8` | 162 | 1、3、4 |
| `W8A8 checkpoint published by Eco-Tech on ModelScope; served with the Ascend quantization method. https://www.modelscope.cn/models/Eco-Tech/GLM-5.3-Flash-w8a8` | 157 | 1、4 |
| `Official BF16 checkpoint; no quantization flag is added. https://huggingface.co/zai-org/GLM-5.3-Flash` | 101 | 1、4 |
| `ModelSlim W8A8 MXFP8 weights for 950DT with FP8 attention and indexer caches. https://www.modelscope.cn/models/Eco-Tech/GLM-5.3-Flash-w8a8-mxfp8` | 144 | 1、2、4 |

违规示例与整改（取自现网，均须被对应编号判定）：

| 违规 Variant.Description | 违规编号 | 应写作 |
|---|---|---|
| `The Guide was tested on one Atlas 800I A3 node with TP4 × DP2 + EP, 8 logical devices, and port 2001. Coverage includes an image request, a GSM8K sample, full MMMU and a text benchmark.` | DV-3 DV-2 DV-7 | `BF16 checkpoint for one Atlas 800I A3 node; deployment steps and coverage live in the runbook. https://huggingface.co/zai-org/GLM-5.3-Flash` |
| `ModelSlim W8A8 weights for 910B and 910C. Select the preset for the desired KV cache format and topology.` | DV-7 | `ModelSlim W8A8 weights for 910B and 910C. Select the preset for the desired KV cache format and topology. https://www.modelscope.cn/models/Eco-Tech/GLM-5.3-Flash-w8a8` |
| `ModelSlim W8A8 weights for 910B and 910C. See https://github.com/vllm-project/vllm-ascend/blob/main/docs/source/tutorials/models/GLM5.3-Flash.md` | DV-4 DV-7 | `ModelSlim W8A8 weights for 910B and 910C. https://www.modelscope.cn/models/Eco-Tech/GLM-5.3-Flash-w8a8`（教程链接归 Runbook） |
| `ModelSlim INT4 W4A8 (4-bit weights, 8-bit activations) for a four-node Atlas 800I A2 pool, 8x Ascend 910B4 (64 GB) each, running DP4 x TP8 with expert parallelism (EP32). …`（节选，全文 397 字符） | DV-1 | `ModelSlim INT4 W4A8 weights for a four-node Atlas 800I A2 pool. https://www.modelscope.cn/models/Eco-Tech/GLM-5.3-Flash-w4a8`（切分与层数说明移入 Runbook 配置解释书） |
| `W8A8 (Ascend) weights, latest build.` | DV-5 DV-6 DV-7 | `ModelSlim W8A8 weights. https://www.modelscope.cn/models/Eco-Tech/GLM-5.3-Flash-w8a8` |

## 2.3 Preset.Label

### 2.3.1 格式定义与字段取值范围

格式定义：

```
preset-label = [ scenario SP ] [ sla SP ] nodenum SP mode [ SP pooling ] SP context
scenario     = "AgentX" / "Chat" / "Coding" / "RAG"              ; 可选：场景
sla          = "LowLatency" / "HighThroughput" / "LongContext"   ; 可选：优化目标
nodenum      = "1 node" / 1*DIGIT " nodes"                       ; 节点总数：1 node / 2 nodes / 12 nodes
mode         = "PD" / "Colocated"                                 ; P/D 分离 / P/D 混部
pooling      = "Memcache" / "MooncakeStore"                       ; 仅开启池化时出现
context      = 1*DIGIT "K"                                        ; 最大上下文长度 = --max-model-len ÷ 1024 四舍五入
SP           = %x20                                              ; 唯一允许的分隔符：单个空格
length       = 1..80 characters
```

格式说明：

| 项 | 规定 |
|---|---|
| 结构 | 由 3~6 段按固定顺序拼接：[Scenario] → [SLA] → Nodenum → Mode → [Pooling] → Context；Scenario、SLA、Pooling 为可选段，缺省时省略该段 |
| 分隔 | **只允许空格**：段间与段内均为单个空格；不得使用 `_`、`·`、`-`、`,`、`:`、`/`、括号等其他分隔符，也不得出现连续空格 |
| 大小写 | `node` / `nodes` 小写；Scenario / SLA / Mode / Pooling 为固定词（首字母大写）；Context 为数字 + 大写 `K` |
| 长度 | 不超过 80 字符 |
| 必填 | Nodenum、Mode、Context 必填；Scenario、SLA、Pooling 可选 |

字段取值范围：

| # | 字段 | 必填 | 取值范围 | 取值依据 |
|---|---|---|---|---|
| F1 | Scenario | 可选 | `AgentX` `Chat` `Coding` `RAG` | 负载类型；无对应数据字段，按实际用途选取，无法判定时缺省 |
| F2 | SLA | 可选 | `LowLatency` `HighThroughput` `LongContext` | 优化目标；无对应数据字段，按实际目标选取，无法判定时缺省 |
| F3 | Nodenum | **必填** | `1 node`；或 `n nodes`（n ≥ 2） | 节点总数 = prefill + decode 两个角色的节点数之和。角色节点数 = `roles.<role>.nodes`；该角色有 `instances` 列表且各实例独占节点时 = `nodes` × 实例数（如 2 个 P 实例、每实例 2 节点 = 4 节点）；实例同机时不乘（实例用 `--device-ids` 选卡，或 `roles.<role>.env` 用 `ASCEND_RT_VISIBLE_DEVICES` 手工选卡）；`shared_node: true` 记 1 节点；角色无 `nodes` 时按 `processes[].host` 去重计数；再退 `select.nodes`；都没有按 1 |
| F4 | Mode | **必填** | ① `PD`（P/D 分离）② `Colocated`（P/D 混部） | ① `strategy: pd_cluster` 或 `roles` 同时含 `prefill` 与 `decode` ② `roles` 无独立 prefill/decode 池 |
| F5 | Pooling | 可选 | ① `Memcache`（池化，后端 MemCache）② `MooncakeStore`（池化，后端 Mooncake Store） | `select.kv_offload: ascend_store_memcache` → `Memcache`；`ascend_store_mooncake` → `MooncakeStore`；`off` / `False` / 缺且无 `pd_launch.pool_config`、`pool_service` → 省略该段 |
| F6 | Context | **必填** | `<整数>K`，如 `130K` `256K` `1024K` | `--max-model-len` ÷ 1024 四舍五入；取值链（低 → 高）：base Recipe → 本文件 `variants.*.extra_args` → 本文件 `strategy_overrides` → `preset.args` → `roles.*.args`；都没有取 `model.context_length`；`points` 档不进（Label 取默认档，1M 档由 `points.long_context` 承载） |

镜像版本与拓扑不写入 `preset.label`：版本由 `preset.image` 与 Runbook 首行承载（见 §2.5.3），拓扑由 `roles.*` 与 Description 承载。

### 2.3.2 规则

#### P-1 只用空格作为分隔符

**【级别】** 要求

**【描述】** 分隔符只允许空格：段间与段内均为单个空格；不得使用 `_`、`·`、`-`、`,`、`:`、`/`、括号等其他分隔符，也不得出现连续空格。

**【正例】** `4 nodes PD 1024K`

**【反例】** `N4_PD_NonPooled`、`2 nodes·PD·130K`、`2 nodes␣␣PD 130K`、`2 nodes PD 130K,`（`␣` 表示一个空格：Word 会合并连续空格，故用可见记号；机检样本为 `examples_check.py` 中的 `"2 nodes  PD 130K"`，含两个 ASCII 空格）

#### P-2 Nodenum 必须等于节点总数

**【级别】** 要求

**【描述】** Nodenum 必须写作 `1 node`（单数）或 `n nodes`（n ≥ 2），且等于节点总数。

**【正例】** `4 nodes PD 1024K`（roles 2 + 2）

**【反例】** `2 nodes PD 1024K`（roles 2 + 2）

#### P-3 Mode 必须与 roles 一致

**【级别】** 要求

**【描述】** Mode 只取 `PD` 或 `Colocated`，且与 `roles` 一致。

**【正例】** `4 nodes PD 1024K`（roles 同时含 prefill 与 decode）

**【反例】** `4 nodes Colocated 1024K`（roles 是分离）、`2 nodes PD 130K`（缺 Mode）

#### P-4 Pooling 只在开池化时写后端名

**【级别】** 要求

**【描述】** Pooling 段只取 `Memcache` 或 `MooncakeStore`；不池化时不得出现该段；出现时与 `select.kv_offload` / `pd_launch` 一致。

**【正例】** `3 nodes PD Memcache 130K`

**【反例】** `2 nodes PD NonPooled 130K`、未开池化却写 `Memcache`

#### P-5 Context 必须是 `--max-model-len` 换算的 `<整数>K`

**【级别】** 要求

**【描述】** Context 必须是 `<整数>K`，整数等于 `--max-model-len` ÷ 1024 四舍五入；不得写 `1M`、`Default` 之类档名。

**【正例】** `4 nodes PD 1024K`（`--max-model-len` 1048576）

**【反例】** `2 nodes PD 1M`、`4 nodes PD 130K`（与 1048576 不符）

#### P-6 段序固定且不得重复

**【级别】** 要求

**【描述】** 段序固定 [Scenario] → [SLA] → Nodenum → Mode → [Pooling] → Context；同一段不得重复。

**【正例】** `AgentX LowLatency 4 nodes PD Memcache 1024K`

**【反例】** `LowLatency AgentX 4 nodes PD 1024K`、`4 nodes PD 1024K AgentX`、`4 nodes PD 1024K 1024K`

#### P-7 Preset.Label 不得超过 80 字符

**【级别】** 要求

**【描述】** 长度不得超过 80 字符。

**【正例】** `AgentX LowLatency 4 nodes PD Memcache 1024K`（43 字符）

**【反例】** 超过 80 字符的 Label

#### P-8 不得写入取值表之外的词

**【级别】** 要求

**【描述】** 不得出现本规范取值之外的词：硬件（`A2` `910c`）、精度词（`W8A8`）、版本号（`v0.34.0rc1`）、拓扑（`TP8` `PCP8`）、说明词（`measured`）等。

**【正例】** `4 nodes PD 1024K`

**【反例】** `A2 W8A8 2P + 2D`、`2 nodes PD 130K TP8`、`2 nodes Disaggregated 130K`

#### P-9 Scenario 与 SLA 只能取白名单值且次序固定

**【级别】** 要求

**【描述】** Scenario 与 SLA 为可选段：出现时只能取白名单值（Scenario=`AgentX` `Chat` `Coding` `RAG`；SLA=`LowLatency` `HighThroughput` `LongContext`）；Scenario 必须在 SLA 之前，可单独出现。

**【正例】** `AgentX 4 nodes PD 1024K`、`LowLatency 2 nodes PD 195K`

**【反例】** `LowLatency AgentX 4 nodes PD 1024K`（次序颠倒）、`AgentX AgentX 4 nodes PD 1024K`（重复）

**注（撞名）**：同一文件、同一硬件、同一 Label **且引用同一组 `variants`** 的两条 Preset 才算撞名；`variants` 不同不算撞名（二者由 Variant 选择区分）。撞名允许存在，依靠 `key`、`description`、`runbook` 区分。本条不适用于 Variant：同一份权重必须按 V-7 合并为一条 Variant。

### 2.3.3 Preset.Label 命名示例

合规示例（均通过 P-1..P-9）：

| Label | F1 Scenario | F2 SLA | F3 Nodenum | F4 Mode | F5 Pooling | F6 Context | 长度 |
|---|---|---|---|---|---|---|---|
| `1 node Colocated 130K` | — | — | `1 node` | `Colocated` | — | `130K` | 21 |
| `3 nodes PD Memcache 130K` | — | — | `3 nodes` | `PD` | `Memcache` | `130K` | 24 |
| `4 nodes PD 1024K` | — | — | `4 nodes` | `PD` | — | `1024K` | 16 |
| `AgentX 4 nodes PD 1024K` | `AgentX` | — | `4 nodes` | `PD` | — | `1024K` | 23 |
| `AgentX LowLatency 4 nodes PD Memcache 1024K` | `AgentX` | `LowLatency` | `4 nodes` | `PD` | `Memcache` | `1024K` | 43 |

违规示例与整改（均须被对应编号判定）：

| 违规 Label | 违规编号 | 应写作 | 说明 |
|---|---|---|---|
| `N4_PD_NonPooled` | P-1 P-2 P-3 P-5 P-8 | `4 nodes PD 1024K` | 旧 5 位写法：用 `_` 或 `·` 作分隔、Nodenum 简写、缺 Context |
| `A2 W8A8 2P + 2D` | P-8 P-2 P-3 | `2 nodes PD 130K` | 硬件、精度、节点数短语、拓扑词不进 Label |
| `2 nodes Disaggregated 130K` | P-8 P-3 | `2 nodes PD 130K` | Mode 只取 `PD` / `Colocated`（混部写 `Colocated`） |
| `2 nodes PD NonPooled 130K` | P-4 | `2 nodes PD 130K` | 不池化不写 Pooling 段；池化只取 `Memcache` / `MooncakeStore` |
| `2 nodes PD 1M` | P-8 P-5 | `2 nodes PD 1024K` | Context 写 `<整数>K`；缺 Context 段同此 |

## 2.4 Preset.Description

### 2.4.1 内容要求

内容要求：

| # | 项 | 必填 | 要求 | 例 |
|---|---|---|---|---|
| 1 | 实例规模与角色分工 | 必须 | 节点或台数、每台卡数、谁 Prefill 谁 Decode | `Four 8-NPU servers. P0 accepts Prefill requests for both PCP8 ranks.` |
| 2 | 并行与切分要点 | 必须 | TP / DP / EP / PP / PCP、单机或跨机、KV 存放位置之一 | `Each host runs one TP8 rank with MTP3.` |
| 3 | 与同名 Preset 的区分点 | 撞名时必须（同 Label 且同 `variants`） | 同名 Preset 之间的差异 | `Both roles use MTP3 without ReplaySSM.` |

### 2.4.2 规则

#### DP-1 Preset.Description 不得超过 300 字符

**【级别】** 要求

**【描述】** 长度不得超过 300 字符。

**【正例】** 110 字符的 `Four 8-NPU servers. P0 accepts Prefill requests for both PCP8 ranks. Two Decode hosts each run four TP2 ranks.`

**【反例】** 401 字符（把逐层切分写进 Description）

#### DP-2 必须交代实例规模或并行切分

**【级别】** 要求

**【描述】** 必须交代实例规模或并行切分（同句内数量词与 `node` / `host` / `server` / `NPU` / `chip` / `device` / `rank` / `worker` 同现，或出现 `TP·DP·EP·PP·PCP` 加数字）。

**【正例】** `Four 8-NPU servers. …`

**【反例】** `See the 2 nodes PD Memcache 256K preset for the KV-offloaded layout.`

#### DP-3 不得写入实测数据、排名与验证状态

**【级别】** 要求

**【描述】** 不得写入实测数据、结论性排名或验证状态（`measured` / `tok/s` / `<数字> ms` / `<数字>%` / `highest` / `lowest` / `not been tested`）——归 Runbook 配置解释书。

**【正例】** `One 910C node, TP4 with expert parallelism and FlashComm1.`

**【反例】** `TP4 with expert parallelism and FlashComm1; highest measured output rate.`

#### DP-4 不得写入命令、参数与链接

**【级别】** 要求

**【描述】** 不得写入命令行、参数、代码块与链接。

**【正例】** `Two 8-NPU hosts with Mooncake KV transfer.`

**【反例】** `Run vllm serve with --kv-transfer-config and wait for port 9081.`

#### DP-5 不得使用相对时间词

**【级别】** 要求

**【描述】** 不得使用相对时间词。

**【正例】** `One 910C host with 16 NPUs, INT8 KV cache, BF16 SSM state and MTP5.`

**【反例】** `Currently the latest configuration on one 910C host.`

#### DP-6 不得交叉引用其他 Preset 名称

**【级别】** 要求

**【描述】** 不得交叉引用其他 Preset 名称（可泛指「同模型其他档」）。

**【正例】** `KV is offloaded to Memcache; two Prefill and two Decode hosts.`

**【反例】** `See the 2 nodes PD Memcache 256K preset for the KV-offloaded layout.`

#### DP-7 P/D 分离的 Description 必须按 `Prefill:` / `Decode:` 写 topo，不得写 mPnD 记号

**【级别】** 要求

**【描述】** P/D 分离的 Preset（`roles` 同时含 `prefill` 与 `decode`）的 Description 必须写 `Prefill: <n> hosts, topo <切分>; Decode: <m> hosts, topo <切分>`：先写 Prefill 有几台 host 与其切分，再写 Decode 有几台 host 与其切分（切分按 TP → DP → PCP → PP 顺序，用 ` × ` 连接）；不得写 `2P1D`、`4P + 4D` 这类 mPnD 记号；`roles` 里没有 `tp` / `dp` / `pp` / `pcp` 时不写 topo 段（只写 `Prefill: 1 host; Decode: 1 host.`），不得用别的说法充数；同一台 host 上跑多个实例时 host 数写 1 台，实例数放括号（`Prefill: 1 host (4 instances), topo TP1`）。

**【正例】** `Prefill: 2 hosts, topo DP2 × PCP8 × TP1; Decode: 2 hosts, topo DP8 × TP2 (four per host). 910B hosts (64GB × 8 NPUs each); int8 KV cache.`

**【反例】** `2P + 2D on four hosts: two Prefill hosts with PCP8, two Decode hosts with four TP2 ranks each.`

### 2.4.3 Preset.Description 示例

合规示例：

| Preset.Description | 长度 | 命中项 |
|---|---|---|
| `Four 8-NPU servers. P0 accepts Prefill requests for both PCP8 ranks. Two Decode hosts each run four TP2 ranks.` | 110 | 1、2 |
| `Two 8-NPU 910B hosts share one API endpoint. Each host runs one TP8 rank with MTP3.` | 81 | 1、2 |
| `Single-chip deployment without expert parallelism; maximizes concurrent request processing.` | 91 | 1 |
| `One 910C host with 16 NPUs, INT8 KV cache, BF16 SSM state and MTP5.` | 65 | 1、2 |

违规示例与整改（取自现网，均须被对应编号判定）：

| 违规 Preset.Description | 违规编号 | 应写作 |
|---|---|---|
| `TP4 with expert parallelism and FlashComm1; highest measured output rate.` | DP-3 | `One 910C node, TP4 with expert parallelism and FlashComm1.` |
| `Generated Ascend Router and MooncakeConnectorV2 deployment. This path has not been tested on 910C.` | DP-2 DP-3 | `Two 910C hosts behind the Ascend Router with MooncakeConnectorV2.` |
| `One node per pool. The prefill role overrides the pool's whole-node TP8 sizing with tp 4 and pp 2, …`（节选，全文 401 字符） | DP-1 | `One node per pool: TP4 x PP2 prefill and DEP TP2 x DP4 decode.` |
| `See the 2 nodes PD Memcache 256K preset for the KV-offloaded layout.` | DP-6 DP-2 | `KV is offloaded to Memcache; two Prefill and two Decode hosts.` |
| `Run vllm serve with --kv-transfer-config and wait for port 9081.` | DP-4 DP-3 DP-2 | `Two 8-NPU hosts with Mooncake KV transfer.` |

## 2.5 Preset.Runbook

### 2.5.1 内容要求

Runbook 不设长度上限，判定标准为意思表达完整：给出启动方式或就绪判据（D-9）、配置解释书解释具体旋钮（X-1）。表达完整即可，不为凑长度写空话。同一句话在 Runbook 内只写一次，不得保留旧段原文形成重复段落（D-13）。

Runbook 由两部分构成，二级标题固定、顺序固定：

| 部分 | 二级标题（固定） | 回答的问题 | 必须包含 |
|---|---|---|---|
| 第 1 部分 部署指导 | `## Deployment` | 照做能否把服务起起来 | 依赖门槛、启动前环境与端口、池化依赖与环境（池化档） |
| 第 2 部分 配置解释书 | `## Config rationale` | 为什么如此配置、量到什么、不适用于什么 | 切分理由、精度与 KV、池化理由（池化档） |

首行 `Measured on <硬件> with <镜像:tag>` 写在 `## Deployment` 之前，不属于任何一部分。

部署指导（`## Deployment`）内容要求：

| # | 项 | 要求 | 例 |
|---|---|---|---|
| 1 | 依赖门槛 | 镜像 tag、所需库版本、额外构建或补丁 | `vllm-router >= 0.1.17` |
| 2 | 启动前环境与端口 | HCCL 端口区间、需等待的端口、启动前 `unset` 代理变量 | `P0:9081`、`9900-9903` |
| 3 | 池化依赖与环境（池化档必填） | 开启 KV 池化（`select.kv_offload` 非 `off` 或 `pd_launch.pool_config` 非空）时必须交代：池化服务的依赖门槛、池化参与节点、元数据服务与配置文件（`mmc-meta.conf` / `mmc-local.conf` 或后端等价物）、启动前环境变量、元数据服务端口、各 worker 的 DRAM/SSD 容量预留 | `mmc-meta.conf`、`MMC_LOCAL_CONFIG_PATH`、`tcp://<META>:39100`、`20GB DRAM per worker` |


配置解释书（`## Config rationale`）内容要求：

| # | 项 | 要求 | 例 |
|---|---|---|---|
| 1 | 切分理由 | P/D 形态、TP / DP / EP / PCP 的取舍（写法见 D-12）；不得提及其他 Preset 的名称（可泛指「同模型其他档」） | `Prefill: 2 hosts, topo PCP8 × PP4; Decode: 2 hosts, topo DP16 × TP2 (four per host)` |
| 2 | 精度与 KV | KV dtype、作用层、量化方式 | `both --kv-cache-dtype and --attention-config.indexer_kv_dtype are int8` |
| 3 | 池化理由（池化档必填） | 为什么池化：KV 卸载到 DRAM/SSD 的取舍、池化后端与档位（dram / ssd） | `kv_offload is ascend_store_memcache: KV is offloaded to the DRAM pool on P and D` |

### 2.5.2 规则

#### D-1 两个二级标题固定且只有两个

**【级别】** 要求

**【描述】** 必须同时包含 `## Deployment` 与 `## Config rationale`，且不得出现第三个 `##` 级标题。

**【正例】** 只有 `## Deployment` 与 `## Config rationale` 两个二级标题

**【反例】** 出现第三个 `##` 级标题（如 `## Notes`）

#### D-2 首行必须写 `Measured on <硬件> with <镜像:tag>`

**【级别】** 要求

**【描述】** 首行必须为 `Measured on <硬件> with <镜像:tag>`；镜像 tag 加不加反引号均可（机检只判首行是否以 `Measured on` 开头）。

**【正例】** 首行 `Measured on 4 x 8-NPU Atlas 800I A2 … with quay.io/ascend/vllm-ascend:v0.34.0rc1`（与 §2.5.4、§3.2 示例一致）

**【反例】** 首行直接写启动命令

#### D-3 全文必须出现硬件型号

**【级别】** 要求

**【描述】** 全文必须包含硬件型号（`910B` `910C` `950DT` `950PR` `Atlas 800I`）；硬件代际写 `910B` / `910C`，不写 `A2` / `A3`；整机名 `Atlas 800 A2` / `Atlas 800 A3` / `Atlas 800I A2` / `Atlas 800I A3` 一律保留 `A2` / `A3`（不得写成 `Atlas 800 910B` / `Atlas 800I 910C`），`950DT` / `950PR` 照写。

**【正例】** 首行含 `Atlas 800I A2`

**【反例】** 全文无任何硬件型号

#### D-4 全文必须出现镜像 tag 或版本号

**【级别】** 要求

**【描述】** 全文必须包含镜像 tag 或版本号。

**【正例】** 含 `quay.io/ascend/vllm-ascend:v0.34.0rc1`

**【反例】** 只写 `latest`

#### D-7 不得使用相对时间词

**【级别】** 要求

**【描述】** 全文不得出现相对时间词（如「最近」「上周」「目前最新」）。

**【正例】** 全文无相对时间词

**【反例】** 出现「最近」「上周」「目前最新」

#### D-9 部署指导必须给出启动方式或就绪判据

**【级别】** 要求

**【描述】** 部署指导必须给出启动方式或就绪判据：至少 1 处反引号命令或参数，或端口号。

**【正例】** 含 `P0:9081`、`9900-9903`、`unset http_proxy …`

**【反例】** 纯解释文字，无命令、无参数、无端口

#### D-10 P/D 分离必须交代 headless（或全部实例对外服务）、端口与 proxy unset

**【级别】** 要求

**【描述】** P/D 分离的 Preset（`roles` 同时含 `prefill` 与 `decode`）必须交代 headless 实例、需等待的端口、启动前 proxy `unset`。该档没有 headless 实例时（如 Prefill、Decode 各只有一个实例），写明无 headless 或写明全部实例均对外服务，并给出服务端口即可。

**【正例】** `P1 is headless (rank start 1, HTTP port unused)` + 待等端口 + `unset http_proxy …`；无 headless 时 `no headless; one Prefill instance serves on port 9081 and all 16 Decode instances serve on ports 9900-9915` + `unset http_proxy …`

**【反例】** 既未提 headless 实例（或全部实例对外服务），也未提需等待的端口

#### D-11 池化档必须交代池化依赖、参与节点、配置、端口与容量

**【级别】** 要求

**【描述】** 开启 KV 池化的 Preset（`select.kv_offload` 非 `off`，或 `pd_launch` 含 `pool_config`）的部署指导必须交代：池化服务的依赖门槛、池化参与节点、元数据服务与配置文件（`mmc-meta.conf` / `mmc-local.conf` 或后端等价物）、启动前环境变量、元数据服务端口、各 worker 的 DRAM/SSD 容量预留；配置解释书必须解释池化理由（KV 卸载到 DRAM/SSD 的取舍）。未开池化的 Preset 不判本条。

**【正例】** `Prepare the MemCache pool on the participating hosts P0, P1, D0 and D1: mmc-meta.conf on P0, mmc-local.conf on every host, 20GB DRAM per worker; start MetaService on P0 (tcp://<META>:39100)` + 配置解释书 `kv_offload is ascend_store_memcache: KV is offloaded to the DRAM pool on P0, P1, D0 and D1`

**【反例】** 池化档的部署指导只写 `Prefill serves HTTP on port 8000 …`，全文无池化配置、无池化端口、无参与节点与容量预留；配置解释书只写切分，不提 `kv_offload` 与池化理由

#### D-12 P/D 分离的 Runbook 必须按 `Prefill:` / `Decode:` 写 topo，不得写 mPnD 记号

**【级别】** 要求

**【描述】** P/D 分离的 Preset（`roles` 同时含 `prefill` 与 `decode`）的 Runbook 必须写 `Prefill: <n> hosts (P0-Px), topo <切分>; Decode: <m> hosts (D0-Dx), topo <切分>`：先写 Prefill 有几台 host 与其切分，再写 Decode 有几台 host 与其切分（切分按 TP → DP → PCP → PP 顺序，用 ` × ` 连接）；不得写 `2P1D`、`4P + 4D` 这类 mPnD 记号；`roles` 里没有 `tp` / `dp` / `pp` / `pcp` 时不写 topo 段，不得用别的说法充数；同一台 host 上跑多个实例时 host 数写 1 台。有多个测点时逐点写（`The 1M point keeps Prefill: … and switches Decode to …`）。

**【正例】** `Prefill: 4 hosts (P0-P3), topo TP8 × PP4 × DP1, one instance; Decode: 4 hosts (D0-D3), topo DP16 × TP2 (four ranks per host, 16 instances).`

**【反例】** `The split is 4P + 4D: prefill runs one TP8 PP4 engine, decode runs sixteen TP2 ranks.`

#### D-13 Runbook 内不得出现重复句子

**【级别】** 要求

**【描述】** 同一 Runbook 内，同一句话（去掉反引号与强调符、折叠连续空格、转小写、去句末标点后比对，长度 ≥ 6 个词）只允许出现一次。改写 Runbook（如把旧文扩写为 `## Deployment` 与 `## Config rationale` 两部分）时必须删除旧段原文；旧段中未被新文本覆盖的句子必须原样并入对应部分，不得同义改写——同义改写会丢掉限定词（如 `on both hosts`、`rank-by-rank`、`defaults to off`），也会被评审判成删掉了信息。

**【正例】** 旧段中的 `HIXL 9.1.0 or later discovers UB endpoints automatically on both hosts.` 并入 `## Deployment` 后，全文只出现一次

**【反例】** 全文出现两次 `Start vllm serve on both hosts and wait for port 9081.`（`## Deployment` 一次，其后残留的旧段又一次）

#### X-0 `## Config rationale` 必须有正文

**【级别】** 要求

**【描述】** 必须存在 `## Config rationale` 正文（不得只有标题）。

**【正例】** `## Config rationale` 有正文（660 字符）

**【反例】** 只有标题、无正文

#### X-1 配置解释书至少 2 处反引号参数

**【级别】** 要求

**【描述】** 配置解释书中须含至少 2 处反引号参数或环境变量（说明在解释具体旋钮）。

**【正例】** 正文含 `--kv-cache-dtype`、`kv_offload` 等 ≥2 处反引号参数

**【反例】** 正文无任何反引号参数

### 2.5.3 信息归属

同一信息只允许有一个承载位置，其他位置只可引用、不得改写：

| 信息 | 承载位置 | 其他位置的出现方式 |
|---|---|---|
| 硬件型号 | `preset.hardware` | UI 徽标与分组；Runbook 可展开为 `Atlas 800I A2`，不得出现第三种叫法 |
| 场景与 SLA | `preset.label` 的 Scenario / SLA（可选，白名单取值） | Description 可展开用途；无字段可推，缺省不写 |
| 精度 | `variants.<key>.label` | Runbook 提及时必须与之一致；Preset.Label 不写 |
| 权重版本日期 | `variants.<key>.label` 的日期字段 | 来源为权重文件自带的日期（权重名 / checkpoint 版本里的 MMDD，如 `-0731`、`(1221)`），不是模型发布时间；Preset.Label 不写 |
| 权重说明（来源、量化方式、选择提示） | `variants.<key>.description` | 配置解释书可展开理由；Label 与 Preset.Label 不写 |
| 部署形态（实例规模、角色分工、切分要点） | `presets.<key>.description` | 配置解释书写原因；Label 不写 |
| 权重来源 | `model_id` | Label 不写 |
| 权重地址 | `variants.<key>.description`（§2.2.1 第 4 项） | 从模型发布页查到后原样写入（不拼接），该段只写这一条 URL；Runbook 不复写 |
| P/D 形态 | `preset.label` 的 Mode（`PD` / `Colocated`）+ `roles.*.nodes`（以 `roles` 为准） | Description 写切分理由；Runbook 写实例部署 |
| TP / DP / EP / PP / PCP | `strategy` / `roles` / `tp` / `pcp` / `extra_args` | 配置解释书写原因；Label 不写 |
| 节点总数 | `preset.label` 的 Nodenum（`n nodes`）+ `roles.*.nodes` | Description 写实例规模；Label 写节点总数（`1 node` / `n nodes`） |
| P/D 实例 | `roles.*.instances[].engine_id` | Description 一句话交代分工 |
| 后端与特性开关 | `preset.select` | 不进 Label（卸载后端由 `select.kv_offload` 承载；是否池化进 Label 的 Pooling） |
| 是否 KV 池化 | `preset.label` 的 Pooling（`Memcache` / `MooncakeStore`，不池化不写）+ `select.kv_offload` / `pd_launch` | Description 写池化规模与后端；Label 只写后端名 |
| 上下文长度 | `preset.label` 的 Context（`<整数>K`）+ `args --max-model-len` | Description 可写上下文规模；Label 写 ÷ 1024 后的 K 值 |
| 镜像版本号 | `preset.image` | 首行 `Measured on … with <镜像:tag>` 写完整 tag（含 `-a3`/`-a5` 后缀）；`preset.label` 不写 |
| `source`、`router_port`、`env`、`args` | 机读字段本身 | 部署指导复写一份供使用者查看；修改字段必须同步修改 Runbook |
| 实测数字 | 配置解释书 | 必须带口径；未测写 `(待实测填写)` |
| 设计理由与取舍 | 配置解释书（结论）+ `preset.description`（背景） | Description 写「是什么」，解释书写「为什么」 |
| 启动步骤、端口、网卡、代理、依赖版本 | 部署指导 | Label 中不得出现 |
| 限制与未测项 | 配置解释书末段 | Description 可提前提示一句 |

### 2.5.4 Runbook 示例

合规示例（GLM-5.3-Flash · `ascend_a2_w8a8_pd`，1192 字符 = 首行与标题 169 + 部署指导 592 + 配置解释书 431；`deploy()` 与 `explain()` 均无违规）：

````text
Measured on 4 x 8-NPU Atlas 800I A2 (Prefill: 2 hosts, topo PCP8; Decode: 2 hosts, topo DP8 × TP2) with `quay.io/ascend/vllm-ascend:v0.34.0rc1`

## Deployment


Set IFACE_NAME to each host's RoCE NIC. Only P0 serves HTTP on 9081; P1 is headless
(rank start 1, HTTP port unused). The Decode supervisor shares one env across four TP2
ranks per host; for per-rank HCCL ports use the tutorial's Decode scripts and launcher
(link above). Use D0's IP as `--dp-address` on both nodes, `--dp-rank-start` 0 on D0 and
4 on D1 (the launcher passes the global rank as `$4`).

Wait for P0:9081 and ports 9900-9903 on both D0 and D1. On P0's proxy shell, run
`unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY ALL_PROXY all_proxy` before starting
the proxy on 8081.

## Config rationale

Prefill: 2 hosts, topo PCP8 (rank 0 serves, rank 1 headless); Decode: 2 hosts, topo DP8 × TP2
(four ranks per host). Each decode host runs four TP2 ranks with external DP load balancing, while prefill
keeps internal load balancing (`data_parallel_lb: internal`), so P0 accepts requests for
both PCP8 ranks and no router sits in front of prefill. `kv_offload` is off: KV stays in
HBM and prefix reuse comes from the prefix cache; a KV store would be another preset.
````

判据核对：

| 判据 | 对应内容 |
|---|---|
| D-1 | 仅有 `## Deployment` 与 `## Config rationale` 两个二级标题 |
| D-2 | 首行为 `Measured on 4 x 8-NPU Atlas 800I A2 … with quay.io/ascend/vllm-ascend:v0.34.0rc1` |
| D-3 | 首行含 `Atlas 800I A2` |
| D-4 | 首行含 `quay.io/ascend/vllm-ascend:v0.34.0rc1` |
| D-7 | 全文无相对时间词 |
| D-9 | 含反引号命令与端口：`P0:9081`、`9900-9903`、`--dp-address`、`unset http_proxy …` |
| D-10 | `P1 is headless (rank start 1, HTTP port unused)`、`unset http_proxy …` |
| D-11 | 该 Preset 未开池化（`kv_offload` 为 `off`、无 `pd_launch.pool_config`），不判 |
| D-12 | 配置解释书首句为 `Prefill: 2 hosts, topo PCP8; Decode: 2 hosts, topo DP8 × TP2`，无 mPnD 记号 |
| D-13 | 全文无重复句子（同一句话只出现一次） |
| X-0 | 有 `## Config rationale` 正文（431 字符，长度不作判据） |
| X-1 | 含 `--dp-address`、`kv_offload`、`data_parallel_lb` 等反引号参数 |

违规示例（同一 Preset 的现网原文，1051 字符纯启动说明）：

| 缺陷 | 违规编号 |
|---|---|
| 无 `## Deployment`、无 `## Config rationale` | D-1、X-0 |
| 首行不是 `Measured on …` | D-2 |
| 未写硬件型号 | D-3 |
| 未写镜像 tag | D-4 |
| 无配置解释书正文 | X-0 |

---

# 3 GLM-5.3-Flash Recipe 示例

## 3.1 示例范围

本示例以本规范为依据，为 `recipes/overlays/zai-org/GLM-5.3-Flash.yaml` 写一份完整的文本字段实现，对象为 Variant `ascend_w8a8` 与 Preset `ascend_a2_w8a8_pd`。§3.2 是**规范化改写示例**：五个文本字段按本规范撰写；机读字段以仓库 `main` 同名 Preset 为底稿做了简化（省略 `select.features`、`remove_args` / `remove_env` / `json_args`、多数 `env` 与部分 `args`），`source.revision`、`data_parallel_lb` 等取值仅作示例，实际以仓库为准。

| 字段 | 取值 | 依据 |
|---|---|---|
| `variants.ascend_w8a8.label` | `W8A8 (Ascend)` | §2.1.1，V-1..V-11（`precision: int8` 对应 F1 `W8A8`；单份权重不写日期） |
| `variants.ascend_w8a8.description` | 162 字符 | §2.2.1，DV-1..DV-7（含权重地址 `https://www.modelscope.cn/models/Eco-Tech/GLM-5.3-Flash-w8a8`） |
| `presets.ascend_a2_w8a8_pd.label` | `4 nodes PD 1024K` | §2.3.1，P-1..P-9（`roles` 2 + 2 = 4 节点 → `4 nodes`；`PD`；`kv_offload: off` → 不写 Pooling 段；`--max-model-len` 1048576 ÷ 1024 → `1024K`） |
| `presets.ascend_a2_w8a8_pd.description` | 155 字符 | §2.4.1，DP-1..DP-6 |
| `presets.ascend_a2_w8a8_pd.runbook` | 首行与标题 169 + 部署指导 579 + 配置解释书 660 = 1408 字符 | §2.5.1，D-1..D-13、X-0..X-1 |

## 3.2 完整 YAML

```yaml
variants:
  ascend_w8a8:
    label: W8A8 (Ascend)
    precision: int8
    model_id: Eco-Tech/GLM-5.3-Flash-w8a8
    supported_hardware: [ascend_910b, ascend_910c]
    description: ModelSlim W8A8 weights for 910B and 910C. Select the preset for the desired
      KV cache format and topology.
      https://www.modelscope.cn/models/Eco-Tech/GLM-5.3-Flash-w8a8

presets:
  ascend_a2_w8a8_pd:
    label: 4 nodes PD 1024K
    hardware: ascend_910b
    strategy: pd_cluster
    variants: [ascend_w8a8]
    default: true
    description: Four 8-NPU servers. Two Prefill hosts run PCP8 with internal data-parallel
      load balancing and no external router; two Decode hosts each run four TP2 ranks.
    image: quay.io/ascend/vllm-ascend:v0.34.0rc1
    router_port: 8081
    source:
      label: GLM-5.3-Flash §5.3 · A2
      href: https://github.com/vllm-project/vllm-ascend/blob/72795542f7649df3a13982e0bdff98849dc05ffc/docs/source/tutorials/models/GLM5.3-Flash.md#L1075-L1445
      revision: 72795542f7649df3a13982e0bdff98849dc05ffc
    select:
      pd_router: ascend
      pd_connector: mooncake_ascend
      frontend: python
      kv_offload: 'off'
    roles:
      prefill: {nodes: 2, parallelism: dep, data_parallel_lb: internal, tp: 1, pcp: 8, dp: 2}
      decode: {nodes: 2, parallelism: dep, data_parallel_lb: external, tp: 2, dp: 8}
    args:
      - --host
      - 0.0.0.0
      - --enable-chunked-prefill
      - --enable-prefix-caching
      - --max-model-len
      - '1048576'
      - --kv-cache-dtype
      - int8
      - --attention-config.indexer_kv_dtype
      - int8
      - --async-scheduling
    env:
      HCCL_SOCKET_IFNAME: $IFACE_NAME
      GLOO_SOCKET_IFNAME: $IFACE_NAME
      HCCL_OP_EXPANSION_MODE: AIV
      HCCL_BUFFSIZE: '1024'
      VLLM_RPC_TIMEOUT: '3600000'
    runbook: |
      Measured on 4 x 8-NPU Atlas 800I A2 (Prefill: 2 hosts, topo PCP8; Decode: 2 hosts, topo DP8 × TP2) with `quay.io/ascend/vllm-ascend:v0.34.0rc1`

      ## Deployment


      Four hosts, 8 NPU each: P0 / P1 serve prefill as one PCP8 group, D0 / D1 serve decode as four
      TP2 ranks per host. Only P0 serves HTTP on 9081; P1 is headless (rank start 1, HTTP port
      unused). The router listens on 8081 (`vllm-router >= 0.1.17`). Before `vllm serve` in each rank
      shell, take the per-rank HCCL port range from the tutorial's launcher (the launcher passes the
      global rank as `$4`).

      Wait for P0:9081, D0/D1:9900-9903 and the router on 8081. On P0's proxy shell run
      `unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY ALL_PROXY all_proxy` before starting the
      proxy.

      ## Config rationale

      Prefill: 2 hosts, topo PCP8 (rank 0 serves, rank 1 headless); Decode: 2 hosts, topo DP8 × TP2
      (four ranks per host). Prefill keeps `data_parallel_lb: internal`, so P0 accepts requests for both PCP8 ranks and no
      router sits in front of prefill; decode runs four TP2 ranks per host with
      `data_parallel_lb: external`, because TP2 keeps the KV per rank inside 64 GB while four ranks
      give the concurrency. `kv_offload` is off and `pd_connector: mooncake_ascend` carries the KV
      transfer between Prefill and Decode, so KV stays in HBM and prefix reuse comes from
      `--enable-prefix-caching`.
      Both `--kv-cache-dtype` and `--attention-config.indexer_kv_dtype` are int8 to fit the 1M
      `--max-model-len`.
```



## 3.3 判据核对

| 编号 | 判定依据 | 结果 |
|---|---|---|
| V-1 | 首位 `W8A8` 属 F1 取值范围，`MXFP` 未单独出现 | 过 |
| V-2 | 平台段整段为 `(Ascend)` | 过 |
| V-4 | 与 `precision: int8` 对应 | 过 |
| V-6 | 无 `A2` `A3` `950DT` 等代际词 | 过 |
| V-7 | 该文件内 `model_id` + `precision` 组合唯一 | 过 |
| V-8 | 精度与平台之间未插入日期之外的词（本档未写日期） | 过 |
| V-9 | 无 ` · ` 及后缀 | 过 |
| V-10 | 该文件同 `precision` 只有一条 Variant，不触发日期必填 | 过 |
| V-11 | 未用 P/D 双精度写法（该 Preset 的 P、D 用同一份权重，精度相同） | 过 |
| P-1 | 段间均为单个空格，段内无 `,` `:` `/` 括号 | 过 |
| P-2 | Nodenum `4 nodes` = `roles.prefill.nodes` 2 + `roles.decode.nodes` 2 | 过 |
| P-3 | Mode `PD`，`roles` 同时含 prefill 与 decode | 过 |
| P-4 | 未开池化（`select.kv_offload: off` 且无 `pd_launch`），未写 Pooling 段 | 过 |
| P-5 | Context `1024K` = `--max-model-len` 1048576 ÷ 1024 四舍五入 | 过 |
| P-6 | 段序 Nodenum → Mode → Context，无重复 | 过 |
| P-7 | 16 字符 ≤ 80 | 过 |
| P-8 | 无硬件、精度词、版本号、拓扑、说明词 | 过 |
| P-9 | 未写可选段 Scenario / SLA（白名单取值，可缺省） | 过 |
| DV-1 | 162 字符 ≤ 300 | 过 |
| DV-2 | 含 `ModelSlim` 与 `weights` | 过 |
| DV-3 | 无测试环境、覆盖度、验证状态 | 过 |
| DV-4 | 无命令、参数、代码块；唯一链接为权重地址 | 过 |
| DV-5 | 无相对时间词 | 过 |
| DV-6 | 不含 `(Ascend)` | 过 |
| DV-7 | 段末含模型发布页 `https://www.modelscope.cn/models/Eco-Tech/GLM-5.3-Flash-w8a8`（发布页查到，未拼接） | 过 |
| DP-1 | 155 字符 ≤ 300 | 过 |
| DP-2 | 同句含 `Two` + `hosts`、`four` + `ranks` | 过 |
| DP-3 | 无实测数据、排名、验证状态 | 过 |
| DP-4 | 无命令、参数、链接 | 过 |
| DP-5 | 无相对时间词 | 过 |
| DP-6 | 未点名其他 Preset | 过 |
| DP-7 | Description 写成 `Prefill: 2 hosts, topo …; Decode: 2 hosts, topo …`，无 mPnD 记号 | 过 |
| D-1 | 仅 `## Deployment` 与 `## Config rationale` 两个二级标题 | 过 |
| D-2 | 首行 `Measured on 4 x 8-NPU Atlas 800I A2 … with quay.io/ascend/vllm-ascend:v0.34.0rc1` | 过 |
| D-3 | 首行含 `Atlas 800I A2` | 过 |
| D-4 | 首行含 `quay.io/ascend/vllm-ascend:v0.34.0rc1` | 过 |
| D-7 | 全文无相对时间词 | 过 |
| D-9 | 含 `vllm serve`、`P0:9081`、`9900-9903`、`unset http_proxy …` | 过 |
| D-10 | `P1 is headless (rank start 1, HTTP port unused)`、`unset http_proxy …`、端口 9081 / 9900-9903 | 过 |
| D-11 | 未开池化，不判 | — |
| D-12 | 解释书写成 `Prefill: 2 hosts, topo …; Decode: 2 hosts, topo …`，无 mPnD 记号 | 过 |
| D-13 | 全文无重复句子（同一句话只出现一次） | 过 |
| X-0 | 有 `## Config rationale` 正文（660 字符） | 过 |
| X-1 | 含 `data_parallel_lb`、`pd_connector`、`--max-num-seqs` 等反引号参数 | 过 |



# 4 效力与执行

| # | 规则 | 内容 |
|---|---|---|
| 1 | 新提交强制合规 | 新增或修改的 Variant、Preset、Runbook 必须符合本规范，合入前必须通过机检 |
| 2 | 存量不适用放宽 | 本规范按目标形态制定，不为存量内容降低要求；存量内容按本规范分批整改，整改清单随规范发布 |
| 3 | 命名冲突允许 | 同一文件、同一硬件、同 Label 且同 `variants` 的两条 Preset 才算撞名，允许相同，不为此增设第 6 个字段位（见 §2.3.2 注） |
| 4 | 示例自检 | 本规范所列合规示例必须通过机检，违规示例必须被对应规则编号判定；由 `examples_check.py` 校验（114 条） |

---

# 5 版本历史

本表覆盖 v1.0 至现行版本的全部变更，按版本倒序排列；变更依据为各版快照（`_work\archive\` 下的 `_已被取代.md` / `_v*.docx` 与 `规范\_v*.docx`）与 skill `recipe-spec-authoring` 的逐轮变更记录。v1.5、v1.6、v1.7、v1.11、v2.1、v2.13、v2.14 无独立快照，内容取自相邻快照差异与 skill 变更记录。

| 版本 | 日期 | 变更 |
|---|---|---|
| v2.17 | 2026-12-27 | 日期口径收紧：§2.1.1 格式说明与 F2 取值依据、V-10、§2.5.3 信息归属均写明 `variants.label` 的日期是**权重文件自带的日期**（权重名 / checkpoint 版本里的 MMDD，如 `-0731`、`(1221)`），不是模型发布时间，不得用 ModelScope 仓库 `created` / 提交时间填写；权重文件无自带日期时判 V-10 并请发布方补 |
| v2.16 | 2026-12-27 | 新增 D-13：同一 Runbook 内不得出现重复句子（规范化后逐字相同、长度 ≥ 6 个词），改写 Runbook 时必须删除旧段原文、旧段里未被覆盖的句子原样并入对应部分、不得同义改写；§2.5.1 补一句、§2.5.4 与 §3.3 判据表加 D-13 行、§1.3 与 §1.4 规则区间与条数同步（D 组 7 → 8）、`examples_check.py` 113 → 114 条 |
| v2.15 | 2026-12-26 | 新增 DP-7 / D-12：P/D 分离的 Description 与 Runbook 必须写成 `Prefill: <n> hosts, topo <切分>; Decode: <m> hosts, topo <切分>`（切分按 TP → DP → PCP → PP，` × ` 连接），不得写 mPnD 记号（`2P1D`、`4P + 4D`）；无 `tp`/`dp`/`pp`/`pcp` 时不写 topo 段，同机多实例 host 数写 1 台；§2.5.1 切分理由例、§2.5.4、§3.2、§3.3 示例与判据同步 |
| v2.14 | 2026-12-26 | 新增 D-11：池化档（`select.kv_offload` 非 `off` 或 `pd_launch.pool_config` 非空）的部署指导必须交代池化依赖门槛、参与节点、配置/环境变量、端口与 DRAM/SSD 容量，配置解释书必须解释池化理由；§2.5.1 两张表各加第 3 行；D-3 整机名 `Atlas 800I A2` / `Atlas 800I A3` 保留 `A2` / `A3` |
| v2.13 | 2026-12-26 | 硬件型号口径：`description` 与 `runbook` 一律写 `910B` / `910C`，不写 `A2` / `A3`（D-3 描述与正例、D-2 正例、§2.2.1 / §2.4.2 / §2.5.3 / §2.5.4 / §3.2 / §3.3 的示例同步）；V-6 / P-8 的 label 代际词表不变 |
| v2.12 | 2026-12-26 | 修正评审指出的导出与口径问题：§3.2 代码块导出 Word 时保留前导缩进；P-1 连续空格反例改用可见记号 `␣` 并注明机检样本；字符数注明「含首行与标题」；§3.1 明确 §3.2 为规范化改写示例并删去解说里无来源的 KV 端口 `36000`；D-10 增补无 headless 实例时的判定口径（写明无 headless 或全部实例均对外服务）；DV-6 标题收窄为 Label 的平台段；D-2 说明镜像 tag 可带或不带反引号；补版本历史 |
| v2.11 | 2026-12-26 | Joseph 自改 docx v2.10 回传，提取差异回填 4 处：§1.4 表的 `V-` / `D-` 行去掉「（现役 …；已删，编号留空）」括注；「规则结构」句改「编号 + 标题」；「正反例约定」句删末句「规范 md 中的合规表与违规表同时是机检样本」；§1.4 表的规则数改纯数字。 |
| v2.10 | 2026-12-26 | 删标题里的括号及括注：5 个「2.x.2 规则（编号区间）」标题去括注（V / DV / P / DP / D+X 五处，标题与目录各 1 次）；V-2 标题里的 `(Ascend)` 属代码词保留。 |
| v2.9 | 2026-12-26 | 全文「条款」改「规则」（正文与目录 23 处：1.4 规则组织方式、五个规则小节标题、规则数、规则编号、规则结构、删规则留空号、§4 规则列）。 |
| v2.8 | 2026-12-26 | 目录缩进由每级 1 个全角空格改为每级 2 个（`1.1` 缩进 2 个、`2.1.1` 缩进 4 个）；导出脚本段落改 `rstrip`，保住行首全角空格。 |
| v2.7 | 2026-12-26 | 封面作者行人名之间改「、」分隔（五个人名全部用「、」）。 |
| v2.6 | 2026-12-26 | 删 `# 5 变更记录` 与 `# 6 附录`（条款速查 42 条 / 典型问题 → 条款 / 名词解释），正文止于 4 章，目录重建（H1 只剩 1 概述 / 2 命名与内容规范 / 3 示例 / 4 效力与执行）；§1.1 去「按问题反查见 §6.2」、§1.4 去「见 §5」；变更记录此后只在 skill 维护。 |
| v2.5 | 2026-12-26 | 删 V-3（长度 ≤ 48）与 V-5（有 label 必须带 `(Ascend)`）；平台段改可选（ABNF `[ SP "(" "Ascend" ")" ]`，去 `length` 行），BF16 / FP16 原生模型不写平台；V 组 11 → 9（现役 V-1、V-2、V-4、V-6..V-11）；§1.3 承载内容、§1.4 计数、§2.1.2 标题、§3.3 判据核对、附录 A 速查表同步；合规表加 `BF16` 行、违规表去 `BF16` 行与 V-5 编号。 |
| v2.4 | 2026-12-26 | 封面 `**维护**…**机检**…` 行改 `**作者**：游少甫、申春辉、谭华、李一诗、蔡庆木`，版本行补到 v2.4；目录由 `- ` 列表改为每条独立段落（空行分隔、全角空格缩进）；1.1 背景按原句改写，五个问题改 1）~5）独立段落。 |
| v2.3 | 2026-12-26 | §2.3.1「分隔」行与 ABNF 注释改为只允许空格（禁 `_` `·` `-` `,` `:` `/` 括号与连续空格），P-1 改名「只用空格作为分隔符」并补反例 `N4_PD_NonPooled`；§2.3.3 Preset.Label 示例合规 11 → 5、删取值核对示例表、违规 17 → 5；删 §3.4 机检实跑与 §5 引用文件（原 6 → 5、7 → 6，正文引用 §7.2 → §6.2、§6 → §5）。 |
| v2.2 | 2026-12-26 | §1.2 删「不适用：YAML schema 与字段语义…本规范不作要求」段；§1.3 对象定义五行按 §2 重写（必填/可选、取值形态、长度上限、对应规则编号）；§2.1.3 Variant.Label 示例合规 12 → 5 行、违规 21 → 11 行；§2.2.3 Variant.Description 违规 7 → 5 行。 |
| v2.1 | 2026-12-26 | 增加文档封面块（标题 / 版本 / 日期 / 适用字段 / 适用对象 / 维护与机检脚本）与 `# 目录`（H1–H3）；英文单词首字母大写；精简 1.1 背景。 |
| v2.0 | 2026-12-26 | 按《华为 C 语言编程规范》体例整版重排：1 概述（1.1 背景含承载分工不清与三个典型问题、1.2 目标和适用范围、1.3 对象定义、1.4 条款组织方式）→ 2 按字段分节 → 3 示例 → 4 效力与执行 → 5 引用文件 → 6 变更记录 → 7 附录（条款速查 42 条、典型问题 → 相关条款 18 行、名词解释 12 条）；条款由「编号 + 表格一行」改为逐条小节（【级别】要求 / 【描述】 / 【正例】 / 【反例】），编号与判定不变；级别明写只设「要求」一档；格式定义、示例表、§3 示例与机检实跑原样保留。 |
| v1.20 | 2026-12-25 | preset.label 段间分隔由 ` · `（空格 + 中点 + 空格）改单个空格：`[Scenario] [SLA] Nodenum Mode [Pooling] Context`（如 `4 nodes PD 1024K`）；P-1 改为「段间必须是单个空格；不得出现 `·`、连续空格、`,`、`:`、`/`、括号」，ABNF 用 `SP = %x20`；合规表与违规表换空格式并加「连续空格」反例，长度列重算；examples 106 → 107。 |
| v1.19 | 2026-12-25 | Nodenum 取值计入多实例：角色节点数 = `nodes` × `instances` 条数（实例各占独立节点；实例同机不乘；`shared_node: true` 记 1 节点）；§2.2.2 取值核对加一行；`label_lint.py` 的 `_role_nodes` / `_node_total` 按新依据计节点数。 |
| v1.18 | 2026-12-25 | 配置解释书内容要求删「调参规则」「非默认参数的理由」，剩 2 项（① 切分理由 ② 精度与 KV，编号顺延）；§2.3.1 部分表「必须包含」列同步；§3.2 示例删调参句与非默认参数说明（1699 → 1392 字符）。 |
| v1.17 | 2026-12-25 | F1 精度分两种情况：P、D 权重精度相同写单精度（`W8A8 (Ascend)`）；不同写 `P <prefill 精度> D <decode 精度>`（`P W8A8 D W4A8 (Ascend)`）；新增 V-11（P/D 写法两段齐全、两段精度不同；同精度必须写单精度）；V-1 / V-4 补 P/D 形式；variant.label 上限 32 → 48；examples 100 → 106。 |
| v1.16 | 2026-12-25 | Scenario / SLA 加回为可选段置于最前：`[Scenario] · [SLA] · Nodenum · Mode [· Pooling] · Context`（Scenario 取 `AgentX` `Chat` `Coding` `RAG`，SLA 取 `LowLatency` `HighThroughput` `LongContext`）；P-1..P-8 → P-1..P-9（新增 P-9 约束可选段白名单与次序）；examples 94 → 100。 |
| v1.15 | 2026-12-25 | preset.label 由 5 位 `Scenario_SLA_Nodenum_Mode_Pooling` 改为可读四段式 `Nodenum · Mode [· Pooling] · Context`：Nodenum 写 `1 node` / `n nodes`、Mode 改 `PD` / `Colocated`、Pooling 改可选段（只写后端名 `Memcache` / `MooncakeStore`）、新增 Context（`--max-model-len ÷ 1024` 四舍五入 + `K`，取值链 base recipe → `variants.*.extra_args` → `strategy_overrides` → `preset.args` → `roles.*.args` → `model.context_length`）；删 Scenario / SLA 与 Topology；P-1..P-11 → P-1..P-8；新增 `# 6 变更记录`。 |
| v1.14 | 2026-12-24 | 删 preset.label 的 version 位（变五位 `Scenario_SLA_Nodenum_Mode_Pooling`）：§2.2.1 删 ABNF 的 version 行与格式说明三处（结构 6 → 5 字段、段数 4~6 → 3~5、大小写/长度行同步）、P-9（version = image tag）删去留空号、P-4 / P-6 / P-7 同步；示例与判据表同步。 |
| v1.13 | 2026-12-24 | 删 D-5（日期）、D-6（链接）、D-8（证据标签）三条（编号留空不重排，现役 D-1..D-4、D-7、D-9、D-10）；部署指导内容要求 3 项 → 2 项（删「Source 与实测环境」）；2.3.3 与 §3.2 示例删 `- Date:` / `- Source:` 两行；`runbook_lint.py` 删 DATE / LINK / TWO 判定，examples 删 D-8 反例（100）。 |
| v1.12 | 2026-12-24 | DV-7 收紧：权重地址必须到模型发布页查到后原样写入，不得由 `model_id` 与 hub 拼接；DV-4 放宽为「链接只允许权重地址（DV-7 那条），其他链接（教程、issue、仓库文件）归 runbook」；P-9 的 version 取 `preset.image` tag 去平台后缀（`-a2` / `-a3` / `-a5` 及镜像变体词，如 `-a3-openeuler`）。 |
| v1.11 | 2026-12-24 | §2.1.3 内容要求新增第 4 项「权重的地址」（必须：到模型发布页查到后原样写入，不得由 `model_id` 与 hub 拼接）→ 新增 DV-7；示例与判据表加权重地址行。 |
| v1.10 | 2026-12-24 | 2.3.3 RunBook 示例删五项：`- Image:` / `- Measured by:` / `- Metric basis:` 三行、`export HCCL_*_SOCKET_PORT_RANGE` 的 bash 块（连同导语）、`Why this split wins (待实测填写)` 一行；连带 D-3 / D-4 改判全文（tag 只在首行）、D-8 五项降为两项（`Date`、`Source`）；§3.2 YAML 的 runbook 与 `references/runbook-sample-1953.md` 同步。 |
| v1.9 | 2026-12-24 | 加回 Pooling 位（`Scenario_SLA_Nodenum_Mode_Pooling_version`）并新增 P-11（Pooling 必须与池化配置一致：`select.kv_offload` 非 `off` 或 `pd_launch.pool_config` / `pool_service` 存在写 `Pooled`，两者皆无写 `NonPooled`）；P-6 / P-7 同步；examples 94 → 101。 |
| v1.8 | 2026-12-24 | 删 Pooling 字段（不进 label），preset.label 加必填 Nodenum 并新增 P-10（Nodenum 必须等于 `roles.prefill.nodes` + `roles.decode.nodes`，聚合型按 `strategy` 取 `single_node_*` 记 1）；P-2 / P-3 / P-4 / P-6 / P-7 按新字段重写。 |
| v1.7 | 2026-12-24 | 删 X-2 条款、删 runbook 内容要求项、重排 §2.3、runbook 示例 2879 → 2149 字符（v1.5 与 v1.8 之间的并发改版）。 |
| v1.6 | 2026-12-24 | preset.label 加回 Pooling 位（五位 `_` 连接）；删「数字与度量的要求」表、「数字表格式」代码块、「适用边界的写法」表，同时删 X-2 条款（`runbook_lint.py` 移除 `LIMITW` 判定，examples 删 1 条 X-2 反例 → 94）；D-1..D-10 / X-0 / X-1 未动。 |
| v1.5 | 2026-12-24 | preset.label 加 Nodenum 位（`Scenario_SLA_Nodenum_Mode_version`）；部署指导内容要求删第 4 项拓扑与实例分工、第 5 项验收方法（剩 3 项）；配置解释书删「按需取舍」与后端与 kernel、实测数据、适用边界（剩 4 项）。 |
| v1.4 | 2026-12-24 | 章节降级改号：`# 3 RunBook 内容规范` 降为 `## 2.3 preset.RunBook 内容规范`（3.1 → 2.3.1 内容要求、3.1.1 → 2.3.2 信息归属、3.2 → 2.3.3 RunBook 示例），后续章前移（4 → 3、5 → 4、6 → 5）；章 2 标题改 `# 2 Recipe Variant 与 Preset 规范`；examples 95。 |
| v1.3 | 2026-12-23 | 删 runbook 长度条款（`D-1..D-9` · `X-1..X-5` → `D-1..D-10` · `X-0..X-2`）：新增 D-8（五项证据标签 `Date` / `Image` / `Measured by` / `Source` / `Metric basis` 各出现一次）、D-9（至少 1 处反引号命令/参数或端口号），D-9 → D-10、X-3 → X-1、X-4 → X-2，X-0 保留；长度只留输出统计不作判据；撞名定义定为「同文件 + 同 hardware + 同 label + 同 variants」；examples 69 → 75。 |
| v1.2 | 2026-12-23 | preset.label 增加 Pooling 位（池化 / 非池化二值 `Pooled` / `NonPooled`）→ 新增 P-10（Pooling 必须与 `select.kv_offload` / `pd_launch.pool_config` 一致）；F4 Pooling、version 改 F5，规则 P-1..P-10；示例表改 7 列 + 取值核对 3 行 + 违规表 18 行。 |
| v1.1 | 2026-12-23 | 按 Joseph 三条意见改版：variant.label 格式定为「精度（必填）+ 日期（可选，4 位 MMDD）+ 平台（必填）」，新增 V-10（同文件同 precision 有多份权重时必须写日期）、V-8 放宽为只准「精度 [+ 日期] (Ascend)」；preset.label 加 version（新增 P-9：version = `preset.image` 的 tag）、删 KVOffload 字段（Memcache / Mooncake 归 P-2）；RunBook 部署指导与配置解释合为一章（`## Deployment` + `## Config rationale`）；examples 75 → 87。 |
| v1.0 | 2026-12-23 | 由《recipe 命令与 RunBook 协作规范》v5.0 重写为「规则定义说明书」：五部分结构（1 明确规范的目的 / 2 命名与内容规范 / 3 GLM-5.3-Flash 示例 / 4 效力与执行 / 5 引用文件）；规则编号 V-1..V-9、DV-1..DV-6、P-1..P-8、D-1..D-10、X-0..X-2；行文改「必须 / 不得 / 应 / 判定为违规」，删自查表、FAQ 与附录；examples 75。 |
