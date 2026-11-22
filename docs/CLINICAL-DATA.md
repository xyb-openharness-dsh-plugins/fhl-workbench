# 临床数据与试验快照台账 · 小噬宝 PhagoPal（家族性噬血细胞综合征工作台）

> **0 临床审核 · 0 患者访谈**：本文件汇总结算 M1 医学证据边界与 M4 临床研究快照（`research/fhl/` 四件套）口径。

## 一、十主题医学约束摘要（依据 `docs/SOURCES-LEDGER.md` S01–S08）

| 主题 | 核心事实边界 | 产品约束（K1–K6 红线） |
| --- | --- | --- |
| **T1 定义与遗传** | 常染色体隐性遗传高致死性免疫缺陷病；因 *PRF1*(FHL2)、*UNC13D*(FHL3)、*STX11*(FHL4)、*STXBP2*(FHL5) 等基因缺陷致 CTL 与 NK 细胞穿孔素或脱颗粒功能丧失，免疫失控释放巨量炎性因子导致致命细胞因子风暴 | 照抄基因检测报告纯合/复合杂合突变原话；不自动推断致病性，不代替遗传咨询 |
| **T2 四组8项化验体系** | ① `ferritin_cytokine`（铁蛋白 SF、可溶性 CD25、IL-6）② `cbc_coag`（Hb、PLT、ANC、纤维蛋白原 Fib）③ `metabolic_organ`（甘油三酯 TG、LDH、ALT、总胆红素 TBil）④ `immune_killing`（NK 细胞活性、CD107a 脱颗粒） | 8 项定高 194px 3D 翻转卡；不同检测方法与医院分可比组，跨组不强行连线；不写“病情好转/恶化”判定列 |
| **T3 高热峰值与热型** | 持续性高热（体温 > 38.5℃ 且持续 > 7 天）为活动性核心表征，常呈弛张热或稽留热，常规抗生素治疗无效，激素与诱导化疗后体温回落具有关键监视意义 | 提供专属「高热体温与峰值记录表」，支持每日早中晚体温与退热处置流水记录；读时派生「最近一次发热体温 / 连续退热天数」 |
| **T4 骨髓象噬血现象** | 骨髓涂片或活检、淋巴结、脾脏穿刺镜下见吞噬成熟红细胞、有核红细胞、血小板或成熟中性粒细胞的活化巨噬细胞（噬血细胞）；病程早期骨髓噬血现象检出率约 60%–80%，阴性不可排除 | 单独设立「骨髓象与活检噬血记录」，记录穿刺日期、取材部位、噬血细胞检出情况及有无恶性肿瘤细胞原话，不内置诊断结论 |
| **T5 HLH-2004 诊断标准** | 诊断需满足分子遗传学确诊（致病基因突变）或 8 项临床诊断标准中至少符合 5 项（发热、脾大、血细胞减少两系/三系、高TG/低Fib、噬血现象、NK活性降低、SF≥500μg/L、sCD25≥2400U/mL） | 提供「HLH-2004 指标核对清单（对照表）」，由患者/照护者如实勾选已出报告项并附原件；**严禁内置自动确诊机，不给“确诊几率XX%”数字** |
| **T6 HLH-2004 方案诱导化疗** | 一线诱导以依托泊苷（VP-16）+ 地塞米松（Dex）为核心，配合环孢素 A（CsA）；VP-16 强力抑制过度活化的淋巴单核细胞，治疗期间伴重度骨髓抑制及感染风险 | 32 号用药折叠卡如实记录 VP-16、Dex、CsA 批号、单次剂量与给药日期，不计算推荐剂量；强化重度骨髓抑制期中性粒细胞缺乏防护提醒 |
| **T7 难治挽救与新型靶向** | 对诱导治疗 2–3 周未达应答的难治/复发 HLH，中国指南推荐 DEP / L-DEP（脂质体多柔比星+依托泊苷+甲泼尼龙+培门冬酶）方案或 JAK1/2 抑制剂芦可替尼（Ruxolitinib）、抗 IFN-γ 单抗（Emapalumab） | 专设靶向与维持用药记录，如实登记处方原话与药品监管批号；Emapalumab 中国获批状态标【待核】 |
| **T8 allo-HSCT 异基因造血干细胞移植全周期** | **FHL 患者获得长期生存的唯一根治手段**；诱导达完全/部分缓解后必须尽早衔接移植；涉及供者选择（同胞全相合/单倍体亲属/非血缘/脐带血）、预处理、回输日及植入嵌合率（Chimerism）随访 | 提供「allo-HSCT 移植全流程流水」，记录预处理起止、回输日（Day 0）、粒系/血小板植入日、供者嵌合百分比（+30d/+60d/+90d）及抗宿主病（GVHD）监测 |
| **T9 中枢累及与私密记录** | 约 30%–70% FHL 伴中枢神经系统受累（CNS-HLH，抽搐、嗜睡、脑神经麻痹、脑脊液蛋白/细胞数增高），常需鞘内注射 MTX + Dex；家属恐惧与绝望照护心理极重 | 支持记录腰穿脑脊液化验与鞘注事件；心路历程与照护压力笔记支持一键打标私密（`is_private=1`），看板摘要/导出/AI 上下文三出口绝对排除 |
| **T10 中国规范与临床试验** | 国家《第二批罕见病目录》（2023，#26）、《中国噬血细胞综合征诊断与治疗指南（2022年版）》；临床试验经 `unified-trial-mcp` 真实采集，保障研究透明 | 临床研究页按检索条件客观呈现；登记 ≠ 有效 ≠ 安全 ≠ 可入组，状态一律“登记状态，未核实” |

