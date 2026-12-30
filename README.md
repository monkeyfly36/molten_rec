# 表格说明

当前主表：`moltenSalt.csv`

该表记录已提取文献中的合成条件与 OER 性能。文献来源包括此前已整理的 Pd-RuO2、Ca-RuO2，以及 `熔盐合成文章汇总/` 中的熔盐或熔碱 OER 文献。同一合成样品如果同时有实验室三电极和 PEMWE 测试，会拆成两行，用 `condition` 区分。同一三电极样品如果在不同电解液中测试，也按 `condition` 拆行。

文献未给出合成温度、时间、用量时，对应格子留空；用量未知时数组中的用量记为 `null`。`Overpotential` 和 `Stability` 未给出时记为 `null`，不留空。数组和 JSON 在 CSV 中以字符串保存，读取后可用 `json.loads()` 还原。

当前主表共 647 行，覆盖 110 篇文献，实验编号为 `EXP-0292` 至 `EXP-0798`。`熔盐合成文章汇总/20261230` 中新增 58 篇可提取文献；4 篇因非 OER 或未给出 OER 数据跳过，5 篇 PDF 损坏未提取。

## 列与单位

| 列名 | 含义 | 单位 / 格式 |
|---|---|---|
| `uid` | 实验编号 | 无单位 |
| `Structure` | 主体结构 | 无单位 |
| `DOI` | 文献 DOI | 无单位 |
| `Journal` | 期刊名称 | 无单位 |
| `Publication_date` | 发表年份 | 年 |
| `Application` | 反应类型 | 本表为 `OER` |
| `Base_precursor` | 基底前驱体及用量 | 一维数组 `[名称, 用量]`，用量单位 mmol |
| `Dopant_precursor` | 掺杂前驱体及用量 | 二维数组 `[[名称, 用量], ...]`，用量单位 mmol；无掺杂时为 `[]` |
| `Elements` | 参加元素 | 一维数组，如 `["Ca"]`、`["Pd"]`；无掺杂元素时为 `[]` |
| `Salt` | 熔盐及用量 | 二维数组 `[[名称, 用量], ...]`，用量单位 g |
| `Temperature` | 合成温度 | ℃ |
| `Time` | 合成时间 | min |
| `Product` | 产物名称 | 无单位 |
| `Is_pure` | 是否记为纯相 | `true` / `false` |
| `condition` | 测试条件 | JSON，见下节 |
| `Overpotential` | 活性数据 | 见下节 |
| `Stability` | 稳定性数据 | 见下节 |

## 数组示例

列名不再带单位，单位统一在本文件说明。

```text
Base_precursor = ["RuCl3•xH2O", 0.5]          # 用量单位 mmol
Dopant_precursor = [["Pd(C5H7O2)2", 0.05]]    # 用量单位 mmol
Elements = ["Pd"]                             # 参加元素
Salt = [["KNO3", 2.5]]                        # 用量单位 g
Temperature = 380                             # 单位 ℃
Time = 120                                    # 单位 min
```

若有两种盐，可写成：

```text
Salt = [["KNO3", 2.5], ["NaNO3", 1.7]]
```

升温速率不在主表中单列，记录在 `synthesis.json` 的步骤参数 `heating_rate_C_per_min` 中，单位为 ℃/min。文献未给出时记为 `null`。

前驱体用量只在文献给出 mmol，或给出明确化学式和质量且水合数明确时换算。水合数未知、只给投料比、或只给质量但无法可靠换算时，用量记为 `null`。

## condition

`condition` 为 JSON 对象，用来区分实验室三电极和工况条件。

实验室三电极：

```json
{"Platform": "Three-Electrode", "Electrolyte": "0.5M_H2SO4", "Temp_C": 25}
```

PEMWE 工况：

```json
{"Platform": "PEMWE", "Electrolyte": "Pure_Water", "Temp_C": 80}
```

| 字段 | 含义 | 单位 |
|---|---|---|
| `Platform` | 测试平台 | `Three-Electrode` 或 `PEMWE` |
| `Electrolyte` | 电解液 | 如 `0.5M_H2SO4`、`0.1M_KOH`、`Pure_Water` |
| `Temp_C` | 测试温度 | ℃ |

