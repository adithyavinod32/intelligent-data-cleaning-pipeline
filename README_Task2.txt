Task 2 – README

What’s inside
- Task2_Analysis_AdithyaVinod.ipynb – the notebook (runs end‑to‑end on Colab)
- task2_artifacts/Task2_Cleaned_Tagged_AdithyaVinod.xlsx – multi‑sheet workbook:
  - Cleaned_Data, Cleaned_Data_Display (tags filled as “None” for readability)
  - Column_Analysis, Data_Quality_Issues, Imputations, Outliers, Category_Mappings
  - Tag_Coverage, Top_Conditions/Components/Actions/Severity/Stage
  - Critical_Columns, Cleaning_Log, Notes, Figures (embedded PNGs)
- task2_artifacts/Task2_Cleaned_Tagged_AdithyaVinod.csv – flat export
- task2_artifacts/Task2_Report_AdithyaVinod.pdf – 2‑page report with 3 embedded visuals
- AdithyaVinod_AxionRay_Task2_artifacts_<timestamp>.zip – all artifacts, figs, requirements.txt

How to reproduce
- Open the notebook in Colab.
- Upload the Task 2 dataset (xlsx) when prompted.
- Run cells in this order:
  - If you edited primary key logic: 7
  - Then: 10 → 11 → 12 → 13 → 14 → 15 → 16
- Outputs regenerate under task2_artifacts/. Figures appear both in the figs/ folder and embedded in:
  - Excel: “Figures” sheet
  - Report: section “5) Visual Insights” (3 images)

Environment
- Python 3.10+, pandas, numpy, matplotlib, seaborn, rapidfuzz, scikit‑learn, openpyxl, xlsxwriter, python‑docx, unidecode
- No external APIs/LLMs; all local deterministic + fuzzy logic

Approach (what I did)
- Column‑wise analysis
  - Standardized headers to snake_case; inferred kind per column (numeric/categorical/free_text/datetime/boolean).
  - Produced Column_Analysis with dtype, uniques, missing%, basic distribution, top values; added stakeholder_hint_score to flag business‑relevant fields.

- Data cleaning
  - Trimmed whitespace; unified null tokens ("", na, n/a, null, none).
  - Parsed datetimes when parse‑rate >60%.
  - Coerced numeric‑like strings (handles commas, $ , minus sign variants).
  - Normalized booleans from common tokens (yes/no, 1/0, pass/fail).
  - Categorical casing: Title for words, UPPER for codes.
  - Duplicates dropped (logged).
  - Imputation guardrail: only if missing ≤20% (numeric=median, categorical=mode, datetime=ffill/bfill); otherwise left NaN and recorded in Imputations.
  - Outliers winsorized via IQR; originals preserved in *_orig.
  - Category unification for typos/variants using fuzzy match (threshold 93) with a cap on cardinality; mapping saved in Category_Mappings.

- Critical columns and visuals
  - Scored columns by coverage, variance, business keywords (time/location/product/impact) and tag presence.
  - Selected top‑5 + rationale (Critical_Columns sheet).
  - Generated ≥3 visuals: condition bar, component bar, component×condition heatmap (or action bar fallback), monthly trend, and Pareto of cost (bonus).
  - Saved PNGs to figs/; embedded them into Excel “Figures” and into the PDF report.

- Free‑text tags/features
  - Extracted tags from free‑text/object columns: conditions, components, actions (+ bonus: severity, stage, location, source).
  - Deterministic + fuzzy phrases with negation guard (“no leak” won’t tag Leak); multi‑tag support; confidence tracked in earlier steps.
  - Display sheet shows tags with “None” for readability; base data preserves true NaNs for analytics.

- Feature engineering & risk
  - warranty_risk_score = severity_score + cost_score (quantile buckets) + early_score (days/age) + stage_bonus + sentiment_bonus (tiny lexicon).
  - Robust to missing columns; defaults are safe.

- Anomaly scan (bonus)
  - IsolationForest on numeric subset (after dropping all‑NaN columns and median‑imputing remaining NaNs).
  - Brief note in the report/Notes sheet.

- Packaging
  - Excel workbook includes all cleaning logs, mappings, summaries, figures.
  - Report (2 pages) covers column analysis, cleaning summary, 3 visuals, tag insights/recommendations, data quality notes, “Food for thought”.

Edge cases handled
- Duplicate column names: used “first occurrence” accessor to avoid ambiguous truth‑value errors (affects tagging, visuals, summaries).
- Sparse tags/dates: visual fallbacks ensure the report always embeds 3 charts; Excel also includes a Figures sheet.
- High missingness: >20% not imputed (kept NaN; documented); avoids masking data issues.

Mapping to the brief
- Column‑wise analysis: Column_Analysis + commentary in the report.
- Data cleaning: documented and reproducible; Imputations/Outliers/Category_Mappings/Cleaning_Log included.
- Critical columns + visuals: top‑5 with clear reasoning; ≥3 visuals embedded.
- Tags/features from free text: conditions/components/actions (+ bonus families).
- Summary & insights: report includes tag highlights, actionable recommendations, discrepancies (PK, missing), anomaly and Pareto notes.

Execution time
- Typical run on Colab CPU: 8–15 minutes end‑to‑end (dataset size dependent). Visual/fig export is instantaneous after plotting.

