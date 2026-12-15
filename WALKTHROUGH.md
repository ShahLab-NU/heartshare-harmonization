# HeartShare Harmonization: a walkthrough (v1.0.0)

This walkthrough takes you through one complete run:

1. Harmonize one small study with the harmonization notebook.
2. Look at what the run produced.
3. Summarize it as a Table 1 with figures.

It then shows how to choose your own studies and variables. The first run uses the notebooks' default selection: HFN-NEAT, with age, sex, height, weight and BMI at baseline. You
change only two settings: `DRY_RUN`, after the dry run, and `RUN_DIR`, in the Table One notebook.

> [!IMPORTANT]
> **Keep HeartShare data on BDC**
>
> The IRB approval for this work and our BioLINCC and dbGaP data access requests state that no one will download HeartShare data or use it on a local computer. Work with the data only inside BDC.
>
> - **Don't download participant-level data.** That means the source files and any file in which one person's data can be seen, rather than results for a group. It includes the harmonized data (`harmonized_long.csv`), the lineage file (`harmonized_lineage.parquet`) and any subset or copy of them, such as a copy converted to CSV.
> - **This applies to every way a file can leave BDC:** Download in JupyterLab's file browser, Download in the project's Files tab, or any other route. BDC doesn't block all of them, so don't rely on it to stop you.
> - **Table One exports are summary results.** A summary result describes a group, not a person. For example, the mean change in EF from baseline to 1 year in HFpEF versus controls is a summary result. Each participant's change in EF is not. Before taking summary results out of BDC, follow [HeartShare/dbGaP rules on sharing summary results]. Also review the data use guidance of each study in your results, since the rules can differ between studies.

### Before you start

- You need a BDC account with access to one of the two HeartShare projects, `biodatacatalyst/heartshare-non-profit`
  or `biodatacatalyst/heartshare-commercial`. The release and the steps below are the same in both. If you
  can't open files you need on BDC, contact the BDC project owner.
- Read the release notes in `/sbgenomics/project-files/Dataset_Harmonization/v1.0.0/RELEASE_NOTES.md`.
  The section "What to know when analyzing" covers the points that change results if you miss them.

## 1. Get your own copy of the notebooks

