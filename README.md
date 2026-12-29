# Terra & Body — Clinical Nutrition & Organ Health Evidence Matrix

An open-access, structured dataset cataloging peer-reviewed PubMed and PMC clinical trials audited by **[Terra & Body](https://terraandbody.com/)**, an independent clinical nutrition and organ health publication.

## Direct Summary
- **Scope:** 12 standalone clinical audits across **Liver Health (4)**, **Eye Health (4)**, and **Kidney Health (4)**.
- **Formats:** Machine-readable [`data/trials.csv`](data/trials.csv) and [`data/trials.json`](data/trials.json).
- **Verification Rule:** Every entry maps directly to a verified PubMed PMID or PMC PMCID listed on the corresponding audit page—missing identifiers remain explicitly marked `N/A` rather than guessed—and links to the full plain-language audit on `terraandbody.com`.
- **License:** [CC-BY-4.0](LICENSE) (free to reuse with attribution to Terra & Body).

---

## Live Clinical Research Hubs
- **Full Research Index:** https://terraandbody.com/research/
- **Liver Health Hub:** https://terraandbody.com/liver/
- **Eye Health Hub:** https://terraandbody.com/eyes/
- **Kidney Health Hub:** https://terraandbody.com/kidneys/
- **Editorial & Fact-Checking Policy:** https://terraandbody.com/editorial-policy

---

## Live Interactive Clinical Tools
Free, zero-tracking utilities built directly from the verified trials cataloged below:
- **All Tools Hub:** https://terraandbody.com/tools/
- **StoneGuard (Kidney Stone Citrate & Fluid Volume Calculator):** https://terraandbody.com/tools/kidney-stone-citrate-fluid-calculator
- **OrganShield (Supplement Liver & Kidney Safety Checker):** https://terraandbody.com/tools/supplement-liver-kidney-safety-checker
- **Creatine & eGFR Lab-Context Checker:** https://terraandbody.com/tools/creatine-egfr-lab-context-checker
- **BlinkCadence (Screen-Break & Blink-Training Timer):** https://terraandbody.com/tools/screen-break-timer-20-20-20-alternative
- **HepatoTrack (750 MET-Minute Liver Activity & Coffee Planner):** https://terraandbody.com/tools/liver-health-met-minutes-coffee-planner

---

## Audited Clinical Trials Matrix

| Audit ID | Organ Hub | Intervention | PMID / PMCID | Study Design | Sample Size (n) | Primary Outcome Summary | Safety Caveat | Full Audit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TB-LIV-001` | Liver | Brewed Coffee (regular or decaf; &ge;5 cups/day) | `42385787` / `PMC13505578` | Prospective Cohort (UK Biobank + MRI & Proteomics) | 354,957 | Lower cirrhosis (HR 0.68), liver cancer (HR 0.53), and liver death (HR 0.58) for regular and decaf coffee; favorable MRI-PDFF, iron, and cT1 | Observational design; sweeteners linked to elevated cT1 (OR 1.36; 95% CI: 1.08&ndash;1.70); cap caffeine per standard adult limits | [Read Audit](https://terraandbody.com/research/coffee-liver-outcomes-2026-uk-biobank) |
| `TB-LIV-002` | Liver | Coffee Intake (&gt;3 cups/day) | `34626832` / `PMC8983790` | Cross-Sectional Survey (NHANES 2017&ndash;2018 + FibroScan) | 4,510 | 0.9 kPa lower liver stiffness (P = 0.03); lower odds of stiffness &ge;9.5 kPa (OR 0.4&ndash;0.5); no link to CAP fat or total caffeine | Cross-sectional snapshot cannot prove causation; caffeine alone showed zero liver stiffness benefit | [Read Audit](https://terraandbody.com/research/coffee-liver-stiffness-harvard-nhanes) |
| `TB-LIV-003` | Liver | Omega-3 PUFAs | `40441053` / `N/A` | Systematic Review & RCT Meta-Analysis (20 RCTs) | 1,615 | Improved GGT (&minus;5.38 IU/L) and ultrasound steatosis (OR 3.83); no significant effect on ALT, AST, MRS/MRI-PDFF fat, stiffness, or biopsy | Higher overall adverse events vs. control; does not replace diet/exercise for MRI liver-fat reduction | [Read Audit](https://terraandbody.com/research/omega-3-fatty-liver-clinical-review) |
| `TB-LIV-004` | Liver | Turmeric / Curcumin Supplements | `36252717` / `PMC9892270` | Prospective Safety Registry (US DILIN + UHPLC & HLA) | 10 | Acute hepatocellular hepatitis (9/10; median onset ALT 1,140 U/L); 5 hospitalized, 1 death; 7/10 carried HLA-B*35:01 (0.450 vs. 0.056&ndash;0.069) | NIH LiverTox Score A; 3/7 tested bottles had piperine and 4/7 did not; avoid rechallenge; excludes culinary spice | [Read Audit](https://terraandbody.com/research/turmeric-liver-injury-us-dilin-study) |
| `TB-EYE-001` | Eyes | Oral AREDS2 Antioxidants & Lutein/Zeaxanthin | `39025435` / `PMC11663139` | Post Hoc Multicenter RCT Cohort Audits | 570 (689 eyes) | Slowed geographic atrophy (GA) progression toward the central fovea; lower nut/fish intake & higher calories predicted faster new GA lesions | Post hoc analyses, not newly randomized GA trials; dietary links do not prove strict causation alone | [Read Audit](https://terraandbody.com/research/areds2-foveal-sparing-geographic-atrophy-nih) |
| `TB-EYE-002` | Eyes | rTG Omega-3 (1,680 mg EPA + 560 mg DHA/day) | `38753336` / `PMC11099841` | 7-Center Double-Masked RCT | 132 | No significant OSDI advantage over grape-seed oil placebo at Week 6 (P = .12) or Week 12 (P = .28) despite &gt;95% compliance | 12-week Korean cohort with higher typical baseline seafood intake may limit Western extrapolation | [Read Audit](https://terraandbody.com/research/jama-2024-rtg-omega-3-dry-eye-mgd-trial) |
| `TB-EYE-003` | Eyes | Oral Nicotinamide (1&ndash;2 g/day; NTG) | `41167798` / `PMC13018849` | Double-Masked Crossover RCT | 53 | Improved inner-retinal ERG amplitudes (PhNRPT p = 0.045; B-wave p = 0.032); visual field MD, PSD, VFI unchanged at 12 weeks | Prolonged 3 g/day regimens linked to severe acute DILI (`PMID: 38536128`, `PMC13734553`); never replace IOP drops | [Read Audit](https://terraandbody.com/research/nicotinamide-normal-tension-glaucoma-2026-rct) |
| `TB-EYE-004` | Eyes | Whole Pistachios (2 oz / ~57 g daily) | `39426460` / `PMC11795683` | Single-Blinded RCT | 36 | Increased MPOD across all 4 retinal eccentricities by Week 6 (P &lt; 0.001), sustained through Week 12 | Small healthy non-AMD cohort cannot prove AMD prevention alone; check nut allergies, salt, and calories | [Read Audit](https://terraandbody.com/research/tufts-pistachio-macular-pigment-rct) |
| `TB-KID-001` | Kidneys | Fresh Lemon Juice (60 mL twice daily) | `34977512` / `N/A` | Phase III PROBE RCT | 203 | Lowered 24-h urinary sodium (p = 0.031) and Year 1 stone recurrence; 2-year ITT difference faded as adherence fell from 68% to 48% | Year 2 drop-off from GI discomfort/taste fatigue; dilute in water and rinse mouth for enamel protection | [Read Audit](https://terraandbody.com/research/lemon-juice-calcium-oxalate-probe-rct) |
| `TB-KID-002` | Kidneys | Creatine Monohydrate | `42035842` / `N/A` | Systematic Reviews & RCT Meta-Analyses (paired: `41199218` / `PMC12590749`) | 440 (pooled in *BMC Nephrol*) | Modest serum creatinine rise (MD 0.07; p = 0.03; &le;1-wk loading MD 0.12) with no significant change in GFR, eGFR, or serum urea | Limited RCT data beyond 1 year, especially in preexisting CKD; verify true GFR with cystatin C | [Read Audit](https://terraandbody.com/research/creatine-kidney-function-2026-meta-analysis) |
| `TB-KID-003` | Kidneys | Plant-Forward Mediterranean Diet (Stage 3&ndash;4 CKD) | `N/A` / `PMC11408278` | Randomized Crossover RCT (MEDi-POB) | `N/A` | Improved serum total CO<sub>2</sub> (p = 0.043) and lowered sodium with no significant rise in serum potassium (p = 0.883) | Clinically stable Stage 3&ndash;4 CKD only; not a substitute for potassium limits in active hyperkalemia/dialysis | [Read Audit](https://terraandbody.com/research/mediterranean-diet-ckd-crossover-rct) |
| `TB-KID-004` | Kidneys | Vitamin C (&ge;1,000 mg/day supplement vs. food) | `N/A` / `PMC4769668` | 3 Prospective US Cohorts (NHS I, NHS II, HPFS) | 197,271 | In men (n = 40,536), &ge;1,000 mg/day supplemental vitamin C raised stone risk (HR 1.19; p-trend = 0.001); food vitamin C showed zero excess risk | Observational food-frequency design cannot prove strict causation alone; aligns with oxalate conversion | [Read Audit](https://terraandbody.com/research/vitamin-c-kidney-stones-harvard-cohorts) |

---

## Data Schema

| Field | Type | Description |
| :--- | :--- | :--- |
| `audit_id` | string | Unique identifier (`TB-LIV-###`, `TB-EYE-###`, `TB-KID-###`) |
| `organ_hub` | string | Primary organ system (`Liver`, `Eyes`, `Kidneys`) |
| `intervention` | string | Specific compound, food, or clinical protocol tested |
| `pmid` | string | PubMed Identifier (or `N/A` if not listed in the audit) |
| `pmcid` | string | PubMed Central Identifier (or `N/A` if not listed in the audit) |
| `study_design` | string | Trial methodology (e.g., Phase III PROBE RCT, Prospective Cohort) |
| `sample_size_n` | integer \| null | Total enrolled/pooled participants (`null` if not stated in audit) |
| `duration` | string | Trial follow-up or intervention length |
| `primary_outcome_summary` | string | Key clinical endpoint with effect size / statistical significance |
| `safety_caveat` | string | Contraindications, upper limits, or limitations noted in the audit |
| `audit_url` | string | Canonical URL of the full audit on `https://terraandbody.com/` |
| `last_audited_iso` | string | Full ISO 8601 timestamp (`YYYY-MM-DDTHH:MM:SS-05:00`) |

---

## Medical Disclaimer
All data in this repository is strictly for educational and research reference and does not constitute medical advice. Read the full [Terra & Body Medical Disclaimer](https://terraandbody.com/medical-disclaimer).

## Citation
Use the **"Cite this repository"** button on GitHub or see [`CITATION.cff`](CITATION.cff).
