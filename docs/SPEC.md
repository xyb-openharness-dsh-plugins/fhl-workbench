# 项目规格 · 小噬宝 PhagoPal（家族性噬血细胞淋巴组织细胞增生症 FHL 工作台）v0.1

状态：无人值守草案（0 访谈 · 0 临床审核）；确认人/日期：待晨审追认。

## 服务主体与价值

已确诊家族性噬血细胞淋巴组织细胞增生症（FHL）及继发性噬血细胞综合征（HLH）的患儿家长/家庭照护者代记（+成人患者本人）：将散落的高热体温峰值记录、铁蛋白与细胞因子风暴化验单（血清铁蛋白 SF、可溶性 CD25/sCD25、白介素-6 IL-6、血常规三系减少 PLT/Hb/ANC、凝血纤维蛋白原 Fib、甘油三酯 TG 与肝功能指标）、骨髓穿刺活检噬血细胞报告与致病基因突变（PRF1/UNC13D等）报告、HLH-2004 方案化疗（VP-16/Dex/CsA）与环孢素血药浓度打卡日志、异基因造血干细胞移植（allo-HSCT）全流程阶段管理、重症感染防范就诊清单及医生原话，整理为结构化、可追溯、防混淆的医学数字工作台。在门诊前明确知晓要带哪几张单子、问哪三句话。全程坚决不出现任何“病情危重预测/你这是不是噬血/该怎么调整化疗剂量”等算法诊断或干预结论。

## 参考基准（WORKBENCH-DEV-CHECKLIST §1）

- **主视觉母题**：「治愈暖纸 Healing Paper」（主基调：温润纸色系搭配守护暖意），并支持「澄净冷青 Clinical Sage」、晨曦大字与病房低照度暗纸（Paper Twilight）。
- **结构与交互基准**：
  - 首页 Hero 与疾病概要（Disease Primer）顶栏双入口。
  - 8 项 194px 定高 3D 翻转卡（最近值、参考区间、变动方向、最近 3 次趋势迷你图、检测机构与方法）。
  - 一图秀（OneChart）：对齐小粉宝高保真渲染规范（单调三次平滑样条 `smoothPath`、梯度半径 5.2/4.6/4.0 节点、立体白色描边、悬浮 `.chart-tip` 提示、4 条网格刻度线），单点不连线，跨方法/跨医院自动断开。
  - 32 号折叠卡：骨髓穿刺活检噬血病理折叠卡、HLH-2004 化疗打卡与 allo-HSCT 阶段管理卡。
  - 视口锁高与右侧原生 AI 面板 35% 布局（遵循 9 条契约）。
  - 原型保留 `SHOW_STYLE_PICKER = true` 供动态风格切换演示。

## 页面与数据

- **一级 9 页 / 二级 21 叶子**（路由清单见 `docs/INTERACTION-DESIGN.md` 与交互原型）：
  1. 速览 `dash`（`summary` / `stage`）
  2. 化验与指标 `labs`（`cards` / `onechart` / `table`）
  3. 体温与发热 `fever`（`daily` / `cns_alert`）
  4. 骨髓活检与基因 `marrow` (`pathology` / `genetics`)
  5. 诱导化疗与用药 `meds` (`chemo` / `csa_monitor` / `targeted`)
  6. 异基因干细胞移植 `hsct` (`phases` / `chimerism` / `gvhd`)
  7. 就诊准备 `visits` (`questions` / `checklist` / `hospitals`)
  8. 报告归档 `reports` (`list` / `mineru` / `docs`)
  9. 临床研究 `clinical` (`match` / `search` / `saved`)
- **数据模型**：
  `subjects`（含 `is_demo` 标记）+ `lab_results`（四组 8 项专属建模）+ `fever_logs`（每日最高温与中枢症状排查）+ `marrow_events`（骨穿噬血活检与基因突变）+ `med_logs`（HLH-2004 化疗与环孢素血药浓度）+ `hsct_events`（干细胞移植各阶段与嵌合率随访）+ `visit_questions` + `hospitals` + `reports` + `documents` + `mind_notes` + `profile_facts` + 导入三表（`import_batches` / `import_candidates` / `import_conflicts`）+ `saved_trials` + `app_setting`；判读列 0；派生值全在读时动态计算。