1. Start a Data Studio analysis (JupyterLab, Python 3.11) in the project.
2. Open a terminal.
3. Follow **Get your own notebooks** in the [repository README](https://github.com/ShahLab-NU/heartshare-harmonization#get-your-own-notebooks). It does three things:
   - clones the repository;
   - copies the two notebooks into a new analysis folder;
   - saves the notebook commit next to them.

Always work in that analysis folder. Don't edit the shared notebook copies in Project Files, or the repository
checkout.

| Notebook | What it does |
|---|---|
| `heartshare_harmonize_bdc.ipynb` | Builds the harmonized dataset |
| `heartshare_table_one_bdc.ipynb` | Summarizes a run as a Table 1 with figures |

## 2. Harmonize: `heartshare_harmonize_bdc.ipynb`

Run the cells from the top. The numbered steps below match the notebook's headings.

**1. Paths.** Check the two defaults, then leave the other settings as they are:

- `RELEASE_ROOT = "/sbgenomics/project-files/Dataset_Harmonization"`
- `RELEASE_VERSION = "v1.0.0"`

The cell after it does two things:

- checks the release's runtime against its recorded checksum;
- installs the runtime's packages without internet access.

It ends with `Runtime ... ready`.

**2. What can I pick?** This step lists the study names, and the variable names grouped by domain. Use these
exact names in Steps 3 and 4.

**3. Studies.** Leave `STUDIES = ["HFN-NEAT"]`.

**4. Domains and individual variables.** Leave the default `VARIABLES`: age, sex, height, weight and bmi.

- Section 4 below shows how to choose your own studies, variables and whole domains.
- Variables that a calculation needs are loaded for you. BMI loads height and weight even when you don't
  select them. They are only written to the output if you select them.

**5. Run: dry run first.** Keep `DRY_RUN = True` and `BASELINE_ONLY = True`, then run the cell. A dry run
reads no data. It only checks that every source file and mapping file exists.

**6. Look at the output: dry run.** The step ends with one of three verdicts:

- **READY.** Go ahead.
- **READY TO RUN, WITH VARIABLE COVERAGE GAPS.** The files are fine, but some variables you asked for have no
  mapping for some study or visit. The table shows which ones. `mapping_missing` means this release has no
  mapping for that variable. It does not mean the study never collected it.
- **NOT READY.** A source or mapping file is missing. Don't continue; contact us (see the end of this page).

**Step 5 again: the real run.** Set `DRY_RUN = False` and rerun Step 5. **Copy the output folder it prints**,
`/sbgenomics/workspace/output-files/harmonized_<run id>`. Table One needs it.

**Step 6 again: the real run.** Check these parts of the output:

- **Counts by study and variable.** Make sure they look plausible for what you selected.
- **MISSING REQUESTED VARIABLES OR VALUES.** Anything you asked for that the run didn't produce, with the
  reason.
- **CATEGORICAL RECODE CHECK.** This should report that every observed source code was covered. If it lists
  codes instead, those values were left empty. Please tell us.
- **FIRST 10 HARMONIZED VALUES.** These are participant-level rows. **Don't screenshot or share them.**

### What the run wrote

The output folder contains these files, among others:

| File | What it holds |
|---|---|
| `harmonized_long.csv` and `.parquet` | The harmonized data: one row per participant, visit, variable and measurement context |
| `harmonized_lineage.parquet` | For every row: the source file and field, the transformation, and any analytic note. This includes `VALUE FLAG:` notes on probable recording errors. |
| `manifest.json` | What was run (release, runtime, selection), plus the diagnostics shown in Step 6 |
| `variable_dictionary.csv` | The definition, type and units of each variable in the run |
| `pipeline.log` | The detailed log |

These columns in the long table are the ones to know:

| Column | What it tells you |
|---|---|
| `participant_id` | HeartShare's participant ID. `source_participant_id` is the study's own ID. |
| `study`, `timepoint` | Study and visit |
| `standard_name` | The harmonized variable |
| `value`, `value_numeric`, `units` | The value as text (categories appear as labels), the value as a number where one exists, and its unit |
| `measurement_context` | How the value was measured, for example seated versus standing blood pressure, or a local versus a core lab. Analyze one context at a time. |
| `value_origin` | `source_reported`, `calculated` (for example BMI), or `carried_forward` (TOPCAT follow-up medications only) |

Participant IDs are text. If you read the CSV yourself, use
`pd.read_csv(path, dtype={"participant_id": str, "source_participant_id": str})`. Otherwise the same ID can be
counted once as a number and once as text.

## 3. Summarize: `heartshare_table_one_bdc.ipynb`

**1. Where is the run?** This step lists your run folders, newest first. Set `RUN_DIR` to the folder you
copied, then rerun the cell. The next cells load that run's own runtime and data.

**2. What is in it?** This step lists the studies, visits and variables in the run, with each variable's type.

**3. Choose what to summarize.** The defaults give a baseline table of every variable, with one column per study
plus an overall column. One setting matters now:

- **`STUDY_TOTALS`.** Without it, each study's N is the number of participants who have any data in the run,
  and the table labels that N as a lower bound. To use the study's count instead, copy it from the
  Participants column of the release notes, for example `{"HFN-NEAT": 110}`.

These settings are worth trying later:

- `COHORT_FILTER`: restrict the table to a subset, for example BMI ≥ 30.
- `STRATIFY`: add side-by-side subgroup columns.
- `LONGITUDINAL = True`: per-study tables and plots across visits.
- `CONTINUOUS_SUMMARIES`: mean ± SD instead of median [IQR].

**4. Table 1.** This step first shows how many participants were selected, then the table:

- continuous variables appear as median [IQR];
- categories appear as n (%);
- a variable measured in more than one way gets one row per measurement context.

**5. Figures.** Box plots for continuous variables, bar charts for categories, and overview figures.

**6. Export.** This step writes the table as CSV, Excel, Word and HTML, together with the analysis settings and
the participant selection counts. Everything goes into a `table_one/` folder inside the run folder.

## 4. Choose your own studies and variables

Once your first run works, change the selection in Steps 3 and 4 of the harmonization notebook.

**Start every new selection from Step 1.** Rerunning Step 1 gives the run a new Run ID, and with it a new
output folder. If you only rerun Step 5, the new run writes over the previous run's files. Then:

1. Edit Steps 3 and 4, and run them.
2. Do a dry run (Steps 5 and 6).
3. Do the real run.

### How to write the lists

`STUDIES`, `VARIABLES` and `DOMAINS` are Python lists. Follow these rules:

- **Brackets.** Put square brackets around the list.
- **Quotes.** Put each name in straight double quotes, for example `"HFN-NEAT"`.
- **Commas.** Put a comma after each name. A comma after the last name is fine.
- **One name per line, if you like.** A `#` at the start of a line switches that line off, so you can keep a
  name in the list without using it.
- **Exact names.** Names must match Step 2 exactly, including capital letters: `"HFN-NEAT"`, not `"NEAT"` or
  `"hfn-neat"`; `"lvef"`, not `"LVEF"`.

```python
STUDIES = [
    "HFN-NEAT",
    "HFN-RELAX",
    # "TOPCAT",
]
```

Here HFN-NEAT and HFN-RELAX are selected, and TOPCAT is switched off.

Three mistakes to watch for:

| Mistake | What happens |
|---|---|
| A missing comma, as in `["age" "sex"]` | Python joins the two names into `"agesex"`, which matches nothing. |
| Curly quotes (“ ”) pasted from email, Word or a PDF | The cell stops with a `SyntaxError`. Retype the quotes in the notebook. |
| A misspelled name | A misspelled study or domain name stops the notebook with an error that names it. A misspelled variable name does not: it appears in the dry run as missing for every study. If a variable is missing everywhere, check its spelling against Step 2. |

### Study names

| In the notebook | Study |
|---|---|
| `"HFN-EXACT"`<br>`"HFN-FIGHT"`<br>`"HFN-INDIE"`<br>`"HFN-IRONOUT"`<br>`"HFN-NEAT"`<br>`"HFN-RELAX"` | The six Heart Failure Network trials |
| `"TOPCAT"` | TOPCAT |
| `"CATHGEN"` | CATHGEN, Duke cardiac catheterization biorepository |
| `"CROU"` | Northwestern cardiac rehabilitation cohort |
| `"GRFW"` | Go Red for Women |
| `"Mayo"` | Mayo Clinic HFpEF amyloidosis screening study |
| `"SCAN-MP"` | SCAN-MP |
| `"UTSW"` | UT Southwestern cardiometabolic HFpEF cohort |
| `"WISE"` | Women's Ischemia Syndrome Evaluation (WISE) |

An empty list, `STUDIES = []`, selects all 14 studies.

### Domains

`DOMAINS` selects every variable in a domain. There are 19 domains:

`anthropometric`, `demographics`, `devices`, `ecg`, `echo`, `functional_testing`, `hemodynamic`, `imaging`,
`labs`, `lifestyle`, `medical_history`, `medications`, `other`, `outcomes`, `procedures`, `pulmonary`, `qol`,
`sleep`, `vitals`

Each variable belongs to one domain only, and it isn't always the one you'd expect. For example, ejection
fraction (`lvef`) is under `imaging`, not `echo`. Step 2 lists every variable under its domain.

### Examples

Copy an example into Steps 3 and 4, and replace both lists.

#### Two trials, a few variables

```python
STUDIES = ["HFN-NEAT", "HFN-RELAX"]

VARIABLES = ["age", "sex", "race", "bmi", "lvef", "nt_probnp"]
DOMAINS = []
```

#### All six HFN trials, whole domains plus a few more variables

```python
STUDIES = [
    "HFN-EXACT",
    "HFN-FIGHT",
    "HFN-INDIE",
    "HFN-IRONOUT",
    "HFN-NEAT",
    "HFN-RELAX",
]

VARIABLES = ["lvef", "nt_probnp", "kccq_score"]
DOMAINS = ["demographics", "vitals"]
```

The two lists are combined. This run gives every demographic and vital-sign variable, plus the three named
ones.

#### Every study, a few variables

```python
STUDIES = []

VARIABLES = ["age", "sex", "hf_phenotype", "creatinine", "bp_systolic", "bp_diastolic"]
DOMAINS = []
```

Not every study has every variable, and the dry run shows the gaps. For example, `kccq_score` is mapped in 6
of the 14 studies.

#### Everything for one study

```python
STUDIES = ["HFN-FIGHT"]

VARIABLES = []
DOMAINS = []
```

Leaving both `VARIABLES` and `DOMAINS` empty selects every mapped variable.

### Visits and run size

- **Baseline or all visits.** `BASELINE_ONLY = True` (Step 5) keeps baseline visits only. Set it to `False` to
  include follow-up visits.
- **Run size.** A few variables across all 14 studies works fine in one run. For all variables, or all visits,
  run one study at a time: TOPCAT alone produces about 1.4 million rows at all visits.

### In the Table One notebook

Table One's Step 3 has its own `STUDIES` and `VARIABLES` lists, written the same way. They choose from what is
already in the run. The order of `VARIABLES` sets the order of rows in the table, for example:

```python
VARIABLES = ["age", "sex", "bmi", "lvef", "nt_probnp"]
STUDIES = []
```

## 5. Save your work and record what you ran

- Results are written under `/sbgenomics/workspace/output-files/`. To keep your results and working notebooks,
  use Data Studio's **Save to Project Files**. [VERIFY: the harmonize notebook's Step 1 comment says this
  folder syncs to the project automatically; the README says to save it.]
- Record three things with your results:
  - the release version, `v1.0.0`;
  - the runtime;
  - the notebook commit.

  The run's `manifest.json` records the release and runtime. `notebook_commit.txt` in your analysis folder
  records the notebook commit.
- **Keep participant-level data on BDC.** Don't download it or use it on your own computer. The box
  "Keep HeartShare data on BDC" at the top explains what this covers.

Before starting any analysis, read the release notes' "What to know when analyzing" section.

**Questions or problems:** Ryan Sisk, r-sisk@northwestern.edu. Please include:

- the study, variable and visit;
- the notebook step;
- the release version and notebook commit;
- any error message.

Remove participant-level values first.
