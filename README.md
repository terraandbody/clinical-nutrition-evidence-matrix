# Terra & Body — Clinical Nutrition & Organ Health Evidence Matrix

An open-access, structured dataset cataloging peer-reviewed PubMed and PMC clinical trials audited by **[Terra & Body](https://terraandbody.com/)**, an independent clinical nutrition and organ health publication.

## Direct Summary
- **Scope:** Audited randomized controlled trials (RCTs), meta-analyses, and clinical studies across **Liver Health**, **Eye Health**, and **Kidney Health**.
- **Formats:** Machine-readable [`data/trials.csv`](data/trials.csv) and [`data/trials.json`](data/trials.json).
- **Verification Rule:** Every entry maps directly to a primary PubMed PMID or PMC PMCID and links to a full plain-language clinical audit on `terraandbody.com`.
- **License:** [CC-BY-4.0](LICENSE) (free to reuse with attribution to Terra & Body).

---

## Live Clinical Research Hubs
- **Full Research Index:** https://terraandbody.com/research/
- **Liver Health Hub:** https://terraandbody.com/liver/
- **Eye Health Hub:** https://terraandbody.com/eyes/
- **Kidney Health Hub:** https://terraandbody.com/kidneys/
- **Editorial & Fact-Checking Policy:** https://terraandbody.com/editorial-policy

---

## Audited Clinical Trials Matrix

> **Status:** Populate all 13 `/research/` audits from verified local PHP pages before pushing `v1.0.0`. Fields marked `VERIFY_FROM_PAGE` must be filled strictly from the primary PubMed/PMC paper.

| Audit ID | Organ Hub | Intervention | PMID / PMCID | Study Design | Sample Size (n) | Primary Outcome Summary | Safety Caveat | Full Audit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TB-KID-001` | Kidneys | Fresh Lemon Juice (60 mL twice daily) | `VERIFY_FROM_PAGE` | Phase III PROBE RCT | `VERIFY_FROM_PAGE` | `VERIFY_FROM_PAGE` | `VERIFY_FROM_PAGE` | [Read Audit](https://terraandbody.com/research/lemon-juice-calcium-oxalate-probe-rct) |

---

## Data Schema

| Field | Type | Description |
| :--- | :--- | :--- |
| `audit_id` | string | Unique identifier (`TB-LIV-###`, `TB-EYE-###`, `TB-KID-###`) |
| `organ_hub` | string | Primary organ system (`Liver`, `Eyes`, `Kidneys`) |
| `intervention` | string | Specific compound, food, or clinical protocol tested |
| `pmid` | string | PubMed Identifier |
| `pmcid` | string | PubMed Central Identifier (or `N/A` if paywalled/PubMed-only) |
| `study_design` | string | Trial methodology (e.g., Phase III PROBE RCT, Double-Blind RCT) |
| `sample_size_n` | integer | Total enrolled participants |
| `duration` | string | Trial follow-up or intervention length |
| `primary_outcome_summary` | string | Key clinical endpoint with effect size / statistical significance |
| `safety_caveat` | string | Contraindications, upper limits, or adverse events noted in the trial |
| `audit_url` | string | Canonical URL of the full audit on `https://terraandbody.com/` |
| `last_audited_iso` | string | Full ISO 8601 timestamp (`YYYY-MM-DDTHH:MM:SS-05:00`) |

---

## Medical Disclaimer
All data in this repository is strictly for educational and research reference and does not constitute medical advice. Read the full [Terra & Body Medical Disclaimer](https://terraandbody.com/medical-disclaimer).

## Citation
Use the **"Cite this repository"** button on GitHub or see [`CITATION.cff`](CITATION.cff).
