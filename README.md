# Social Anxiety Analysis

An exploratory data analysis (EDA) of a public social anxiety dataset, looking at how demographics, lifestyle habits, physiological indicators, and mental-health variables relate to whether a person is classified as socially anxious.

The analysis covers data cleaning, feature reclassification and binning, KPI-style breakdowns, univariate, bivariate and multivariate statistical testing, and a few targeted follow-up analyses.

> **Note:** This is a descriptive, associational analysis. It shows statistical relationships, **not** cause and effect.

---

## Repository contents

| File | Description |
| --- | --- |
| `social_anxiety_dataset.csv` | Data |
| `SocialAnxietyAnalysis.ipynb` | The full analysis notebook (cleaning, EDA, statistical tests, plots) |
| `Report.pdf` | Written report of the project (in Persian / Farsi) |

---

## Dataset

The data is based on [Social Anxiety Dataset on Kaggle](https://www.kaggle.com/datasets/natezhang123/social-anxiety-dataset?select=enhanced_anxiety_dataset.csv) with a little modification.

- **Size:** 2,030 observations, 22 variables initially
- **Target:** `is_Anxious` (binary: 1 = classified as socially anxious, 0 = not)
- **Variable types:**
  - *Demographic:* age, gender, occupation
  - *Lifestyle:* sleep hours, physical activity, caffeine intake, alcohol consumption, smoking, diet quality
  - *Physiological:* heart rate, breathing rate, sweating level, dizziness
  - *Mental health / context:* stress level, anxiety level (1-10), family history of anxiety, recent major life event, medication, therapy sessions per month

The raw file also contained a `Target` column identical to `is_Anxious` in every row, so it was dropped as redundant.

---

## Methodology

### 1. Data cleaning
- **Missing values:** `Therapy History` was ~90% missing and was dropped. Low-missingness categoricals (`Gender`, `Smoking`, `Medication`, `Diet Quality`) were imputed with the mode; `Age` and `Sleep Hours` with the mean; `Caffeine Intake` with the median (skewed).
- **Outliers:** Detected with the IQR rule and reviewed per variable using domain knowledge rather than removed blindly. Plausible extremes (e.g. very short or long sleep, high physical activity, high anxiety level or therapy sessions) were kept.
- **Invalid values fixed:**
  - Negative values in sleep, physical activity, caffeine and alcohol were replaced with the median of valid values.
  - 30 rows with caffeine ≈ 1500 mg/day (far above the IQR upper bound of ~710 mg and the ~400 mg/day safe level) were replaced with the median.
  - 30 rows with a resting heart rate ≈ 220 bpm were replaced with the median.
  - 30 rows with a stress level of 15 (valid range is 1-10) were set to the mode (10).
- **Duplicates:** None found.

### 2. Reclassification
`Occupation` (13 categories) was grouped into 7 broader categories so that each group has enough observations:

| Group | Occupations |
| --- | --- |
| High Stress/Responsibility | Doctor, Nurse, Lawyer |
| Education/Guidance | Teacher, Student |
| Technical/Analytical | Engineer, Scientist |
| Creative/Expressive | Musician, Artist |
| Physical/Athletic | Athlete |
| Service/Support | Chef |
| Other | Freelancer, unspecified |

### 3. Binning
Numeric variables were converted into a small number of balanced categories for group comparisons:

| Variable | Bins |
| --- | --- |
| Age | young (0-30), middle (31-45), older (46-64) |
| Sleep hours | insufficient (0-7), sufficient (8-11) |
| Physical activity | low (0-3 hrs/week), active (4-9 hrs/week) |
| Caffeine | low (0-275 mg/day), high (276-599 mg/day) |
| Alcohol | low (0-10 drinks/week), high (11-19 drinks/week) |
| Heart rate | low (60-92 bpm), high (93-119 bpm) |
| Breathing rate | low (12-21 /min), high (22-29 /min) |
| Therapy sessions | low (0-2 /month), high (3-10 /month) |
| Stress level | low (1-4), moderate (5-7), high (8-10) |
| Sweating level | low (1-2), high (3-5) |
| Diet quality | low (1-3), moderate (4-6), high (7-10) |
| Anxiety level | low (1-2), moderate (3-4), high (5-10) |

### 4. Statistical analysis
- **Univariate:** descriptive statistics, skewness/kurtosis, IQR outliers, Shapiro-Wilk normality test, chi-square goodness-of-fit.
- **Bivariate:**
  - numeric vs. numeric → Spearman correlation (the data is not normally distributed)
  - numeric vs. binary categorical → Mann-Whitney U
  - numeric vs. multi-level categorical → Kruskal-Wallis
  - categorical vs. categorical → chi-square test of independence
  - 95% confidence intervals (normal approximation) for the proportion of anxious people among smokers vs. non-smokers
- **Multivariate:** three-way contingency table and chi-square test (therapy sessions × medication × anxiety status), plus mean anxiety level by smoking × gender.

---

## Key findings

**Overall, 10.34% of the sample is classified as socially anxious.** Anxiety rates by group:

**Lifestyle**
- Higher with insufficient sleep (~16% vs. under 1% for sufficient sleep)
- Higher with low physical activity (~17.5% vs. ~1%)
- Higher with high caffeine intake (~19% vs. ~2%)
- Higher with high alcohol consumption (~13% vs. ~8%)
- Higher among smokers (~13% vs. ~6.5%); the 95% confidence intervals support this
- Higher with low diet quality (~19.5% low, ~9% moderate, ~1.5% high)

**Physiological and psychological indicators**
- Higher with elevated heart rate (~17% vs. ~4%) and breathing rate (~15.5% vs. ~5%)
- Higher with more sweating (~15% vs. ~2%)
- Much higher with high stress (~26%)
- Mean heart rate and breathing rate rise with anxiety level, with the clearest jump between moderate and high anxiety

**Background and context**
- Higher with a family history of anxiety (~16.5% vs. ~4%)
- Higher after a recent major life event (~12.8% vs. ~7.7%)
- Higher among people reporting dizziness (~14% vs. ~6.5%)
- Lowest in the oldest age group (~4.5%), compared with ~13-14% in the younger and middle groups
- Occupation and gender show only small differences; Technical/Analytical roles are the highest occupation group (~12.8%)

**Other results**
- People with a family history of anxiety attend more therapy sessions per month.
- Sleep hours and caffeine intake have a weak negative Spearman correlation (ρ ≈ -0.17, p < 0.05).
- Sleep and physical activity are weakly positively correlated (ρ ≈ 0.12, p < 0.05).
- Alcohol vs. breathing rate (ρ ≈ 0.03, p ≈ 0.13) and heart rate vs. caffeine (ρ ≈ 0.04, p ≈ 0.10) show no significant correlation.
- The three-way chi-square test found a strong association between therapy sessions, medication and anxiety status.
- Smoking is associated with higher mean anxiety levels across all genders, with the largest effect in men.

### Caveats
- All findings are **correlational**. For example, people with high anxiety may attend more therapy, so higher therapy use alongside higher anxiety does not mean therapy causes anxiety.
- Anxiety rates among the "low" and "moderate" anxiety-level bins (and the "low" stress bin) are essentially 0%, which suggests `is_Anxious` may be closely tied to `Anxiety Level` and `Stress Level` in this dataset. Take that into account before using those variables as predictors in any future modeling.
- Several cleaning steps replaced invalid values with medians/modes, which reduces variance slightly.
- The dataset appears to be a curated or synthetic public dataset, so results may not generalize to real-world populations.

---

## Getting started

### Requirements
- Python 3.9+
- `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `jupyter`

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

### Run the notebook
Launch Jupyter and run all cells:

```bash
jupyter notebook SocialAnxietyAnalysis.ipynb
```

---

## About this project

This is a group project created during the [Quera](https://quera.ir) data science bootcamp.

**Team members**

- Hosein Akbari
- Maryam Anvaripour
- Atena Boozhmehrani
- Amir Harati
- Selva Matini
- Hadis Rasooli
