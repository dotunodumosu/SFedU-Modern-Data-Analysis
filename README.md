# Modern Data Analysis | Southern Federal University (SFedU)

An academic portfolio documenting practical work in Python programming, data analysis, numerical computing, data manipulation, and statistical visualization.

This repository contains selected coursework completed as part of my MSc studies at Southern Federal University (SFedU). Each assignment is organized with its relevant notebook, submission document, dataset, and supporting materials where available.

## Assignment Gallery

### 1. California Housing — Exploratory Data Analysis and Preprocessing

An exploratory analysis of the California Housing dataset, covering data inspection, missing-value analysis, descriptive statistics, correlation analysis, categorical variables, and preprocessing.

**Selected visualizations**

| Pearson Correlation Matrix | Correlation with Median House Value |
|---|---|
| ![Pearson Correlation Matrix](assets_figures/gallery/california_housing/Pearson_Correlation_Matrix.png) | ![Correlation with Median House Value](assets_figures/gallery/california_housing/Correlation_With_Median_House_Value.png) |

| House Value by Ocean Proximity | Income Quartile Heatmap |
|---|---|
| ![House Value by Ocean Proximity](assets_figures/gallery/california_housing/House_Value_By_Ocean_Proximity.png) | ![Income Quartile Heatmap](assets_figures/gallery/california_housing/Income_Quartile_Heatmap.png) |

**Assignment files**

- [Jupyter Notebook](California_Housing_Data_Analysis/MDA_1st_Lab_Data_Analysis_Submission_Odumosu_Oluwasomidotun.ipynb)
- [PDF Submission](California_Housing_Data_Analysis/MDA_1st_Lab_Data_Analysis_Submission_Odumosu_Oluwasomidotun.pdf)
- [HTML Report](California_Housing_Data_Analysis/MDA_1st_Lab_Data_Analysis_Submission_Odumosu_Oluwasomidotun.html)
- [Dataset](California_Housing_Data_Analysis/housing.csv)

### 2. Matplotlib — Pyplot Visualization

Practical work using Matplotlib to create and customize plots, including multiple data series, scatter plots, histograms, and annotated visualizations.

**Selected visualizations**

| Multiple Styled Series | Scatter Plot |
|---|---|
| ![Multiple Styled Series](assets_figures/gallery/matplotlib/Multiple_Styled_Series.png) | ![Scatter Plot](assets_figures/gallery/matplotlib/Scatter_Plot_With_Data_Columns.png) |

| Histogram | Annotated Local Maximum |
|---|---|
| ![Histogram](assets_figures/gallery/matplotlib/Histogram_Of_Simulated_Values.png) | ![Annotated Local Maximum](assets_figures/gallery/matplotlib/Annotated_Local_Maximum.png) |

**Assignment file**

- [Matplotlib Jupyter Notebook](Matplotlib_Pyplot_Task_04/Odumosu_MDA_Task_1a_Matplotlib_Pyplot_.ipynb)

### 3. Seaborn — Statistical Data Visualization

Practical use of Seaborn for statistical visualization, including regression analysis, categorical comparisons, and correlation heatmaps.

**Selected visualizations**

| Bill and Tip Regression | Tip Percentage by Day |
|---|---|
| ![Bill and Tip Regression](assets_figures/gallery/seaborn/Bill_And_Tip_Regression.png) | ![Tip Percentage by Day](assets_figures/gallery/seaborn/Tip_Percentage_By_Day.png) |

| Mean Tip Percentage by Meal | Correlation Matrix |
|---|---|
| ![Mean Tip Percentage by Meal](assets_figures/gallery/seaborn/Mean_Tip_Percentage_By_Meal.png) | ![Seaborn Correlation Matrix](assets_figures/gallery/seaborn/Correlation_Matrix.png) |

**Assignment file**

- [Seaborn Jupyter Notebook](Matplotlib_Pyplot_Task_04/Modern_Data_Analysis_Task_4_Seaborn_Odumosu.ipynb)

### 4. Pandas Lab 3 — Data Manipulation and Analysis

Practical exercises using pandas for working with structured data, data manipulation, and analysis.

**Assignment files**

- [Final Jupyter Notebook](Pandas_Lab_3_Task_03/Modern_Data_Analysis_Pandas_Lab3_Final_Submission_Odumosu.ipynb)
- [Final PDF Submission](Pandas_Lab_3_Task_03/Modern_Data_Analysis_Pandas_Lab3_Final_Submission_Odumosu.pdf)
- [Earlier Notebook](Pandas_Lab_3_Task_03/Modern_Data_Analysis_Pandas_Lab3_Odumosu.ipynb)

### 5. Python Lab 0 — Python Fundamentals

