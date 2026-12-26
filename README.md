
# MacroSwap

**A Machine Learning-Based Food Alternative Recommendation System for Fitness Enthusiasts Using Macronutrient Similarity**

Final Project | CpE Elective 1

## Project Overview

MacroSwap is a machine learning-based web application that helps fitness enthusiasts find alternative foods with similar nutritional values when their preferred food is unavailable.

The system uses Nearest Neighbors to recommend food alternatives based on protein, carbohydrates, and fat.

## Objectives

- Recommend food alternatives based on macronutrient similarity.
- Allow users to search for food or manually enter nutritional values.
- Compare the nutritional content of recommended foods.
- Help users maintain their macronutrient targets.

## System Features

- Searchable catalog of 9,334 food records
- Manual macronutrient input
- Food category filtering
- Adjustable serving size
- Top five food recommendations
- Close and approximate match identification
- Macronutrient comparison chart
- Input validation and warnings

## Dataset

The combined experimental dataset consists of food records from two sources.

| Dataset | Food Records |
|---|---:|
| USDA FoodData Central SR Legacy | 7,793 |
| Philippine Food Composition Tables (PhilFCT) | 1,541 |
| Total | 9,334 |

### Dataset Sources

- USDA FoodData Central: https://fdc.nal.usda.gov/download-datasets/
- DOST-FNRI PhilFCT: https://i.fnri.dost.gov.ph/fct/library
- Third-party PhilFCT extraction: https://github.com/nedpals/fct-fnri-api

### Selected Features

| Feature | Unit |
|---|---|
| Protein | g per 100 g |
| Carbohydrates | g per 100 g |
| Fat | g per 100 g |
| Energy | kcal per 100 g |

Energy is displayed for reference but is not included in model ranking.

## Data Preprocessing

- Selected relevant nutritional attributes.
- Converted nutrient values into numerical format.
- Checked missing values and nutrient units.
- Removed invalid records and exact duplicates.
- Assigned food identifiers.
- Applied feature scaling.

## Dataset Splitting

The dataset was divided using source-stratified random splitting with a random state of 42.

| Dataset Partition | Records |
|---|---:|
| Reference | 7,467 |
| Validation | 933 |
| Testing | 934 |
| Total | 9,334 |

## Machine Learning Models

Three recommendation approaches were evaluated:

1. Rule-based recommendation (baseline)
2. Nearest Neighbors
3. K-Means clustering

Nearest Neighbors was selected using RobustScaler and Euclidean distance. It achieved an unrestricted validation threshold compliance of 93.27%.

The selected model was refitted using the complete food catalog and exported using Joblib for application integration.

## Model Evaluation

A recommendation is considered a close match when all three experimental thresholds are satisfied.

| Macronutrient | Maximum Difference per 100 g |
|---|---:|
| Protein | 3 g |
| Carbohydrates | 3 g |
| Fat | 2 g |

These thresholds are experimental and are not clinical or dietary standards.

### Test Benchmark Results

| Method | Scope | Compliance (%) | Mean Deviation (g) |
|---|---|---:|---:|
| Rule-based | Unrestricted | 91.88 | 0.5372 |
| Rule-based | Same category | 76.45 | 1.2047 |
| Nearest Neighbors | Unrestricted | 92.87 | 0.5693 |
| Nearest Neighbors | Same category | 77.71 | 1.2137 |
| K-Means | Unrestricted | 90.69 | 0.5860 |
| K-Means | Same category | 75.63 | 1.2826 |

Nearest Neighbors achieved the highest threshold compliance, while the rule-based approach achieved a lower mean deviation.

Threshold compliance measures the percentage of requested recommendation slots satisfying all three nutritional thresholds. It is not classification accuracy.

## System Workflow

1. The user selects a food or enters macronutrient values.
2. The system validates the input.
3. Nutritional features are scaled.
4. The Nearest Neighbors model identifies similar foods.
5. The application displays the top food alternatives.
6. The user compares the nutritional values of the recommendations.

## Technologies Used

- Python 3.13
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Joblib
- Google Colab
- Visual Studio Code
- HTML and CSS

## How to Use

1. Open the MacroSwap application.
2. Select Get Started or Food Finder.
3. Search for a food or manually enter its nutritional values.
4. Select a food category if needed.
5. Enter the desired serving size.
6. Click Find Alternatives.
7. Review the recommendations and nutritional comparison chart.

## Limitations

- Recommendations are based on macronutrient similarity only.
- Food availability, price, taste, and cooking suitability are not considered.
- Allergies and medical dietary requirements are not evaluated.
- Food categories from different sources are not fully harmonized.
- User satisfaction has not been evaluated.
- The evaluation benchmark is not independent.
- PhilFCT measurement comparability and redistribution permissions require further verification.

## Repository Access

This public repository contains the academic project documentation.

The original implementation, processed food catalog, and trained model are maintained in a separate private repository. Dataset and model redistribution are restricted pending permission verification.

## AI Usage Disclosure

ChatGPT was used to assist with project planning, code development, debugging, interface design, documentation, and technical explanations. AI-generated imagery was also used in the application interface.

## Academic Purpose

MacroSwap was developed as a final project for CpE Elective 1. It is an experimental food recommendation system and is not intended to replace professional dietary or medical advice.
