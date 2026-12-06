# Student Depression in Bangladesh: Exploratory Data Analysis & Visual Story

An end-to-end Exploratory Data Analysis (EDA) examining the prevalence, demographic distribution, and behavioral risk factors of depression among university students in Bangladesh. This repository contains the analytical notebooks, statistical summaries, visual charts, and the full illustrated report.

---

## Project Overview

Mental health challenges among higher-education students are shaped by overlapping academic, financial, lifestyle, and demographic pressures. Using a survey dataset of Bangladeshi university students, this project investigates how factors such as academic workload, sleep duration, financial stress, dietary habits, and family history correlate with self-reported depression.

### Core Research Questions
1. What is the overall prevalence of depression across the surveyed student population?
2. How do demographic variables (age, gender, academic degree/level, and city) relate to depression rates?
3. Which academic and lifestyle stressors (academic pressure, study satisfaction, CGPA, sleep duration, dietary habits, and financial stress) show the strongest association with depression?
4. How do compounding risk factors (e.g., high academic pressure combined with short sleep duration or financial strain) elevate vulnerability?

---

## Key Findings

* **High Baseline Prevalence:** A substantial proportion of surveyed students report experiencing depressive symptoms, underscoring the urgency of campus-level mental health support.
* **Academic Pressure & Sleep Deficit:** Students reporting high academic pressure alongside fewer than 5 hours of sleep exhibit markedly higher depression rates than peers with balanced schedules.
* **Financial Stress as a Major Driver:** Financial strain consistently emerges as one of the strongest socio-economic predictors of student distress across degree levels.
* **Compounding Risk Factors:** Multi-variable cross-tabulations show that students with a family history of mental illness or prior suicidal ideation experience sharply amplified risk when exposed to acute academic or financial stressors.
* **Lifestyle & Dietary Patterns:** Unhealthy dietary routines and low study satisfaction correlate closely with elevated depression prevalence, acting as observable behavioral indicators.

---

## Repository Structure

```text
student-depression-eda/
│
├── data/
│   └── student_depression_dataset.csv          # Raw survey dataset
│
├── notebooks/
│   └── student_depression_eda.ipynb            # Data cleaning, statistical tests, and visualization code
│
├── figures/
│   ├── fig01_overall_prevalence.png            # Overall depression distribution
│   ├── fig02_gender_age_distribution.png       # Demographic breakdown by age & gender
│   ├── fig03_academic_pressure.png             # Depression across academic pressure levels
│   ├── fig04_sleep_duration.png                # Impact of sleep duration on mental health
│   ├── fig05_financial_stress.png              # Financial stress vs. depression prevalence
│   ├── fig06_dietary_habits.png                # Lifestyle and dietary habit correlations
│   ├── fig07_cgpa_study_satisfaction.png       # Academic performance and satisfaction trends
│   ├── fig08_degree_city_comparison.png        # Regional and degree-level comparisons
│   ├── fig09_family_history_risk.png           # Family history and prior risk indicators
│   ├── fig10_multivariate_heatmap.png          # Correlation matrix of key numeric/ordinal features
│   └── fig11_compounding_risk_profiles.png     # Compounding stressor interaction analysis
│
├── reports/
│   └── student_depression_visual_story.pdf     # Full illustrated analytical report (Figures 1–11)
│
└── README.md                                   # Project documentation and summary
```

---

## Methodology

1. **Data Cleaning & Preprocessing:**
   * Standardized categorical labels (sleep duration brackets, dietary habits, degree classifications).
   * Handled missing or anomalous entries and verified data types across demographic and Likert-scale variables.
2. **Univariate & Bivariate Analysis:**
   * Examined feature distributions and calculated conditional depression rates across demographic, academic, and lifestyle cohorts.
3. **Multivariate & Interaction Exploration:**
   * Evaluated correlation structures and multi-factor heatmaps to identify how overlapping stressors interact.
4. **Visual Storytelling:**
   * Synthesized 11 publication-ready charts into a cohesive narrative report (`student_depression_visual_story.pdf`) designed for educators, policymakers, and student wellness advocates.

---

## Getting Started

### Prerequisites
Ensure you have Python 3.9+ installed along with standard data analysis libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Running the Analysis
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/student-depression-eda.git
   cd student-depression-eda
   ```
2. Launch Jupyter Notebook to explore or reproduce the figures:
   ```bash
   jupyter notebook notebooks/student_depression_eda.ipynb
   ```
3. Read the complete narrative and view all 11 charts in `reports/student_depression_visual_story.pdf`.

---

## Disclaimer

This analysis is intended strictly for educational, statistical, and public-health awareness purposes. Survey indicators reflect self-reported responses and should not be interpreted as clinical diagnoses.