Practical exercises covering introductory Python programming concepts.

**Assignment files**

- [Jupyter Notebook](Python_Lab_0_Task_01/Odumosu_Oluwasomidotun_Python_Lab_0_Task1.ipynb)
- [PDF Submission](Python_Lab_0_Task_01/MDA_Task1_Odumosu_Oluwasomidotun.pdf)
- [Presentation Notes](Python_Lab_0_Task_01/Task%201%20presentation.txt)

### 6. Python Lab 1 — Python Programming

Practical exercises focused on Python programming and problem-solving.

**Assignment files**

- [PDF Submission](Python_Lab_1_Task_02/Modern_Data_Analysis_Task_2_Odumosu.pdf)
- [Presentation Notes](Python_Lab_1_Task_02/Task%202%20presentation.txt)

### 7. Flight Price Prediction - Exploratory Data Analysis and Preprocessing

A preliminary data analysis and preprocessing study using the Kaggle Flight Price Prediction dataset. The analysis examines flight characteristics, ticket-price distributions, numerical relationships and differences between Economy and Business travel classes.

**Analysis and preprocessing tasks**

- Inspected dataset structure, variables and data quality.
- Checked missing values and duplicate flight records.
- Created a categorical route feature from source and destination cities.
- Applied descriptive statistics and visual analysis to numerical variables.
- Examined categorical variables and group comparisons.
- Investigated correlations and potential outliers using the IQR method.
- Demonstrated missing-value treatment decisions and one-hot encoding.
- Documented findings and preprocessing decisions.

**Key findings**

- The dataset contains 300,153 flight records and 12 original columns.
- No missing values were detected in the selected dataset.
- The `Unnamed: 0` index-like column was excluded from duplicate detection and working analysis.
- Ticket-price distributions differ substantially between Economy and Business classes.
- Potential outliers were retained because unusual fares are not automatically data errors.
- The analysis is exploratory and does not establish causal relationships.

**Assignment files**

- [Jupyter Notebook](Flight_Price_Prediction_Task_05/MDA_DataPreprocessing_PDA_Variant9_Odumosu_Oluwasomidotun.ipynb)
- [PDF Submission](Flight_Price_Prediction_Task_05/MDA_DataPreprocessing_PDA_Variant9_Odumosu_Oluwasomidotun.pdf)

**Visualisation gallery**

| Ticket Price Distribution | Price Distribution by Class |
|---|---|
| ![Flight Price Distribution](Flight_Price_Prediction_Task_05/visualizations/flight_price_distribution.png) | ![Price Distribution by Class](Flight_Price_Prediction_Task_05/visualizations/price_distribution_by_class.png) |

| Average Price by Airline and Class | Average Price by Number of Stops |
|---|---|
| ![Airline Price by Class](Flight_Price_Prediction_Task_05/visualizations/airline_price_by_class.png) | ![Average Price by Stops](Flight_Price_Prediction_Task_05/visualizations/average_price_by_stops.png) |

| Flight Duration vs Ticket Price | Numerical Correlation Heatmap |
|---|---|
| ![Duration vs Price](Flight_Price_Prediction_Task_05/visualizations/duration_vs_price_scatterplot.png) | ![Flight Price Correlation Heatmap](Flight_Price_Prediction_Task_05/visualizations/flight_price_correlation_heatmap.png) |

**Dataset source**

The original dataset is available from [Kaggle - Flight Price Prediction](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction). Download the CSV separately and place it beside the notebook before executing it.

---

### 8. KNN and Linear Models Lab 2 — Classification and Regression

This assignment investigates supervised machine learning using K-Nearest Neighbours (KNN), Perceptron, and Stochastic Gradient Descent (SGD). It combines theoretical explanations, practical implementation, cross-validation, model evaluation, and visual analysis.

**Key analytical tasks**

- Explained KNN classification, regression, distance metrics, and majority voting.
- Investigated the influence of feature scaling on KNN classification.
- Compared Euclidean and Manhattan distance metrics for regression.
- Applied cross-validation and hyperparameter selection.
- Implemented and evaluated Perceptron and SGD classification models.
- Examined convergence behaviour and two-dimensional decision boundaries.
- Discussed model performance, limitations, and appropriate evaluation practices.

**Selected experimental results**

| Experiment | Result |
|---|---|
| Wine KNN — raw features | Best mean CV accuracy: 0.741429 |
| Wine KNN — standardized features | Best mean CV accuracy: 0.977460 |
| Improvement after standardization | 23.60 percentage points |
| California Housing — Euclidean KNN | RMSE: 0.528550; R²: 0.790017 |
| California Housing — Manhattan KNN | RMSE: 0.534048; R²: 0.785657 |
| Iris — best sklearn model CV accuracy | 0.985714 |
| Iris — modified custom Perceptron test accuracy | 1.000000 |