文献写室温时，`Temp_C` 记为 `25`。文献未给出测试温度时，`Temp_C` 记为 `null`。碱性 OER 也记入本表，电解液按原文写成如 `1M_KOH`、`0.1M_KOH`。

Pd-RuO2 文献的三电极测试写的是室温，表中按 `25` ℃ 记录。Ca-RuO2 文献未给出三电极测试温度，`Temp_C` 记为 `null`。其 PEMWE 测试温度为 `50` ℃。

## Overpotential

格式：

```text
[[电流密度, 过电位], ...]
```

| 位置 | 含义 | 单位 |
|---|---|---|
| 第 1 项 | 电流密度 | mA cm⁻² |
| 第 2 项 | 过电位 | mV |

示例：`[[10, 186]]` 表示 10 mA cm⁻² 下过电位为 186 mV。

PEMWE 行中，文献给出的是槽压，不是三电极过电位。表中仍写入 `Overpotential` 列，但数值为槽压，单位仍为 mV。例如 `[[1000, 1550]]` 表示 1000 mA cm⁻²（1 A cm⁻²）下槽压 1.55 V。

只采用正文、表格或图注中明确写出的数值。只出现在极化曲线图中、或由电位换算得到的过电位，不写入表格。文献未给出过电位或槽压数值时，`Overpotential` 记为 `null`，不留空。

## Stability

格式：

```text
[[电流密度, 时间], ...]
```

| 位置 | 含义 | 单位 |
|---|---|---|
| 第 1 项 | 电流密度 | mA cm⁻² |
| 第 2 项 | 稳定运行时间 | h |

示例：`[[10, 1000], [100, 400]]`

文献写“超过 1000 h”“超过 300 h”时，时间分别记为 `1000` 和 `300`。文献用秒给出稳定性时间时，换算成小时后写入。文献未给出长时稳定性时间，或只给出恒电位测试而未给出电流密度时，`Stability` 记为 `null`，不留空。衰减速率不写入本列。

## 空结果说明

`5% Pd-RuO2` 和 `20% Pd-RuO2` 两行保留了三电极 `condition`，`Overpotential` 和 `Stability` 都记为 `null`。原因是正文只写明通过调控 Pd 用量比较了 5%、10%、20% 样品，并指出 10% 最优；具体过电位只出现在 SI 图 S21 的未做 iR 校正极化曲线中，正文和 SI 都没有给出这两份样品的数值，也没有给出它们的长时稳定性时间。

`P-RuO2` 的 PEMWE 行、`Pd-RuO2-300` 和 `Pd-RuO2-450` 若缺少长时稳定性时间，`Stability` 同样记为 `null`。

后续文献中，对照样品或组成系列如果正文没有给出对应过电位或稳定性时间，也按同样规则记为 `null`。

## 合成步骤 JSON

`synthesis.json` 把合成过程拆成通用步骤，供后续合成方案推荐使用。同一合成样品的三电极和 PEMWE 测试合并为一条 recipe，性能放在 `measurements` 中。

每一步的结构相同：

```json
{
  "step": 1,
  "action": "mix",
  "inputs": [{"role": "base_precursor", "name": "RuCl3•xH2O", "amount": 0.5, "unit": "mmol"}],
  "params": {
    "method": "grind",
    "vessel": null,
    "atmosphere": null,
    "temperature_C": null,
    "time_min": null,
    "heating_rate_C_per_min": null,
    "heating_mode": null,
    "cooling_mode": null,
    "target": null,
    "solvent": null,
    "dry_mode": null
  }
}
```

`action` 目前包括 `mix`、`add`、`heat`、`cool`、`soak`、`wash`、`dry`、`activate`。`add` 用于补加熔盐或前驱体，`soak` 用于酸浸，`activate` 用于得到实际测试相。文献没有给出的参数记为 `null`。

