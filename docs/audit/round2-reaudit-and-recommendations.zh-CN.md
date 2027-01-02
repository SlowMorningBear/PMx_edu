# `ClinPharm_PMx_edu` 第二轮独立复审与遗留问题修改建议

[English](round2-reaudit-and-recommendations.md) · [首轮审核建议](independent-audit-and-recommendations.zh-CN.md) · [文档目录](../README.zh-CN.md)

> **复审范围与声明：** 本文档为针对 `SlowMorningBear/ClinPharm_PMx_edu` 最新提交 `2d646b5`（PR #42 `fix/independent-audit-review` 合并后）及线上站点 `https://slowmorningbear.github.io/ClinPharm_PMx_edu/` 的第二轮只读独立复审。**本次提交未直接修改任何代码、模型方程或题库文件**，仅提供 PR #42 验收结论以及本轮新发现/遗留问题的精确坐标与修复规格。

---

## 1. 总体结论与首轮项目验收汇总

PR #42（`2ba4635..2d646b5`，共 6 次提交、涉及 202 个文件）修复质量极高：验证体系已扩展至 **66/66 套 Vitest（1,193 通过 / 1 跳过）**、**98/98 项 Python↔TS 数值对照**、**270/270 组模拟盘原型×种子压力测试**、**12/12 组跨版本战报回放（`v5.0.0/5.1.0/5.2.0`）**、**26/26 道专题作业独立复算精确**，以及 **14/14 条线上 Headless Chrome EN/ZH 路由零报错、零中文泄漏**。

| 首轮项目 | 验收结论 | 复核摘要 |
| --- | :---: | --- |
| **MAJOR-1**（C12 器官损 `fu` 反馈） | **PASS** | 按 Benet & Hoener (2002) 低提取率原理重构（`biologicsSpecialPop.ts:544-546`：`unboundAucRatio = 1 / retainedUnboundCl`、`totalAucRatio = unboundAucRatio / sc.fuRatio`），`fe=0.2, fu 0.05→0.10` Child-Pugh C 得 `2.56× / 1.28×`，并清晰区隔 CSR 实测值与前向机理预测（`C12/C112/C23/C33`）。 |
| **MAJOR-2**（C37 FIH 起始剂量） | **PASS** | 移除人源 `EC20` 重复除以亲和力比 $r$ 的缺陷（`frontierAndFih.ts:527-535`），消除 `r=1` 与肿瘤安全熔断矛盾，生物药 MABEL 改用中央室 `v1_L`（默认 `3 L` → `45.0 µg`），并新增 `<dl data-fih-comparison>` 亚像素可读柱条。 |
| **MAJOR-3**（模拟盘 Stage 3 CL 与 `CWRES`） | **PASS** | 改为共享房室方程 `cohortConcentration` 与一阶对数误差解析灵敏度 `clearanceSensitivity(t, k, ka)`（`campaignEngine.ts:343-405, 1821-1848`）。`CD3_TCE` 勾选正确协变量后 $\sum r^2$ 由 `782.4 → 243.9`（`ΔOFV = -508.76`，`t=1h` 残差 `-0.67`，消除 `+2.36` 畸变）。 |
| **MAJOR-4**（Stage 3 `matchesCause`） | **PASS** | `WEIGHT_OR_RENAL_CL_SHIFT` 在 `v5.2.0` 严格要求 `includeRenalOrWeightCl`（`campaignEngine.ts:1765-1768`），`ANTIMICROBIAL_PKPD` ICU ARC 验证通过。 |
| **MAJOR-5**（C13 PROTAC `cooperativityAlpha`） | **PARTIAL** | `cooperativityAlpha` 已激活并移除错误 `√α` 表述，**但分子中引入变量 `kdE3_nM` 导致新的 Major 热力学反向单调回归（见下节 `R2-MAJOR-1`）**。 |
| **MINOR-1..6** | **PASS (6/6)** | `ALPHA_RLT` `kBq/kg` & `Gy(RBE)` 毒理表；`QC-03`（`18 h`）/`QC-04`（`4.9 L/h`）；Stage 6 中等 `fm` DDI 分支；`C06/C15` 动态坐标轴；`C21` 非 96 约数谷值捕获；`. AtQ24H` 补空格。 |
| **首轮双语、证据指纹与离线表单** | **PASS (全部)** | `C92`（`drug tolerance`）、11 处 `organ impairment`、8 处 `moderate inhibitor/inducer`、14 处 `poor/ultrarapid metabolizer`、133 处 `waiver`、机翻腔、英文主选项长度平衡（`+18.5% → +0.6%`，最长项命中 `25.4%`）、`C18/C20`/7 处标题同步、离线评阅英文化（`docs/teaching/*.md` 0 中文泄漏）、238/238 审计台账中文化（线上 `15,960` 汉字）、`library/evidence/versions.json` 刷新（`0` `Review pending` 告警）。 |