- **演示数据两套**（`prototypes/v0.2/demo-data.js` 唯一源）：
  - **A 套（急重症诱导期）**：婴儿患儿，8月龄，持续高热 39.5℃，血常规三系减少，铁蛋白 12500 ng/mL，sCD25 显著升高，骨髓穿刺见吞噬成熟红细胞的组织细胞，目前正进行 HLH-2004 方案第 3 周诱导化疗（VP-16 + 地塞米松 + 环孢素），密切监测环孢素谷浓度与中性粒细胞绝对值。
  - **B 套（allo-HSCT 移植后恢复期）**：幼儿患儿，2岁，确诊为 FHL-2 型（*PRF1* 双等位致病突变），诱导化疗完全缓解后接受非血缘供者异基因造血干细胞移植（allo-HSCT），目前处于移植后 +120 天，定期监测造血嵌合率（供者嵌合率 98.5%）、铁蛋白稳定与轻度皮肤 GVHD 随访。

## 关键口径

- **核心化验四组 8 项**：
  - `ferritin_cytokine`（铁蛋白与细胞因子风暴）：血清铁蛋白 SF（ng/mL）、可溶性白介素-2 受体 sCD25（U/mL）、白介素-6 IL-6（pg/mL）。
  - `blood_coag`（血常规两系/三系与凝血）：血小板 PLT（×10^9/L）、血红蛋白 Hb（g/L）、中性粒细胞绝对值 ANC（×10^9/L）、纤维蛋白原 Fib（g/L）。
  - `metabolism_liver`（代谢与脏器损害）：甘油三酯 TG（mmol/L）、乳酸脱氢酶 LDH（U/L）、谷丙转氨酶 ALT（U/L）、总胆红素 TBil（μmol/L）。
  - `immune_function`（免疫杀伤功能）：NK 细胞杀伤活性（%）、CD107a 脱颗粒（%）。
- **可比组原则**：`method + org`（检测方法 + 检验机构 + 单位），不同检测方法绝不合并不连线。
- **私密三出口过滤**：看板摘要、档案导出、AI 面板上下文共用同一代码级过滤函数，私密记录绝不流出。
- **临床试验四段（35 号标准）**：
  1. 建档：仅已确认入库的真实字段参与匹配。
  2. 检索：按关键词/状态/阶段/地区筛选，无任何主观掺分（0 个 `%`）。
  3. 匹配：`pct = 符合 ÷ 已对照`，待确认按 0 计算，已对照 <2 不出百分数，严格四档分层与诚实三态证据链。
  4. 呈现与收藏：完整字段卡片、外链三步兜底（新标签打开 / 复制链接 / 扫码）与无副作用本地收藏。
- **MinerU 六部件闭环（18 号标准）**：
  1. 密钥 `0600` 落盘 + 后 4 位掩码回显。
  2. 导入登记。
  3. 本机抽取 E2E + 云链真实实现。
  4. 候选 `in_use=0`。
  5. 勾选核对入库 + 重复进 `import_conflicts`。
  6. 状态回显与四步接入指引。

## 验收门禁
- 六道强制门禁全部通过（`check-data-dir`、`check-trial-chain`、`check-patient-create`、`check-trial-snapshot`、`check-trial-matching`、`check-placeholder-free`，含 `--self-test` 验红）。
- 原生 AI 对话面板九条契约全部合规（`check-agent-pane-contract.mjs`）。
- 探针通过：`probe-fhl-m2.mjs`、`probe-disease-primer.mjs`、`probe-page-view.mjs`。
- 打包安装与真实宿主加载验证（`verify-desktop-load.mjs`）。
