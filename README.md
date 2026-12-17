# What makes an online review helpful?

**BU7154 Foundations of Business Analytics**  
**Group 22**

## Research Question

Which review features predict helpful votes on Amazon before votes
accumulate, and do the effects differ by product type?

## Data

Amazon Reviews 2023 (McAuley Lab, UC San Diego).

A random sample of 20,000 reviews per category
(seed: `BU7154G22`) was selected from three product categories:

- **Office_Products** – Search products
- **All_Beauty** – Experience products
- **Video_Games** – Experience / Hedonic products

Total sample size: 60,000 reviews.

## Files

### 1. Category-specific notebooks

- Office_Products notebook (Steps 1–8)
- All_Beauty notebook (Steps 1–8)
- Video_Games notebook (Steps 1–8)

These notebooks cover:

- Data downloading
- Reservoir sampling
- Initial data exploration
- Feature construction

### 2. Main analysis notebook

`Group22_Steps4b-7_and_Integration.ipynb`

This notebook covers:

- Text variable construction
- Model preparation
- Poisson regression
- Negative Binomial regression
- Logistic regression robustness checks
- Pooled cross-category models with interaction terms
- Gemini coding of review breadth and depth

### 3. Results

- `Group22_results_tables.xlsx` – Results tables.
- `F3_forest_plot_by_category.png` – Estimated effects by category.

## How to Reproduce

1. Run each category-specific notebook in Google Colab
   (Steps 1–8).

2. Place the three `*_sample_20000.csv` files, the pilot files
   and `Warriner_VAD_Lexicon.xlsx` in the following Google
   Drive directory:

   `My Drive/reviews_project`

3. Open and run:

   `Group22_Steps4b-7_and_Integration.ipynb`

   Select **Runtime > Run all** in Google Colab.

4. Section H requires a Gemini API key stored as a Google
   Colab secret.

## Data and Access Notes

The original Amazon review datasets, sampled CSV files,
feature CSV files and the Warriner VAD Lexicon are not
included in this repository due to data licensing and
access considerations.

The Gemini API key is not included in this repository.

The category-specific notebooks provide the procedures
for reproducing the review samples.