---

## 2. 本轮新发现与遗留待修正问题（精确坐标与修改规格）

### 2.1 Major 级问题（P0 / P1 优先修改）

#### [R2-MAJOR-1 · P0 · PR #42 新引入回归] C13 PROTAC 公式弱化 E3 亲和力（增大 `kdE3_nM`）反而单调提升降解与催化驱动力
- **精确位置：**
  - `web/src/engine/pkpd/biologicsSpecialPop.ts:624-628`（`simulateProtacDegrader`）
  - `web/src/components/simulators/ProtacDegraderSimulator.tsx:80-85, 186`（`kdE3_nM` 滑块 `50–600 nM` 及 `PlotMath`）
  - `library/cases/C13-protac-degrader-hook-mist.json:226`（`mrgsolve` 代码片段）
- **根因分析：**
  PR #42 采用：
  $$S(C) = \alpha \frac{C}{K_T + C} \cdot \frac{K_E}{K_E + C}, \qquad H(C) = \frac{S(C)}{1 + S(C)}$$
  对 $K_E$ 求偏导得 $\frac{\partial S}{\partial K_E} = \alpha \frac{C}{K_T + C} \cdot \frac{C}{(K_E + C)^2} > 0$（对一切 $C > 0$）：
  1. **非物理零结合极限：** 当 $K_E \to \infty$（完全不结合 E3 连接酶）时，$\lim_{K_E \to \infty} S(C) = \alpha \frac{C}{K_T + C} > 0$，反而产生最强降解且钩状效应消失。
  2. **滑块物理方向反转：** 将 `kdE3_nM` 从 `50 → 250 → 600 nM` 削弱 12 倍时，峰值催化驱动 $100 H(C_*)$ 反由 **`79.3% → 84.7% → 86.3%`** 单调上升。
- **零破坏修复方案与验收标准：**
  将分子中的变量 $K_E$ 改为固定胞内 E3 参考尺度常量 $E_0 = 250\text{ nM}$（与默认 `kdE3 = 250 nM` 精确重合）：
  $$S(C) = \frac{\alpha \, E_0 \, C}{(K_T + C)(K_E + C)}, \qquad E_0 = 250\text{ nM}$$
  - 默认预设（`kdE3 = 250 nM`）结果 **100% 不变**（峰值 `84.7%`、`168 h` 活性 `70.1%`、残余靶蛋白 `4.6%`）；
  - 钩状最优浓度仍为 $C_* = \sqrt{K_T K_E}$，恢复 $K_T \leftrightarrow K_E$ 对称性；
  - `kdE3` 从 `50 → 250 → 600 nM` 时峰值驱动单调下降（**`95.0% → 84.7% → 72.3%`**），且 $\lim_{K_E\to\infty} S(C) = 0$。
  - 同步更新 `ProtacDegraderSimulator.tsx:186`（中英 `PlotMath`）、`C13` `mrgsolve`（`E0 = 250.0`）、`scripts/verify_math_models.py`，并在 `tests/pkpdEngine.test.ts` 新增 `kdE3_nM` 单调性单元测试。

---