## 二、M4 临床试验快照事实（`research/fhl/` 四件套）

- **采集入口**：`scripts/fetch-fhl-trials-2026.mjs`（唯一入口 `unified-trial-mcp` MCP stdio，快照日期 `2026-11-22`）。
- **查询词口径**（7 个标准与扩展词）：
  1. `家族性噬血细胞淋巴组织细胞增生症`（中文标准名）
  2. `噬血细胞综合征`（中文临床常见病名）
  3. `噬血细胞性淋巴组织细胞增多症`（中文规范别名）
  4. `Hemophagocytic lymphohistiocytosis`（英文标准名）
  5. `Familial hemophagocytic lymphohistiocytosis`（英文全称）
  6. `HLH`（英文规范首字母缩写）
  7. `Emapalumab`（针对 FHL 的关键靶向生物药名）
- **实测数字**：
  - `manifest.recordCount` = `trials-2026.jsonl` 行数 = `fhl_trials_2026.sqlite` `trials` 表行数 = **241 条**（按来源：`ictrp=225`、`chinadrugtrials=8`、`ctv=8`）。
  - 标题相关命中（`/hemophagocytic|lymphohistiocytosis|hlh|emapalumab|ruxolitinib|噬血|噬血细胞/i`）= **188 条**（`relevantCount=188`）。
  - `source_statuses` 表 = **42 行**（7 个查询词 × 6 个通道）。
- **逐通道终态**：
  - `chinadrugtrials`：`SUCCESS`（中文与英文查询词均有效响应，共 8 条）
  - `ictrp`：`SUCCESS`（英文查询词成功召回 225 条；中文词 unavailable 返回 FAILED，如实记录）
  - `ctv`：`SUCCESS`（召回 8 条）
  - `xyb_chinadrugtrials_archive`：`NO_RESULTS`（本地静态归档在此疾病口径下无命中）
  - `chictr_online`：**`FAILED`**（`UPSTREAM_UNKNOWN_ERROR`，上游网络连接异常，**不算“查过”、不计入覆盖率**）
  - `chictr_pancreatic_archive`：`NEEDS_SETUP`（`PATH_MISSING`，仅胰腺癌语料覆盖）
- **四件套对账**：`research/fhl/{manifest.json, trials-2026.jsonl, fhl_trials_2026.sqlite, README.md}`；由 `node scripts/check-trial-snapshot.mjs research/fhl` 强制对账 `manifest.recordCount === jsonl 行数 === sqlite trials 行数`（241 = 241 = 241）。
- **界面三处同口径展示**：
  1. 临床研究·匹配页卡头：展示「已载 N 条 / 快照 241 条 · 相关 188 条 · 不是全库扫描」+ 快照日期 `2026-11-22`；明写「检索词命中才进池、不等于没有其他研究」。
  2. 临床研究·检索页：按关键词/状态/阶段/地区筛选，**按条件排、不掺分数（0 个 `%`）**。
  3. 设置·临床数据库 tab：逐通道展示 `sourceStatuses` 终态（`SUCCESS / NO_RESULTS / FAILED / TIMEOUT / NEEDS_SETUP`），**`FAILED`（`chictr_online`）不算“查过”、不计入覆盖率**。
- **诚实边界**：演示数据中的示例研究显式标记 `fictional: true`（不含真实可用登记号），与真实快照 `realSample` 严格分离；所有登记条目均附 `honestyNote`。
