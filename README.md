# EHR Data Provenance and ICU Mortality

Research code preparation package for **Electronic health record data provenance and measurement patterns in cross-database ICU mortality prediction: a study of patients with multimorbidity**.

## Scope and status

This package contains the five available analysis notebooks used in the later study stages. It is a **partial reproduction package**, not a verified end-to-end release. The upstream cohort-generation and routine clinical (A16) baseline training code are not present in the supplied source files and must be added before claiming complete reproducibility. The notebooks were not rerun against credentialed data after packaging. The environment file is an unpinned starting environment, not a record of the exact original software versions. The original DuckDB and other package versions should be recorded from the research workstation before release (hash behavior may vary with software versions).

## Data access

MIMIC-IV v3.1: https://physionet.org/content/mimiciv/3.1/

 eICU-CRD v2.0: https://physionet.org/content/eicu-crd/2.0/

Obtain access through PhysioNet and follow the applicable data-use agreements. No credentialed data, patient-level outputs, hospital identifiers, fitted model artifacts or notebook outputs are distributed here. Execute locally on authorized infrastructure only. Do not commit generated data or model files. Review every staged file before making a repository public.

## Setup

```bash
conda env create -f environment.yml
conda activate ehr-icu-mortality
jupyter lab
```

Set `ICU_DATA_ROOT` to the local data directory and `ICU_WORK_ROOT` to the local analysis work directory before launching Jupyter, or modify the configuration cell in each notebook. The original directory structure below is retained for compatibility. Set the MIMIC, eICU and nurseCharting paths explicitly in the notebook when automatic discovery is ambiguous.

## Required upstream files (not included)

Under `ICU_DATA_ROOT`:

- `eICU_external_validation_stage5_multiwindow/LOCAL_ONLY/mimic_harmonized_all_windows.parquet`
- `eICU_external_validation_stage5_multiwindow/LOCAL_ONLY/eicu_harmonized_all_windows.parquet`
- `MIMIC_eICU_stage16_multimorbidity/LOCAL_ONLY/24h_A16_oof.parquet`
- `MIMIC_eICU_stage16_multimorbidity/LOCAL_ONLY/24h_A16_external.parquet`
- Local raw MIMIC-IV and eICU-CRD files, including nurseCharting.

The four intermediate files must be generated from the corresponding upstream scripts under credentialed access. Do not publish these files.

## Execution order

1. `MIMIC_JBI_Stage16_18_v4.ipynb` — matched cohort checks, measurement extraction, static/dynamic features and baseline model comparisons.
2. `MIMIC_JBI_Stage19_20.ipynb` — hourly recording patterns and initial robustness comparisons.
3. `MIMIC_JBI_Stage20C_22.ipynb` — temperature-source comparison, factorial analysis, forward measurement reduction and initial reverse validation. The supplied corrected Stage 20E cell is incorporated.
4. `MIMIC_JBI_Stage21_22_FINAL_RESUME.ipynb` — complete remaining reverse-validation models and final calibration/operating comparisons.
5. `MIMIC_JBI_Stage23_FINAL_FIGURES.ipynb` — ROC/PR curves, decision curves and TreeSHAP. Final manuscript composite figure layout was prepared separately; these notebooks do not reproduce every final panel arrangement.

Run sequentially using local output directories. The full cohort contains 22,858 MIMIC-IV and 53,320 eICU-CRD ICU stays; these counts serve as consistency checks, not included data. Do not disable cohort checks merely to make the code run.

## Before public release

- Add and review the original upstream cohort and A16 scripts, and final figure assembly scripts if needed.
- Export exact environment versions from the original workstation and verify the package against a clean authorized execution.
- Inspect code, metadata and all staged files for credentialed information, personal paths and secrets. Keep outputs stripped from notebooks.
- Obtain author approval for licensing and public release; do not add a license without agreement.
- Cite the actual public repository URL in the manuscript only after it exists and the code is accessible.