#### [R2-MAJOR-2 · P0 · 中文生物分析术语错误] 中文原稿 18 处将 ADA 检测“药物耐受性 (`drug tolerance`)”误写作“耐药性”
- **根因说明：** 英文版这 18 处均已正确译作 `drug tolerance` / `drug-tolerant ADA assay`，但中文原稿仍写作“耐药性”（中文里“耐药性”专指肿瘤/病原体 *drug resistance*，免疫原性检测抗游离药物干扰能力须写作 **`药物耐受性` / `高药物耐受`**）。
- **全部 18 处精确坐标（分布于 8 份中文案例 JSON）：**
  1. `C01` · `programDossier.lifecycleIssues.1.miniDecision.options.1.label`（`耐药性 ADA` → `高药物耐受 ADA`）
  2. `C01` · `programDossier.lifecycleIssues.1.miniDecision.options.1.rationaleZh`（`高耐药性 ADA（acid dissociation）` → `高药物耐受 ADA（酸解离）`）
  3. `C07` · `programDossier.lifecycleIssues.3.triggerContextZh`（`高耐药性亲和捕获洗脱（ACE）ADA 检测法` → `高药物耐受亲和捕获洗脱（ACE）ADA 检测法`）
  4. `C07` · `programDossier.lifecycleIssues.3.miniDecision.promptZh`（`高耐药性 ACE 检测法` → `高药物耐受 ACE 检测法`）
  5. `C07` · `programDossier.lifecycleIssues.3.miniDecision.options.0.label`（`低耐药性 ADA 方法` → `低药物耐受 ADA 方法`）
  6. `C07` · `programDossier.lifecycleIssues.3.miniDecision.options.1.label`（`方法学耐药性跨试验差异说明` → `方法学药物耐受性跨试验差异说明`）
  7. `C07` · `programDossier.lifecycleIssues.3.crossFunctionalAlignmentZh`（`方法耐药性差异` → `方法药物耐受性差异`）
  8. `C07` · `programDossier.studyDesignBlueprint.pkSamplingAndBioanalysisZh`（`高耐药性 ACE-ECL ADA/NAb 检测（耐药性 ≥250 µg/mL）` → `高药物耐受 ACE-ECL ADA/NAb 检测（药物耐受性 ≥250 µg/mL）`）
  9. `C45` · `programDossier.lifecycleIssues.2.provenanceBasisZh`（`独立、高耐药性` → `独立、高药物耐受`）
  10. `C50` · `programDossier.lifecycleIssues.2.modelingLeverage.residualRiskZh`（`高耐药性检测` → `高药物耐受检测`）
  11. `C50` · `programDossier.middStrategyMatrix.0.dataInputsAndAssumptionsZh`（`高耐药性 ADA` → `高药物耐受 ADA`）
  12. `C50` · `programDossier.studyDesignBlueprint.pkSamplingAndBioanalysisZh`（`高耐药性 ACE-ADA/NAb` → `高药物耐受 ACE-ADA/NAb`）
  13. `C51` · `programDossier.studyDesignBlueprint.pkSamplingAndBioanalysisZh`（`高耐药性 ADA` → `高药物耐受 ADA`）
  14. `C53` · `programDossier.lifecycleIssues.3.modelingLeverage.residualRiskZh`（`ADA 检测灵敏度/耐药性` → `ADA 检测灵敏度/药物耐受性`）
  15. `C88` · `programDossier.lifecycleIssues.1.modelingLeverage.residualRiskZh`（`高耐药性酸解离 ADA 检测法` → `高药物耐受酸解离 ADA 检测法`）
  16. `C88` · `programDossier.lifecycleIssues.1.miniDecision.options.0.rationaleZh`（`ADA 检测的耐药性` → `ADA 检测的药物耐受性`）
  17. `C90` · `act3Quantitative.formulas.1.title`（`ADA 方法耐药性与采样时间` → `ADA 方法药物耐受性与采样时间`）
  18. `C90` · `programDossier.studyDesignBlueprint.timelineAndCostImpactZh`（`检测耐药性` → `检测药物耐受性`）
- **验收标准：** 在 `tests/clinicalTerms.test.ts` 新增中文门禁规则，禁止在 ADA/NAb/ACE/ECL/生物分析语境中出现“耐药性”，并同步刷新上述 8 个案例的 `sourceHash` 与 `library/evidence/versions.json`。

---

#### [R2-MAJOR-3 · P1 · 教学盲审偏倚] 全部 472 题 `programDossier` 子议题选项在中英文下均存在严重长度偏移
- **精确位置：** 全部 118 份案例（ZH & EN）中的 `programDossier.lifecycleIssues[].miniDecision.options[].label`（共 472 道三选一盲审题，随机基准 `33.3%`）。
- **实测数据：**
  - **ZH：** `OPTIMAL` 均值 **`84.8` 字** vs 干扰项 **`49.5` 字**（**`+71.3%`**）；盲选最长项命中 **`354 / 472 (75.0%)`**。
  - **EN：** `OPTIMAL` 均值 **`248.8` 字符** vs 干扰项 **`160.8` 字符**（**`+54.8%`**）；盲选最长项命中 **`330 / 472 (69.9%)`**。
- **修改建议与验收标准：** 精简冗长的最优选项并充实单薄干扰项的定量/操作细节，将中英文子议题平均长度差收敛至 `±15%` 内、最长项命中率压至 `<45%`，并纳入 `tests/clinicalTerms.test.ts` 回归测试。

