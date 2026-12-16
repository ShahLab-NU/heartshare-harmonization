# HeartShare Harmonization

Personal runner notebooks for HeartShare harmonization on BioData Catalyst
(BDC), powered by Seven Bridges. Each user runs their own notebook copies in
their own Data Studio analysis workspace. Shared Project Files hold the release
and study data; do not edit or run the shared archived notebook copies there.

> **Status: v1.0.0, the first HeartShare release for harmonizing the X01
> datasets.** Any data generated with these notebooks should follow IRB and
> dbGaP guidelines for data safety and security, and the use of any data in
> manuscripts and abstracts needs to follow the
> [HeartShare publications policy](https://amphf.org/for-scientists/publications/).
> Read the release notes first, especially the known limits, and record the
> release version, runtime and notebook commit with your results.

New to these notebooks? [WALKTHROUGH.md](WALKTHROUGH.md) takes you through a
first run, from harmonizing one small study to a Table 1 with figures.

## Keep HeartShare data on BDC

Work with HeartShare data only inside BDC. Don't download participant-level
data: the source files, `harmonized_long.csv`, `harmonized_lineage.parquet`, or
any subset or copy of them. Even outputs with no individual-level data, such
as Table One exports, summary tables or plots, need caution before they leave
BDC: make sure your use and sharing of them complies with the data use
requirements of every study in your analysis. The
[walkthrough](WALKTHROUGH.md) explains what this covers.

## Read the release notes first

The release notes are in the release folder on BDC:

```text
/sbgenomics/project-files/Dataset_Harmonization/v1.0.0/RELEASE_NOTES.md
```

They describe the 14 studies, the variables, the output table, what to know
when analyzing, and the known limits. A few points change results if missed:

- **Analyze one measurement context at a time.** Blood pressure (by position
  and timing), ejection fraction (by method), and some labs (local versus core
  laboratory) have more than one way of being measured. The
  `measurement_context` column tells them apart, and Table One gives each
  context its own row.
- **`hf_phenotype` is a baseline assignment**, from enrollment criteria, study
  groups or source flags, not a classification from measured ejection fraction.
  Each row's `measurement_context` names the `assignment_method`. CATHGEN has
  none. Use measured ejection fraction when an analysis needs a specific
  threshold.
- **Race in HFN-IRONOUT and SCAN-MP comes from a two-way source grouping**
  (White vs Black/Other; Black vs Non-Black). The second group is exported as
  Unknown. Do not drop Unknown in these studies.
- **TOPCAT follow-up medications can be carried forward** from the last
  recorded visit; see [Carried-forward values](#carried-forward-values-output-schema-13).
- **Some rows have no visit label** (`timepoint` is empty), and a filter on
  `timepoint` drops them. They include results in the crossover trials
  HFN-INDIE and HFN-NEAT that are given both by visit and by treatment period;
  use one set or the other, or each result is counted twice.
- **Some probable recording errors are kept, with a flag.** For example, TOPCAT
  albumin values of 30 or more in a g/dL field are kept as recorded, and the
  lineage file marks them with a `VALUE FLAG:` note. These flags are not a
  complete plausibility screen; apply your own range checks.

## Get your own notebooks

Start your own BDC Data Studio analysis and open a JupyterLab terminal:

```bash
cd /sbgenomics/workspace
git clone https://github.com/ShahLab-NU/heartshare-harmonization.git
mkdir -p heartshare-analysis-v1.0.0
cp heartshare-harmonization/notebooks/*.ipynb heartshare-analysis-v1.0.0/
git -C heartshare-harmonization rev-parse HEAD > heartshare-analysis-v1.0.0/notebook_commit.txt
cp heartshare-harmonization/notebook_compatibility.json heartshare-analysis-v1.0.0/
```

Open the notebooks in `heartshare-analysis-v1.0.0/` and edit those
copies. Keep the repository checkout clean so updates do not conflict with your
settings or saved notebook outputs. Save your working notebooks and provenance
with your results before ending the Data Studio analysis.

## Select the matching release

This notebook set is for the **v1.0.0 release and its runtime** (`v1.0.0`). The
runtime's SHA-256 is recorded in [notebook_compatibility.json](notebook_compatibility.json).
The release is in both HeartShare BDC projects, `biodatacatalyst/heartshare-non-profit`
and `biodatacatalyst/heartshare-commercial`, at the same path:

```text
/sbgenomics/project-files/Dataset_Harmonization/v1.0.0/
```

In the harmonization notebook's first configuration cell:

```python
RELEASE_ROOT = "/sbgenomics/project-files/Dataset_Harmonization"
RELEASE_VERSION = "v1.0.0"
```

These are the defaults. Keep the explicit version; changing it selects a
different release. Both notebooks accept runtime output schemas 1.1, 1.2 and
1.3 (v1.0.0 writes 1.3), and Table One also requires the
`table_one/analysis/1` capability. Keep the checksum checks intact; install the
matching release rather than bypassing a compatibility error.

## Carried-forward values (output schema 1.3)

Schema 1.3 adds one `value_origin` value, `carried_forward`, alongside
`source_reported` and `calculated`. It is used only for TOPCAT
medication use from form T007: when a follow-up visit records no medication
change, the most recent recorded value is carried to that visit. It is never
carried past a visit without a recorded medication list. The row's notes name
the source visit.

Baseline values are never carried forward. Table One does not filter on
`value_origin`, so follow-up and longitudinal TOPCAT medication summaries
include carried-forward values. To summarize recorded values only, remove rows
with `value_origin == "carried_forward"` from `harmonized_long.csv` before
building the table.

## Coming from earlier notebooks

- **The release moved.** v1.0.0 is in the two HeartShare projects above, under
  `Dataset_Harmonization`. Saved notebooks that set `RELEASE_ROOT` to
  `/sbgenomics/project-files/x01_harmonization` will not find it; copy the new
  notebooks into a new analysis folder instead.
- **WISE is added**, as study `"WISE"`: age, sex, race, ethnicity,
  heart-failure history and HF phenotype only.
- **Variable names are unchanged.** Saved `DOMAINS` and `VARIABLES` lists still
  work.
- **Easier notebooks.** A quick-start table at the top, and step headings
  that say which cells to edit. Each Step 5 run gets a fresh run ID and its own
  output folder (a dry run's folder ends in `_dryrun`), so switching
  `DRY_RUN` no longer means rerunning Step 1. A misspelled study name stops at
  Step 3. Table One picks your newest finished run (`RUN_DIR = "latest"`),
  saves each configuration under `OUTPUT_SUBDIR`, and shows only the overview
  figures inline. Its single `COHORT_FILTER` setting is replaced by
  `COHORT_FILTERS`, a list.
- **Fixed: Step 6 could overstate participant counts** when a run combined
  TOPCAT or SCAN-MP with other studies, with a pandas `DtypeWarning`. It now
  reads participant IDs as text. The output files and Table One were not
  affected.

## Choose domains and individual variables

Step 4 combines both lists, without duplicates. For example:

```python
DOMAINS = ["demographics"]
VARIABLES = ["height", "weight", "bmi"]
```

This selects every demographic variable (including age and sex), plus height,
weight, and BMI. The notebook prints the combined selection before running.
Leave both lists empty to select all mapped variables. Domain names are the
category headings printed by Step 2; variable names must match that inventory.
Earlier notebooks ignored DOMAINS whenever VARIABLES was nonempty.

The default example includes height and weight alongside BMI so you can inspect
the component measurements with the calculated result.

Turning off BASELINE_ONLY includes baseline and follow-up visits. It does not
exclude baseline sex values; HFN-NEAT's sex mapping is baseline-only and is not
repeated at each follow-up visit. If sex is missing from the entire output,
check the manifest's selected_variables, variable_coverage, and dataset reports.

## Check dry-run coverage

Step 6 shows a variable/timepoint-by-study matrix and a gap-only summary with
which studies are affected and why. Missing source or mapping files show
**NOT READY**. When files exist but individual requested variables lack mappings,
the notebook shows **READY TO RUN, WITH VARIABLE COVERAGE GAPS**.

`mapping_missing` means no selected mapping exists; it does not establish that
the study never collected the data. `planned` confirms a mapping, with source
columns and usable values checked during the real run. Combinations without a
coverage record are labeled **Not assessed at this timepoint**. The complete
record is also saved in `variable_coverage.csv` and `variable_coverage.json`.

## Run

1. Open `heartshare_harmonize_bdc.ipynb`, select studies and variables, and run
   the dry run first. Resolve any reported missing files, then set
   `DRY_RUN = False` and rerun Steps 5 and 6. Step 6 ends with the run's
   `RUN_DIR`.
2. Open `heartshare_table_one_bdc.ipynb` and run its cells. `RUN_DIR = "latest"`
   picks your newest finished real run; paste a run folder instead to pin a
   specific run. It supports baseline summaries, cohort filters, subgroup
   comparisons, per-study longitudinal summaries, and configurable continuous
   summaries. It exports tables and figures plus analysis settings and
   participant selection counts.

Table One normally uses the exact runtime recorded by the harmonization run.
Use a fresh kernel when changing releases or runtimes. Results are written under
`/sbgenomics/workspace/output-files/`; use Data Studio's Save to Project Files
workflow to preserve the results and working notebook copies.

## Updates and historical reruns

Update the clean repository checkout with:

```bash
git -C /sbgenomics/workspace/heartshare-harmonization pull --ff-only
```

Copy the updated notebooks into a **new analysis folder**. Leave previous
working notebooks and results intact. For a historical run, retrieve the exact
recorded commit or release tag rather than pulling the latest scripts. See
[RERUNS.md](RERUNS.md) for the complete procedure.

## Questions and problems

Contact Ryan Sisk (r-sisk@northwestern.edu) or open an issue here. Include the
notebook commit, release/runtime version, the studies and variables you
selected, and the relevant error output. Issues here are public: never include
participant-level values or participant IDs.

If you need a variable that isn't harmonized, you may need to merge it into
your output yourself, inside BDC, using `source_participant_id`. If you think
it should be harmonized, let us know. This repository contains no
study data, mappings, standards library, or runtime archives.

## License

The code in this repository is released under the [MIT License](LICENSE). The
license does not cover study data or the release files on BDC.
