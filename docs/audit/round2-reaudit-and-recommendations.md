# Round 2 Independent Scientific, Mathematical & Bilingual Re-Audit Recommendations

[中文版](round2-reaudit-and-recommendations.zh-CN.md) · [Round 1 Audit](independent-audit-and-recommendations.md) · [Documentation](../README.md)

> **Audit Scope & Status:** Independent read-only Round 2 re-audit of `SlowMorningBear/ClinPharm_PMx_edu` at commit `2d646b5` (post PR #42 `fix/independent-audit-review`) and live production site `https://slowmorningbear.github.io/ClinPharm_PMx_edu/`. **No source code, model equations, or library JSON files were modified in this commit**—this document records verification verdicts for every Round 1 item and exact coordinates/specifications for the remaining & newly discovered Round 2 items.

---

## 1. Executive Summary & Round 1 Verification Verdicts

PR #42 (`2ba4635..2d646b5`, 6 commits, 202 files) resolved nearly every Round 1 audit finding cleanly and raised verification coverage to **66/66 Vitest files (1,193 passed, 1 skipped for `scikit-learn`)**, **98/98 Python ↔ TypeScript numerical cross-checks**, **270/270 Campaign Stage 3 archetype × seed stress runs clean**, **12/12 multi-version replay round-trips (`v5.0.0 / v5.1.0 / v5.2.0`)**, **26/26 course assignments independently verified mathematically exact**, and **14/14 live Headless Chrome EN/ZH routes clean (0 console/page errors, 0 CJK leaks in EN)**.

| Round 1 Item | Verdict | Verification Summary |
| --- | :---: | --- |
| **MAJOR-1** (`C12` Organ Impairment `fu` feedback) | **PASS** | Refactored to Benet & Hoener (2002) low-ER oral model (`biologicsSpecialPop.ts:544-546`: `unboundAucRatio = 1 / retainedUnboundCl`, `totalAucRatio = unboundAucRatio / sc.fuRatio`; `fe=0.2, fu 0.05→0.10` Child-Pugh C gives `2.56×` unbound / `1.28×` total). Reconciled CSR observed vs forward prediction across `C12, C112, C23, C33`. |
| **MAJOR-2** (`C37` FIH Starting Dose Translator) | **PASS** | Removed double-penalization of human `EC20` (`frontierAndFih.ts:527-535`), resolved `r = 1` vs `ONCOLOGY_ICH_S9` override contradiction, added central volume `v1_L` (`3 L` default → `45.0 µg` for 150 kDa mAb at `EC20 = 0.1 nM`), and added `<dl data-fih-comparison>` legible sub-pixel bars. |
| **MAJOR-3** (Campaign Stage 3 CL & `CWRES`) | **PASS** | Recomputes exact compartmental `cohortConcentration` + analytical `clearanceSensitivity(t, k, ka)` log-error propagation (`campaignEngine.ts:343-405, 1821-1848`). On `CD3_TCE`, solving covariates drops `∑r²` from `782.4 → 243.9` (`ΔOFV = -508.76`, `t=1h` residual `-0.67`, eliminating `+2.36` artifact). |
| **MAJOR-4** (Campaign Stage 3 `matchesCause`) | **PASS** | `WEIGHT_OR_RENAL_CL_SHIFT` now requires `includeRenalOrWeightCl` in `v5.2.0` (`campaignEngine.ts:1765-1768`); verified on `ANTIMICROBIAL_PKPD` Cohort B ICU ARC. |
| **MAJOR-5** (`C13` PROTAC `cooperativityAlpha`) | **PARTIAL** | `cooperativityAlpha` is now active and removes the erroneous `√α` note, **but placing variable `kdE3_nM` in the numerator introduces a new Major thermodynamic defect (`R2-MAJOR-1` below)**. |
| **MINOR-1..6** | **PASS (6/6)** | `ALPHA_RLT` Stage 1 `kBq/kg` & `Gy(RBE)` table; `QC-03` (`18 h`) / `QC-04` (`4.9 L/h`); Stage 6 moderate-`fm` (`0.10 ≤ fm < 0.45`) DDI branch; dynamic chart axes on `C06` & `C15`; `C21` non-divisor trough capture (`troughTime_hr`); `. AtQ24H` spacing fixed. |
| **Round 1 Bilingual, Evidence & Offline Forms** | **PASS (All)** | `C92` (`drug tolerance`), 11 `organ impairment`, 8 `moderate inhibitor/inducer`, 14 `poor/ultrarapid metabolizer`, 133 `waiver`, calques, EN main option balance (`+18.5% → +0.6%`, longest-option win rate `25.4%`), `C18/C20`/7 title parities, EN offline worksheets/reviewer forms (`0` CJK leaks in `docs/teaching/*.md`), 238/238 localized Chinese audit ledger (`15,960` live CJK chars), and refreshed `library/evidence/versions.json` (`0` `Review pending` warnings). |

---

## 2. Residual & Newly Discovered Issues Requiring Modification

### 2.1 MAJOR Findings (P0 / P1 Priority)

#### R2-MAJOR-1 [P0 · Regression in PR #42] — `C13` PROTAC Formula Makes Weakening E3 Affinity Strictly *Increase* Degradation (Unphysical $K_E \to \infty$ Limit)
- **Exact Locations:**
  - `web/src/engine/pkpd/biologicsSpecialPop.ts:624-628` (`simulateProtacDegrader`)
  - `web/src/components/simulators/ProtacDegraderSimulator.tsx:80-85, 186` (`kdE3_nM` slider `50–600 nM` & `PlotMath`)
  - `library/cases/C13-protac-degrader-hook-mist.json:226` (`mrgsolve` snippet)
- **Root Cause:**
  PR #42 parameterized the ternary signal as:
  $$S(C) = \alpha \frac{C}{K_T + C} \cdot \frac{K_E}{K_E + C}, \qquad H(C) = \frac{S(C)}{1 + S(C)}$$
  Differentiating with respect to the E3 ligase dissociation constant $K_E$:
  $$\frac{\partial S(C)}{\partial K_E} = \alpha \frac{C}{K_T + C} \cdot \frac{C}{(K_E + C)^2} > 0 \quad \text{for ALL } C > 0$$
  Putting variable $K_E$ in the numerator implicitly locks intracellular E3 concentration to $E_0 \equiv K_E$, causing two unphysical behaviors:
  1. **Zero-binding limit:** $\lim_{K_E \to \infty} S(C) = \alpha \frac{C}{K_T + C} > 0$ — completely abolishing E3 binding produces the **highest possible degradation** and removes the hook effect.
  2. **Inverted `kdE3_nM` slider physics (`50–600 nM`):** Weakening E3 binding 12× (`50 → 250 → 600 nM`) strictly **increases** peak catalytic drive $100 H(C_*)$ from **`79.3% → 84.7% → 86.3%`** (and even at `2 mg` fasted, pushing `kdE3` to `1,000,000 nM` increases degradation from `95.5% → 95.6%` instead of dropping to `0%`).
- **Zero-Churn Exact Remediation:**
  Replace the variable $K_E$ in the numerator with a fixed intracellular E3 reference scale $E_0 = 250\text{ nM}$ (matching the default `kdE3 = 250 nM` preset identically!):
  $$S(C) = \frac{\alpha \, E_0 \, C}{(K_T + C)(K_E + C)}, \qquad E_0 = 250\text{ nM}$$
  - **Acceptance Criteria:**
    - Default preset (`kdE3 = 250 nM`) stays **100% numerically identical** (`peak = 84.7%`, `168 h` activity `70.1%`, `168 h` remaining `4.6%`).
    - Hook optimum remains exactly $C_* = \sqrt{K_T K_E}$ with exact $K_T \leftrightarrow K_E$ symmetry.
    - Weakening `kdE3_nM` (`50 → 250 → 600 nM`) reduces peak drive monotonically (**`95.0% → 84.7% → 72.3%`**), and $\lim_{K_E \to \infty} S(C) = 0$.
    - Update `biologicsSpecialPop.ts:624-628`, `ProtacDegraderSimulator.tsx:186` (`PlotMath` EN & ZH), `C13` `mrgsolve` snippet (`E0 = 250.0`), `scripts/verify_math_models.py`, and add a monotonicity unit test in `tests/pkpdEngine.test.ts`.

---

#### R2-MAJOR-2 [P0 · Chinese Bioanalytical Terminology Error] — 18 Occurrences of `耐药性` (Drug Resistance) Used for ADA Assay Drug Tolerance (`药物耐受性`) in Chinese Canonical Cases
- **Root Cause:**
  The English translations of these 18 fields already correctly use **`drug tolerance`** / **`drug-tolerant ADA assay`**, whereas the Chinese canonical JSONs still use **`耐药性`** (which strictly means *drug resistance* in oncology/infectious disease, NOT bioanalytical ligand-binding assay *drug tolerance* **`药物耐受性`** / **`高药物耐受`** / **`耐药物干扰`**).
- **Complete Exact Coordinates (18 occurrences across 8 ZH case files):**
  1. `C01` · `programDossier.lifecycleIssues.1.miniDecision.options.1.label` (`耐药性 ADA` → `高药物耐受 ADA`)
  2. `C01` · `programDossier.lifecycleIssues.1.miniDecision.options.1.rationaleZh` (`高耐药性 ADA（acid dissociation）` → `高药物耐受 ADA（酸解离）`)
  3. `C07` · `programDossier.lifecycleIssues.3.triggerContextZh` (`高耐药性亲和捕获洗脱（ACE）ADA 检测法` → `高药物耐受亲和捕获洗脱（ACE）ADA 检测法`)
  4. `C07` · `programDossier.lifecycleIssues.3.miniDecision.promptZh` (`高耐药性 ACE 检测法` → `高药物耐受 ACE 检测法`)
  5. `C07` · `programDossier.lifecycleIssues.3.miniDecision.options.0.label` (`低耐药性 ADA 方法` → `低药物耐受 ADA 方法`)
  6. `C07` · `programDossier.lifecycleIssues.3.miniDecision.options.1.label` (`方法学耐药性跨试验差异说明` → `方法学药物耐受性跨试验差异说明`)
  7. `C07` · `programDossier.lifecycleIssues.3.crossFunctionalAlignmentZh` (`方法耐药性差异` → `方法药物耐受性差异`)
  8. `C07` · `programDossier.studyDesignBlueprint.pkSamplingAndBioanalysisZh` (`高耐药性 ACE-ECL ADA/NAb 检测（耐药性 ≥250 µg/mL）` → `高药物耐受 ACE-ECL ADA/NAb 检测（药物耐受性 ≥250 µg/mL）`)
  9. `C45` · `programDossier.lifecycleIssues.2.provenanceBasisZh` (`独立、高耐药性` → `独立、高药物耐受`)
  10. `C50` · `programDossier.lifecycleIssues.2.modelingLeverage.residualRiskZh` (`高耐药性检测` → `高药物耐受检测`)
  11. `C50` · `programDossier.middStrategyMatrix.0.dataInputsAndAssumptionsZh` (`高耐药性 ADA` → `高药物耐受 ADA`)
  12. `C50` · `programDossier.studyDesignBlueprint.pkSamplingAndBioanalysisZh` (`高耐药性 ACE-ADA/NAb` → `高药物耐受 ACE-ADA/NAb`)
  13. `C51` · `programDossier.studyDesignBlueprint.pkSamplingAndBioanalysisZh` (`高耐药性 ADA` → `高药物耐受 ADA`)
  14. `C53` · `programDossier.lifecycleIssues.3.modelingLeverage.residualRiskZh` (`ADA 检测灵敏度/耐药性` → `ADA 检测灵敏度/药物耐受性`)
  15. `C88` · `programDossier.lifecycleIssues.1.modelingLeverage.residualRiskZh` (`高耐药性酸解离 ADA 检测法` → `高药物耐受酸解离 ADA 检测法`)
  16. `C88` · `programDossier.lifecycleIssues.1.miniDecision.options.0.rationaleZh` (`ADA 检测的耐药性` → `ADA 检测的药物耐受性`)
  17. `C90` · `act3Quantitative.formulas.1.title` (`ADA 方法耐药性与采样时间` → `ADA 方法药物耐受性与采样时间`)
  18. `C90` · `programDossier.studyDesignBlueprint.timelineAndCostImpactZh` (`检测耐药性` → `检测药物耐受性`)
- **Acceptance Criteria:** Add a Chinese clinical-terminology regression check in `tests/clinicalTerms.test.ts` forbidding `耐药性` in ADA/NAb/ACE/ECL/bioanalytical contexts, and refresh `sourceHash` & `library/evidence/versions.json` for the 8 updated files.

---

#### R2-MAJOR-3 [P1 · Pedagogical Blind-Decision Bias] — Severe Option Length Bias Across All 472 `programDossier` Mini-Decisions (Both ZH & EN)
- **Exact Locations:** `programDossier.lifecycleIssues[].miniDecision.options[].label` across all 118 cases (`472` 3-option blind decisions, random chance = `33.3%`).
- **Verified Measurements:**
  - Act 2 Main Decisions (`118`, 4-option, chance = `25.0%`): Well balanced — longest-option win rate is **EN `30/118 (25.4%)`** (`+0.6%` avg length diff) and **ZH `41/118 (34.7%)`** (`-5.8%`).
  - Program Dossier Mini-Decisions (`472`, 3-option, chance = `33.3%`):
    - **ZH:** `OPTIMAL` averages **`84.8` chars** vs distractors **`49.5` chars** (**`+71.3%` longer**); picking the longest option blindly wins **`354 / 472 (75.0%)`**!
    - **EN:** `OPTIMAL` averages **`248.8` chars** vs distractors **`160.8` chars** (**`+54.8%` longer**); picking the longest option blindly wins **`330 / 472 (69.9%)`**!
- **Recommended Modification:**
  1. Tighten verbose `OPTIMAL` mini-decision option labels and enrich overly terse distractor labels with plausible operational/quantitative details in both ZH and EN.
  2. Target acceptance thresholds (and enforce in `tests/clinicalTerms.test.ts`): mean `OPTIMAL` vs distractor length difference within `±15%` and longest-option heuristic win rate `<45%` in both ZH and EN.

---

### 2.2 MINOR Polish & Maintenance Findings (P2 Priority)

#### R2-MINOR-1 · Residual Second-Layer English MT Calques (`24` Exact Coordinates)
1. **`human experiment` (2 occurrences — non-standard clinical wording):**
   - `C114` · `act5Playbook.talkingPoints.0.whyItWorksZh` → replace `human experiment` with **`clinical [14C] AME study`**
   - `C114` · `programDossier.lifecycleIssues.0.downstreamCascadeZh` → replace `human experiment` with **`clinical mass-balance study`**
2. **`drug concentration in blood` (10 occurrences — blurs whole-blood vs plasma/serum bioanalysis):**
   - `C23` · `programDossier.lifecycleIssues.0.miniDecision.options.1.label` → `total plasma concentration`
   - `C28` · `programDossier.lifecycleIssues.3.quantitativeDesignSpecZh` → `serum concentration` (mAb)
   - `C30` · `programDossier.lifecycleIssues.1.modelingLeverage.residualRiskZh` → `plasma concentration`
   - `C47` · `programDossier.lifecycleIssues.0.triggerContextZh` → `plasma drug concentration`
   - `C52` · `programDossier.lifecycleIssues.1.modelingLeverage.residualRiskZh` → `total plasma concentration`
   - `C69` · `programDossier.lifecycleIssues.0.miniDecision.options.2.label` → `plasma drug concentration`
   - `C72` · `programDossier.lifecycleIssues.3.triggerContextZh` → `total plasma concentration`
   - `C89` · `programDossier.lifecycleIssues.0.triggerContextZh` → `serum concentration` (mAb)
   - `C95` · `programDossier.middStrategyMatrix.2.dataInputsAndAssumptionsZh` → `plasma concentration`
   - `C98` · `programDossier.middStrategyMatrix.0.dataInputsAndAssumptionsZh` → `plasma concentration`
3. **Colloquial / buzzword calques (`12` occurrences):**
   - `C86` · `programDossier.lifecycleIssues.0.miniDecision.options.2.rationaleZh`: `pain point of backfilling and grabbing people` → **`enrollment competition between backfill and escalation cohorts`**
   - `C56` · `programDossier.lifecycleIssues.0.miniDecision.options.2.rationaleZh`: `Daily blood drawing` → **`Daily blood sampling`** (or **`Daily phlebotomy`**)
   - Remaining 9 `pain point` occurrences (`C19` `lifecycleIssues.3.provenanceBasisZh`, `C27` `lifecycleIssues.2.provenanceBasisZh`, `C49` `lifecycleIssues.1.provenanceBasisZh`, `C71` `act5Playbook.talkingPoints.2.pitfallToAvoidZh`, `C87` `lifecycleIssues.2.provenanceBasisZh`, `C88` `lifecycleIssues.1.provenanceBasisZh`, `C89` `lifecycleIssues.0.provenanceBasisZh`, `C96` `lifecycleIssues.3.miniDecision.options.0.rationaleZh`, `C117` `lifecycleIssues.3.provenanceBasisZh`) → replace with **`challenge` / `bottleneck` / `review issue`**.

#### R2-MINOR-2 · Mark Round 1 Audit Docs as Resolved
- `docs/audit/independent-audit-and-recommendations.md` and `.zh-CN.md` still show Round 1 PR 1–3 checkboxes unchecked and cite old counts (`1,147/1,148`, `93/93`). After completing the Round 2 fixes above, mark both Round 1 and Round 2 audit checklists resolved (or move to an archive note) so repository readers see accurate live status.

#### R2-MINOR-3 [Advisory] · Internal Boolean Naming in `simulateTmddQssSink`
- `web/src/engine/pkpd/bridgingSpecialtyPkpd.ts:389, 446`: `sinkDepleted: troughOcc < 85` is named inversely to pharmacometric meaning (`troughOcc < 85%` means *drug* is depleted by the antigen sink, not that the target sink is saturated/depleted). No user-facing text defect; rename only if refactoring internal types.

---

## 3. Concise Round 2 Follow-Up Checklist

- [ ] **Fix `R2-MAJOR-1` (P0):** Replace variable `kdE3_nM` in `C13` PROTAC numerator (`biologicsSpecialPop.ts:624-628`) with constant `E0 = 250 nM`; update `ProtacDegraderSimulator.tsx:186`, `C13` `mrgsolve`, `verify_math_models.py`, and add a `kdE3_nM` monotonicity test.
- [ ] **Fix `R2-MAJOR-2` (P0):** Replace all 18 bioanalytical/ADA `耐药性` occurrences with `药物耐受性` / `高药物耐受` across `C01, C07, C45, C50, C51, C53, C88, C90`; enforce in `tests/clinicalTerms.test.ts` and refresh hashes/evidence pins.
- [ ] **Fix `R2-MAJOR-3` (P1):** Rebalance `programDossier` 472 mini-decision option lengths (ZH & EN) to `<±15%` mean difference and `<45%` longest-option win rate; enforce in `tests/clinicalTerms.test.ts`.
- [ ] **Fix `R2-MINOR-1..2` (P2):** Clean up `C114` `human experiment`, 10 `drug concentration in blood`, `C86` `grabbing people`, 10 `pain point`, `C56` `Daily blood drawing`, and mark `docs/audit/` checklists completed.