Pd-RuO2 文献的 6 条方案都是同一条路线：研磨混合、刚玉舟中空气气氛加热、自然冷却至室温、去离子水洗涤、真空干燥。样品之间变化的是掺杂前驱体用量和加热温度。

Ca-RuO2 文献另有 2 条方案：RuO2-Ov 和自制 RuO2。两者都是 LiNO3 熔盐法，350 ℃ 保持 6 h，升温速率 10 ℃/min；随后酸浸、水洗和冷冻干燥。RuO2-Ov 还经过原位电化学活化。该文献未写明冷却方式。PEMWE 稳定性正文把电流密度写成 0.1 mA cm-2，图注写成 0.1 和 1 A cm-2，因此该行 `Stability` 记为 `null`。

## 文献提取目录

`reference/` 下按 DOI 分文件夹。DOI 中的 `/` 写成 `_`。每个文件夹包含：

- `main.pdf`：正文
- `si.pdf`：支持信息；该文献在汇总目录中没有 SI 时，不放此文件
- `synthesis.json`：该文献的分步骤合成方案

当前共 110 个 DOI 文件夹（含 20261230 批次）。

以下文献的 SI 文件在汇总目录中缺失，提取时只使用了正文：

- `10.1038/s41467-019-12859-2`
- `10.1021/acsanm.6c03542`
- `10.1038/s41467-025-56189-y`
- `10.1038/s41467-024-48372-4`
- `10.1038/s41467-023-35913-6`
- `10.1038/s41565-026-02255-5`
- `10.1016/j.ijhydene.2026.155534`
- `10.31635/ccschem.024.202303586`
- `10.1016/S1872-2067(23)64517-6`
- `10.1002/smll.75238`
- `10.1038/s41467-023-36833-1`
- `10.1021/acs.inorgchem.3c02866`
- `10.1039/D3TA03808D`
- `10.1021/acsanm.2c04949`
- `10.3390/molecules29040785`
- `10.1038/s41467-023-41036-9`
- `10.1016/j.electacta.2016.06.122`
- `10.1016/S1872-2067(19)63441-8`

以下 SI 文件已复制到对应文件夹，但 PDF 损坏，无法读出文本，提取时只使用了正文：

- `10.1021/jacs.5c08859`
- `10.1021/acsami.5c00773`
- `10.1021/acsmaterialslett.4c01333`

`10.1016/S1872-2067(19)63441-8` 的合成细节写在缺失的 SI 中，因此该文三行的熔盐、温度和时间留空。

## 未写入主表的文献

以下文献在 `熔盐合成文章汇总/` 中，但未新增主表行：

- `10.1002/anie.3610719`：此前已提取
- `10.1021/acs.nanolett.4c05139`：此前已提取
- `10.1002/adsc.70691`：目标反应为碱性 HER
- `10.1039/D6EE02543A`：目标反应为 HER
- `10.1016/j.jechem.2022.01.002`：目标反应为氮还原
- `10.1002/anie.202202604`：硝酸盐电还原，非 OER
- `10.1016/j.electacta.2008.07.020`：仅研究 ORR
- `10.1016/j.matchemphys.2005.04.039`：未给出 OER 测试
- `10.1016/j.jnucmat.2025.156068`：熔体导电性研究，非 OER

`20261230` 文件夹中还有 5 个正文 PDF 损坏（Elsevier 验证页），未提取，需重新下载后再补录：

- `Efficient IrO2-CeO2 composite material...`
- `Hydroxylation of IrO2 via La doping...`
- `Performance of a PEM water electrolyser using a TaC-supported...`
- `Synthesis and electrochemical properties of nano-composite IrO2 TiO2...`
- `The electrocatalytic properties of an IrO2 SnO2 catalyst...`

商业催化剂不写入主表。同一熔盐路线制备的自制对照样品保留。

## 其他文件

- `moltenSalt.json`：与主表对应的结构化记录，并列出未写入主表的文献
- `other/synthesis.json`：全部文献的分步骤合成方案
- `other/experiment.csv`：原始实验库，本表未改动该文件
- `熔盐合成文章汇总/`：本次整理的原始 PDF
