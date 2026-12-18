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

### 3. Results

- `Group22_results_tables.xlsx` – Statistical results tables.

- `F3_forest_plot_by_category.png` – Within-category incidence
  rate ratios from the pooled interaction model, with 95%
  confidence intervals (Figure F3).

The B2 flagged-review checks are provided as six separate CSV
files and are not included in the Excel workbook.

### 4. Supplementary Research Files

#### B2 – Flagged-review checks

The following six CSV files contain 20 flagged reviews per
feature per category for the inspection of recommendation
and absolutist expressions:

- `B2_All_Beauty_absolutist_rate_20_flagged.csv`
- `B2_All_Beauty_recommendation_rate_20_flagged.csv`
- `B2_Office_Products_absolutist_rate_20_flagged.csv`
- `B2_Office_Products_recommendation_rate_20_flagged.csv`
- `B2_Video_Games_absolutist_rate_20_flagged.csv`
- `B2_Video_Games_recommendation_rate_20_flagged.csv`

These files support the manual inspection of the two
text-based features discussed in the report.

#### Section G – Hand-coding

- `G_handcoding_All_Beauty.csv`
- `G_handcoding_Office_Products.csv`
- `G_handcoding_Video_Games.csv`

These files document the hand-coding exercise involving
30 pilot reviews per category, classified as search,
experience, mixed or neither.

The hand-coding exercise supports the assessment of the
provisional product-type classifications discussed in
the report.

#### Section H – AI coding and validation

- `H_validation_30.csv` – Human annotations for the
  30-review validation sample.

- `H_ai_coding_raw.csv` – Raw AI coding outputs for the
  supplementary review breadth and depth analysis.

- `H_AI_record.txt` – Documentation of AI use in the
  supplementary coding analysis.

The AI coding analysis is supplementary. AI-coded variables
were not included in the main statistical models.

## How to Reproduce

1. Run the category-specific notebooks in Google Colab to
   reproduce the data preparation and review samples.
   The preliminary modelling outputs in the Office Products
   and All Beauty notebooks are not the final reported results.

2. Place the three `*_sample_20000.csv` files, the pilot files
   and `Warriner_VAD_Lexicon.xlsx` in the following Google
   Drive directory:

   `My Drive/reviews_project/`

3. Download the supplementary research files from this
   repository and place them in the following directory:

   `My Drive/reviews_project/results/`

   These include:

   - `B2_*_20_flagged.csv` – Six flagged-review inspection files.
   - `G_handcoding_*.csv` – Three category-specific hand-coding files.
   - `H_validation_30.csv` – Human validation sample.
   - `H_ai_coding_raw.csv` – Raw AI coding outputs.
   - `H_AI_record.txt` – AI usage documentation.

   The wildcard `*` represents the relevant category or
   feature names.

   The hand-coding and validation CSV files are required
   to reproduce the corresponding analyses in Sections G and H.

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
        ├── B2_*_20_flagged.csv
        ├── G_handcoding_*.csv
        ├── H_validation_30.csv
        ├── H_ai_coding_raw.csv
        └── H_AI_record.txt
```

## Data and Access Notes

The original Amazon review datasets, full category-level
review samples, feature datasets and the Warriner VAD Lexicon
are not included in this repository due to data licensing
and access considerations.

The large `*_features_final.csv` files and
`H_coding_sample.csv` are not included in this repository.

Selected supplementary files supporting the B2 flagged-review
checks, Section G hand-coding and Section H AI coding and
validation analyses are provided to support research
transparency and reproducibility.

The Gemini API key is not included in this repository.
Users must provide their own API key when running the
Gemini API calls.

The category-specific notebooks document the procedures
for reproducing the review samples. The integrated group
notebook documents the final modelling specifications
and analytical procedures used to produce the reported
findings.
