# What makes an online review helpful?

**BU7154 Foundations of Business Analytics**  
**Group 22**

## Research Question

Which review features available at posting predict helpful votes
on Amazon, and do their associations differ across product categories?

## Data

Amazon Reviews 2023 (McAuley Lab, UC San Diego).

Using reservoir sampling and the group seed `BU7154G22`,
20,000 usable reviews were randomly selected from each of
three product categories:

- **Office_Products** – Search-oriented (working label; not confirmed by pilot hand-coding)
- **All_Beauty** – Experience-oriented
- **Video_Games** – Experience-oriented with a hedonic component

These classifications are provisional analytical labels rather
than definitive product-type classifications. The analysis examines
differences across Amazon categories rather than the causal effect
of product type.

Total sample size: 60,000 reviews.

A pilot sample of 200 reviews was selected from each category
for inspection and coding. Pilot reviews were not added as
additional observations.

## Files

### 1. Category-specific notebooks

- `Office_Products_Steps1-8.ipynb`
- `All_Beauty_Steps1-8.ipynb`
- `Video_Games_Steps1-8.ipynb`

These notebooks cover:

- Data downloading
- Reservoir sampling
- Initial data exploration
- Feature construction

#### Note on Preliminary and Final Analyses

The Office Products and All Beauty notebooks also contain
preliminary single-category modelling runs covering Steps 4b–7.

These analyses were exploratory and were subsequently revised
during the integrated Group 22 analysis. Differences in variable
construction, missing-value handling and model specifications
may lead to differences between preliminary outputs and the
final reported results.

The preliminary model estimates and interpretations should not
be treated as final findings.

The final modelling specifications, statistical estimates and
cross-category findings presented in the report are based on
`Group22_Steps4b-7_and_Integration.ipynb`.

### 2. Main analysis notebook

`Group22_Steps4b-7_and_Integration.ipynb`

This notebook covers:

- Text variable construction
- Model preparation and diagnostic checks
- Poisson regression
- Negative binomial regression
- Logistic regression robustness checks
- Posting-time predictive model comparisons
- Pooled cross-category models with interaction terms
- Hand-coding analysis of product attributes
- Supplementary Gemini coding of review breadth and depth
- Human validation of AI-generated coding

This notebook is the reference for the final statistical
analyses and reported findings.

### 3. Results and Supplementary Tables

- `Group22_results_tables.xlsx` – Statistical results and
  supplementary tables referenced in the report, including
  Tables B1, B2, C1–C2, D3–D5, F1–F2b, G2 and H1–H5.

- `F3_forest_plot_by_category.png` – Within-category incidence
  rate ratios from the pooled interaction model, with 95%
  confidence intervals (Figure F3).

The supplementary tables provide additional statistical results,
model diagnostics, cross-category comparisons, hand-coding
summaries and AI validation results referenced in the report.

## How to Reproduce

1. Run the category-specific notebooks in Google Colab to
   reproduce the data preparation and review samples.
   The preliminary modelling outputs in the Office Products
   and All Beauty notebooks are not the final reported results.

2. Place the three `*_sample_20000.csv` files, the pilot files
   and `Warriner_VAD_Lexicon.xlsx` in the following Google
   Drive directory:

   `My Drive/reviews_project/`

3. To reproduce Sections G and H, ensure that the following
   additional CSV files are available in:

   `My Drive/reviews_project/results/`

   - `G_handcoding_*.csv` – Completed hand-coding files for Section G.
   - `H_validation_30.csv` – Human validation sample for Section H.
   - `H_ai_coding_raw.csv` – Raw AI coding outputs for Section H.

   The wildcard `*` represents the relevant category names.
   Completed human annotations are required to reproduce
   the reported hand-coding results.

4. Running the Gemini API calls in Section H requires a Gemini
   API key stored as a Google Colab secret.

5. Open the integrated group notebook:

   `Group22_Steps4b-7_and_Integration.ipynb`

   Once all required files and credentials are available,
   select **Runtime > Run all** in Google Colab.

### Expected Google Drive Directory Structure

```text
My Drive/
└── reviews_project/
    ├── *_sample_20000.csv
    ├── [pilot CSV files]
    ├── Warriner_VAD_Lexicon.xlsx
    └── results/
        ├── G_handcoding_*.csv
        ├── H_validation_30.csv
        └── H_ai_coding_raw.csv
```

## Data and Access Notes

The original Amazon review datasets, sampled CSV files,
feature CSV files and the Warriner VAD Lexicon are not
included in this repository due to data licensing and
access considerations.

The supplementary statistical results, hand-coding summaries
and AI validation results referenced in the report are
provided in `Group22_results_tables.xlsx`.

Underlying hand-coding and validation files may contain
original review text and are not distributed through the
public repository. Access to the completed input files is
required to reproduce the corresponding analyses in
Sections G and H.

The Gemini API key is not included in this repository.
Users must provide their own API key when running the
Gemini API calls.

The category-specific notebooks document the procedures
for reproducing the review samples. The integrated group
notebook documents the final modelling specifications
and analytical procedures used to produce the reported
findings.