---

### 2.2 Minor 级清理与维护（P2 优先级）

#### [R2-MINOR-1] 英文版二层中式直译清理（共 24 处精确坐标）
1. **`human experiment`（2 处，不符临床合规用语）：**
   - `C114` · `act5Playbook.talkingPoints.0.whyItWorksZh` → **`clinical [14C] AME study`**
   - `C114` · `programDossier.lifecycleIssues.0.downstreamCascadeZh` → **`clinical mass-balance study`**
2. **`drug concentration in blood`（10 处，`血药浓度` 字面直译易与全血混淆，建议按基质改为 `plasma concentration` 或单抗 `serum concentration`）：**
   - `C23` `lifecycleIssues.0.miniDecision.options.1.label`、`C28` `lifecycleIssues.3.quantitativeDesignSpecZh`（单抗 `serum`）、`C30` `lifecycleIssues.1.modelingLeverage.residualRiskZh`、`C47` `lifecycleIssues.0.triggerContextZh`、`C52` `lifecycleIssues.1.modelingLeverage.residualRiskZh`、`C69` `lifecycleIssues.0.miniDecision.options.2.label`、`C72` `lifecycleIssues.3.triggerContextZh`、`C89` `lifecycleIssues.0.triggerContextZh`（单抗 `serum`）、`C95` `middStrategyMatrix.2.dataInputsAndAssumptionsZh`、`C98` `middStrategyMatrix.0.dataInputsAndAssumptionsZh`。
3. **口语与热词直译（12 处）：**
   - `C86` · `lifecycleIssues.0.miniDecision.options.2.rationaleZh`：`pain point of backfilling and grabbing people` → **`enrollment competition between backfill and escalation cohorts`**
   - `C56` · `lifecycleIssues.0.miniDecision.options.2.rationaleZh`：`Daily blood drawing` → **`Daily blood sampling`** / **`Daily phlebotomy`**
   - 其余 9 处 `pain point`（`C19` `lifecycleIssues.3.provenanceBasisZh`、`C27` `lifecycleIssues.2.provenanceBasisZh`、`C49` `lifecycleIssues.1.provenanceBasisZh`、`C71` `act5Playbook.talkingPoints.2.pitfallToAvoidZh`、`C87` `lifecycleIssues.2.provenanceBasisZh`、`C88` `lifecycleIssues.1.provenanceBasisZh`、`C89` `lifecycleIssues.0.provenanceBasisZh`、`C96` `lifecycleIssues.3.miniDecision.options.0.rationaleZh`、`C117` `lifecycleIssues.3.provenanceBasisZh`）→ 改为 **`challenge` / `bottleneck` / `review issue`**。

#### [R2-MINOR-2] 更新或归档 `docs/audit/` 中已解决的历史待办
- `docs/audit/independent-audit-and-recommendations.md` 与 `.zh-CN.md` 仍显示首轮待办未勾选并引用旧计数（`1,147/1,148`、`93/93`）。建议完成本轮修改后一并标注已闭环或归档。

#### [R2-MINOR-3 · Advisory] `simulateTmddQssSink` 内部布尔变量名语义倒置
- `web/src/engine/pkpd/bridgingSpecialtyPkpd.ts:389, 446`：`sinkDepleted: troughOcc < 85` 名称与药理含义相反（仅影响 KPI 卡片颜色，无前端文案错误）。

---

## 3. 第二轮修补勾选清单

- [ ] **修复 `R2-MAJOR-1`（P0）：** `biologicsSpecialPop.ts:624-628` 分子改用固定参考尺度 `E0 = 250 nM`，同步 `ProtacDegraderSimulator.tsx:186`、`C13` `mrgsolve`、`verify_math_models.py` 与单调性单测。
- [ ] **修复 `R2-MAJOR-2`（P0）：** 批量修正 8 份中文案例中 18 处 ADA `耐药性` → `药物耐受性` / `高药物耐受`，写入 `tests/clinicalTerms.test.ts` 并刷新哈希与证据指纹。
- [ ] **修复 `R2-MAJOR-3`（P1）：** 平衡 472 题 `programDossier` 子议题中英选项长度至均值差 `±15%` 内、最长项命中 `<45%`，写入 `tests/clinicalTerms.test.ts`。
- [ ] **修复 `R2-MINOR-1..2`（P2）：** 清理 24 处英文二层直译，并在完成后将 `docs/audit/` 历史清单标记为已闭环。