The California Housing RMSE values are expressed in the dataset's target units (hundreds of thousands of US dollars). Cross-validation and test-set results represent different evaluation procedures and should not be interpreted as interchangeable.

**Visualisation gallery**

| Wine KNN — Effect of Feature Scaling | California Housing — KNN Cross-Validation |
|---|---|
| ![Wine KNN cross-validation comparison](KNN_Linear_Models_Lab_2/figures/wine_knn_cross_validation.png) | ![Housing KNN cross-validation](KNN_Linear_Models_Lab_2/figures/housing_knn_cross_validation.png) |

| Perceptron — Decision Boundaries | Custom Perceptron — Convergence |
|---|---|
| ![Perceptron two-dimensional decision boundaries](KNN_Linear_Models_Lab_2/figures/perceptron_2d_decision_boundaries.png) | ![Custom Perceptron convergence](KNN_Linear_Models_Lab_2/figures/custom_perceptron_convergence.png) |

**Assignment files**

- [Executed Jupyter Notebook](KNN_Linear_Models_Lab_2/MDA_2nd_Lab_on_DA_k-neigbors_Linear_Odumosu_Oluwasomidotun.ipynb)
- [PDF Submission](KNN_Linear_Models_Lab_2/MDA_2nd_Lab_on_DA_k-neigbors_Linear_Odumosu_Oluwasomidotun.pdf)
- [HTML Report](KNN_Linear_Models_Lab_2/MDA_2nd_Lab_on_DA_k-neigbors_Linear_Odumosu_Oluwasomidotun.html)



---

## Project Objectives

- Apply Python to practical data analysis problems.
- Use numerical and data manipulation libraries effectively.
- Explore datasets using descriptive statistics and analytical methods.
- Communicate findings through clear and meaningful visualizations.
- Build organized, reproducible, and well-documented analytical workflows.

## Technologies

| Technology | Application |
|---|---|
| Python | Programming and analysis |
| NumPy | Numerical computing |
| pandas | Data manipulation and analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| scikit-learn | Machine learning algorithms, model selection, and evaluation |
| Jupyter Notebook | Interactive analysis and documentation |

## Repository Structure

```text
SFedU-Modern-Data-Analysis/
    KNN_Linear_Models_Lab_2/
        figures/
        MDA_2nd_Lab_on_DA_k-neigbors_Linear_Odumosu_Oluwasomidotun.ipynb
        MDA_2nd_Lab_on_DA_k-neigbors_Linear_Odumosu_Oluwasomidotun.pdf
        MDA_2nd_Lab_on_DA_k-neigbors_Linear_Odumosu_Oluwasomidotun.html
├── California_Housing_Data_Analysis/
│   ├── housing.csv
│   ├── MDA_1st_Lab_Data_Analysis_Submission_Odumosu_Oluwasomidotun.ipynb
│   ├── MDA_1st_Lab_Data_Analysis_Submission_Odumosu_Oluwasomidotun.html
│   └── MDA_1st_Lab_Data_Analysis_Submission_Odumosu_Oluwasomidotun.pdf
├── Python_Lab_0_Task_01/
├── Python_Lab_1_Task_02/
├── Pandas_Lab_3_Task_03/
├── Matplotlib_Pyplot_Task_04/
├── Pandas_Data_Visualization_Task_04/
├── Seaborn_Pydata_Task_04/
└── assets_figures/
    └── gallery/
        ├── california_housing/
        ├── matplotlib/
        └── seaborn/
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/dotunodumosu/SFedU-Modern-Data-Analysis.git
cd SFedU-Modern-Data-Analysis
```

### 2. Install dependencies

Make sure Python and pip are installed, then run:

```bash
pip install -r requirements.txt
```

### 3. Open a notebook

Open the relevant `.ipynb` file using Jupyter Notebook, JupyterLab, or Google Colab.

For the California Housing assignment, keep `housing.csv` in the same folder as the notebook so that the dataset can be located using the notebook's relative file path.

## Academic Context

- **Institution:** Southern Federal University (SFedU)
- **Programme:** MSc Computational Modeling in Technology and Finance
- **Course:** Modern Data Analysis
- **Author:** Oluwasomidotun Odumosu
- **University Email:** [odumosu@sfedu.ru](mailto:odumosu@sfedu.ru)

## Academic and Reproducibility Notes

This repository is maintained as an academic coursework portfolio and a record of ongoing technical development.

The notebooks and supporting documents are provided for learning, review, and reproducibility. Results should be interpreted in the context of each assignment, its dataset, assumptions, and methodology.
