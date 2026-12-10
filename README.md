# AI-Based Mining Sustainability Assessment and Star Rating Performance Forecasting System

## Project Overview

The AI-Based Mining Sustainability Assessment and Star Rating Performance Forecasting System is a machine learning and computational intelligence project designed to analyze mining star rating performance, assess sustainability-related trends, and forecast the future distribution of rated mining operations.

The system utilizes historical mining star rating data to identify performance patterns, evaluate changes in mining operations, and generate future projections for 3-star, 4-star, and 5-star mines.

The project integrates conventional Machine Learning algorithms with Artificial Immune System (AIS) and Particle Swarm Optimization (PSO) techniques to investigate their effectiveness in optimizing forecasting models and reducing prediction errors.

The system also introduces a rating-based Mining Sustainability Performance Index (MSPI) to summarize historical and projected mining performance.

---

## Project Objectives

- Analyze historical mining star rating performance.
- Identify trends in the number of rated mining operations.
- Forecast future 3-star, 4-star, and 5-star mine counts.
- Evaluate mining sustainability-related performance.
- Develop machine learning-based forecasting models.
- Implement Artificial Neural Networks for predictive analysis.
- Apply Artificial Immune System optimization.
- Apply Particle Swarm Optimization.
- Compare conventional and optimized forecasting models.
- Generate statistical reports and visualizations.
- Support data-driven mining performance assessment.
- Save trained models for future integration and experimentation.

---

## Performance Visualization

The following graph represents the regression performance of the machine learning models implemented in the project.

![Model Performance and Accuracy Graph](accuracy_graph.png)

The visualization provides insights into the predictive performance of different forecasting models.

Model performance is evaluated using regression metrics such as R² Score, Mean Absolute Error, Root Mean Squared Error, and Mean Absolute Percentage Error.

The term accuracy is used in the visualization filename for convenience. Regression performance should not be interpreted as classification accuracy.

---

## Problem Statement

Mining operations play an important role in industrial development, infrastructure growth, employment generation, and economic development.

However, mining activities must also consider environmental protection, resource conservation, operational efficiency, and responsible mining practices.

Star rating systems provide a structured mechanism for assessing the performance of mining operations.

Traditional statistical reporting primarily focuses on historical performance and provides limited predictive insights into future mining star rating distributions.

This project addresses the problem by developing an AI-based analytical framework that:

- Examines historical mining performance.
- Identifies changes in star rating distributions.
- Estimates future mining performance.
- Investigates optimization-based forecasting techniques.
- Provides visual and statistical decision-support information.

---

## Dataset Information

The project uses the following dataset:

`RS_Session_270_AU_4097_B.csv`

The dataset contains historical information about the number of mines under different star rating categories.

### Dataset Attributes

| Attribute | Description |
|-----------|-------------|
| Star Rating | Performance rating assigned to mining operations |
| 2021-22 | Number of mines during the reporting year 2021-22 |
| 2022-23 | Number of mines during the reporting year 2022-23 |
| 2023-24 | Number of mines during the reporting year 2023-24 |

### Historical Dataset

| Star Rating | 2021-22 | 2022-23 | 2023-24 |
|-------------|--------:|--------:|--------:|
| 5 Star | 76 | 68 | 95 |
| 4 Star | 269 | 285 | 312 |
| 3 Star | 734 | 776 | 775 |
| Total | 1079 | 1129 | 1182 |

### Dataset Characteristics

- Original records: 3
- Original attributes: 4
- Historical reporting years: 3
- Star rating categories: 3
- Transformed observations: 9
- Dataset type: Structured numerical data
- Problem type: Regression and time-based forecasting

The original dataset is transformed into a longitudinal format to support machine learning and forecasting operations.

---

## Historical Mining Performance Analysis

The historical dataset indicates changes in the distribution of rated mining operations across three reporting years.

### Total Reported Mines

| Reporting Year | Total Reported Mines |
|----------------|--------------------:|
| 2021-22 | 1079 |
| 2022-23 | 1129 |
| 2023-24 | 1182 |

### Key Historical Observations

- The total number of reported mines increased from 1079 to 1182.
- The overall increase in reported mines was approximately 9.55%.
- The number of 5-star mines increased from 76 to 95.
- The number of 4-star mines increased from 269 to 312.
- The number of 3-star mines increased from 734 to 775.
- The 5-star category experienced approximately 25% growth between the first and final reporting years.
- The 4-star category experienced approximately 15.99% growth.

These observations describe changes in aggregate reported mine counts and do not establish individual mine-level improvements or transitions between rating categories.

---

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| Pandas | Dataset processing and manipulation |
| NumPy | Numerical computation |
| Scikit-learn | Machine learning and evaluation |
| TensorFlow | Deep learning framework |
| Keras | Artificial Neural Network development |
| Matplotlib | Statistical visualization |
| Seaborn | Correlation analysis and heatmaps |
| Pickle | Machine learning model serialization |
| HDF5 | Neural network model storage |
| PyYAML | Configuration management |
| JSON | Metadata and result storage |
| Jupyter Notebook | Development and experimentation |

---

## System Architecture

```mermaid
flowchart TD

    A[Historical Mining Star Rating Dataset]
    B[Data Cleaning and Preprocessing]
    C[Dataset Transformation]
    D[Feature Engineering]
    E[Chronological Train Test Split]

    F[Conventional Machine Learning]
    G[Artificial Immune System]
    H[Particle Swarm Optimization]

    I[Baseline Forecasting Models]
    J[AIS Optimized Models]
    K[PSO Optimized Models]

    L[Model Performance Evaluation]
    M[Comparative Performance Analysis]
    N[Future Mining Forecasting]
    O[Sustainability Index Assessment]
    P[Graphs and Statistical Reports]
    Q[Model and Metadata Export]

    A --> B
    B --> C
    C --> D
    D --> E

    E --> F
    E --> G
    E --> H

    F --> I
    G --> J
    H --> K

    I --> L
    J --> L
    K --> L

    L --> M
    M --> N
    N --> O
    O --> P
    P --> Q
```

---

## Project Methodology

The proposed system follows a structured machine learning and computational intelligence workflow.

### Phase 1: Data Collection

Historical mining star rating data is collected from the provided CSV dataset.

The dataset contains the number of mines belonging to different performance rating categories across multiple reporting years.

### Phase 2: Data Preprocessing

Data preprocessing operations include:

- Column name standardization.
- Missing value identification.
- Duplicate record identification.
- Numerical data conversion.
- Reporting year extraction.
- Dataset validation.
- Historical data organization.

### Phase 3: Dataset Transformation

The original wide-format dataset is converted into a longitudinal format.

The transformed dataset contains individual observations for each reporting year and star rating category.

Example:

| Year | Star Rating | Number of Mines |
|------|------------:|----------------:|
| 2021 | 3 | 734 |
| 2021 | 4 | 269 |
| 2021 | 5 | 76 |
| 2022 | 3 | 776 |
| 2022 | 4 | 285 |
| 2022 | 5 | 68 |
| 2023 | 3 | 775 |
| 2023 | 4 | 312 |
| 2023 | 5 | 95 |

### Phase 4: Feature Engineering

Additional features are generated to improve analytical capabilities.

The engineered features include:

- Reporting year.
- Year index.
- Star rating category.
- One-hot encoded rating categories.
- Total reported mines.
- Weighted star rating.
- Rating percentage.
- Annual growth percentage.
- Sustainability contribution.

Target-derived features such as total mines, weighted rating, and rating percentage are used for descriptive analysis rather than as forecasting inputs.

### Phase 5: Feature Scaling

StandardScaler is used to normalize numerical model inputs where required.

The standardization formula is:

$$
z = \frac{x-\mu}{\sigma}
$$

Where:

- x represents the original feature value.
- μ represents the training feature mean.
- σ represents the training feature standard deviation.
- z represents the standardized value.

### Phase 6: Model Training

Conventional regression models and neural network models are trained using historical mining data.

AIS and PSO optimization techniques are applied to investigate improvements in forecasting model parameters.

### Phase 7: Model Evaluation

The trained models are evaluated using chronological holdout testing.

For the PSO implementation:

- Training period: 2021-22 and 2022-23.
- Testing period: 2023-24.
- Training observations: 6.
- Testing observations: 3.

### Phase 8: Future Forecasting

The final forecasting models are retrained using all available historical observations.

Future mine counts are projected for each star rating category.

### Phase 9: Visualization and Export

The system generates performance graphs, prediction reports, trained models, configuration files, and metadata files.

---

## Machine Learning Models

### 1. Linear Regression

Linear Regression is used to identify linear relationships between reporting years, rating categories, and mine counts.

The general mathematical representation is:

$$
y = \beta_0 + \beta_1x + \epsilon
$$

Where:

- y represents the predicted number of mines.
- x represents the independent variable.
- β₀ represents the intercept.
- β₁ represents the regression coefficient.
- ε represents the residual error.

Linear Regression provides a simple and interpretable forecasting baseline.

---

### 2. Ridge Regression

Ridge Regression introduces L2 regularization to control model complexity and reduce excessive coefficient values.

The objective function is:

$$
J(\beta)=
\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
+
\lambda\sum_{j=1}^{p}\beta_j^2
$$

Where:

- λ represents the regularization parameter.
- β represents model coefficients.
- y represents actual values.
- ŷ represents predicted values.

AIS and PSO techniques can be used to investigate suitable regularization parameters.

---

### 3. Random Forest Regression

Random Forest Regression is an ensemble learning algorithm that combines multiple decision trees.

The final prediction is calculated as:

$$
\hat{y} =
\frac{1}{T}
\sum_{t=1}^{T}f_t(x)
$$

Where:

- T represents the number of decision trees.
- f represents the prediction generated by an individual tree.

Random Forest provides a nonlinear comparison model, although its ability to extrapolate beyond observed reporting years is limited.

---

### 4. Category-Wise Trend Regression

Separate forecasting models are developed for individual mining star rating categories.

The category-specific forecasting equation is:

$$
N_{r,t} = a_r + b_rt
$$

Where:

- N represents the predicted mine count.
- r represents the star rating category.
- t represents the reporting year index.
- a represents the category-specific intercept.
- b represents the category-specific growth coefficient.

This approach allows different rating categories to follow different historical trends.

---

### 5. Artificial Neural Network

An Artificial Neural Network is implemented to investigate nonlinear relationships between reporting years, star rating categories, and mine counts.

The PSO neural network architecture consists of:

| Layer | Configuration |
|-------|---------------|
| Input Layer | 4 input features |
| Hidden Layer | 4 neurons |
| Hidden Activation | Tanh |
| Output Layer | 1 neuron |
| Output Activation | Linear |
| Optimizer | Adam |
| Loss Function | Mean Squared Error |
| Maximum Fine-Tuning Epochs | 250 |

The neural network architecture contains 25 trainable weights and biases.

AIS and PSO provide alternative approaches for optimizing neural network parameters.

Due to the limited dataset size, the neural network is considered an experimental model rather than a production-ready forecasting solution.

---

## Artificial Immune System Optimization

Artificial Immune System (AIS) is a bio-inspired computational intelligence technique inspired by the adaptive mechanisms of the biological immune system.

The AIS implementation investigates optimization through candidate generation, affinity evaluation, selection, cloning, and mutation.

### AIS Objectives

- Optimize forecasting model parameters.
- Investigate improvements in prediction performance.
- Explore alternative parameter configurations.
- Reduce forecasting errors where possible.
- Improve the search for suitable model solutions.
- Compare bio-inspired optimization with conventional models.

### AIS Workflow

```mermaid
flowchart TD

    A[Initialize Antibody Population]
    B[Evaluate Antibody Affinity]
    C[Select High Affinity Antibodies]
    D[Clone Selected Antibodies]
    E[Apply Hypermutation]
    F[Evaluate Mutated Solutions]
    G[Update Antibody Population]
    H{Stopping Condition Reached}
    I[Return Best Antibody]
    J[Optimized Forecasting Model]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H

    H -->|No| B
    H -->|Yes| I
    I --> J
```

### Affinity Function

A representative affinity function for minimizing forecasting error is:

$$
Affinity =
\frac{1}{1+Error}
$$

Where a lower forecasting error corresponds to a higher affinity value.

### AIS Operations

1. Antibody population initialization.
2. Fitness and affinity evaluation.
3. High-affinity antibody selection.
4. Clonal expansion.
5. Hypermutation.
6. Population replacement.
7. Iterative optimization.
8. Best solution selection.

### AIS Output Files

| File | Description |
|------|-------------|
| ais_model.h5 | AIS neural network model |
| ais_model.pkl | AIS trained model bundle |
| ais_config.yaml | AIS configuration |
| ais_metadata.json | AIS model metadata |
| ais_accuracy_graph.png | AIS performance visualization |
| ais_heatmap.png | Correlation heatmap |
| ais_comparison_graph.png | Model comparison |
| ais_results.csv | Evaluation results |
| ais_results_graph.png | Evaluation visualization |
| ais_predictions.csv | Future forecasts |
| ais_prediction_graph.png | Forecast visualization |

---

## Particle Swarm Optimization

Particle Swarm Optimization (PSO) is a population-based optimization algorithm inspired by the collective behavior of bird flocks and fish schools.

Each particle represents a candidate solution within a multidimensional search space.

Particles update their positions using their individual best solutions and the best solution discovered by the entire swarm.

### PSO Objectives

- Optimize category-wise trend coefficients.
- Optimize Ridge Regression hyperparameters.
- Optimize neural network weights and biases.
- Investigate forecasting error reduction.
- Analyze optimization convergence.
- Compare PSO with conventional models and AIS.

### PSO Mathematical Formulation

#### Velocity Update

$$
v_i^{t+1}
=
wv_i^t
+
c_1r_1(pBest_i-x_i^t)
+
c_2r_2(gBest-x_i^t)
$$

#### Position Update

$$
x_i^{t+1}=x_i^t+v_i^{t+1}
$$

Where:

- v represents particle velocity.
- x represents particle position.
- w represents inertia weight.
- c₁ represents the cognitive coefficient.
- c₂ represents the social coefficient.
- r₁ and r₂ represent random values.
- pBest represents the personal best position.
- gBest represents the global best position.

### Adaptive Inertia Weight

$$
w =
w_{max}
-
(w_{max}-w_{min})
\frac{t}{T-1}
$$

Adaptive inertia helps balance exploration and exploitation during optimization.

### PSO Configuration

| Parameter | Value |
|-----------|-------|
| Default Swarm Size | 40 |
| Default Iterations | 150 |
| Maximum Inertia Weight | 0.9 |
| Minimum Inertia Weight | 0.4 |
| Cognitive Coefficient | 1.5 |
| Social Coefficient | 1.5 |
| Velocity Clamp | 20% |
| Ridge Swarm Size | 20 |
| Ridge Iterations | 50 |
| ANN Swarm Size | 60 |
| ANN Iterations | 200 |
| ANN Hidden Neurons | 4 |
| Random Seed | 42 |

### PSO Workflow

```mermaid
flowchart TD

    A[Initialize Particle Swarm]
    B[Initialize Positions and Velocities]
    C[Evaluate Objective Function]
    D[Update Personal Best]
    E[Update Global Best]
    F[Update Inertia Weight]
    G[Update Particle Velocity]
    H[Update Particle Position]
    I{Maximum Iterations Reached}
    J[Return Optimized Parameters]
    K[Train Final Forecasting Model]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I

    I -->|No| C
    I -->|Yes| J
    J --> K
```

### PSO Optimized Models

- PSO Category Trend.
- PSO Ridge Regression.
- PSO Neural Network.
- PSO-initialized ANN with Adam fine-tuning.

### PSO Output Files

| File | Description |
|------|-------------|
| pso_model.h5 | PSO optimized neural network |
| pso_model.pkl | PSO model bundle |
| pso_config.yaml | PSO configuration |
| pso_metadata.json | PSO metadata |
| pso_accuracy_graph.png | Regression performance graph |
| pso_heatmap.png | Correlation heatmap |
| pso_comparison_graph.png | Baseline and PSO comparison |
| pso_results.csv | Evaluation results |
| pso_results_graph.png | Evaluation metrics graph |
| pso_predictions.csv | Future forecasts |
| pso_prediction_graph.png | Forecast visualization |
| pso_convergence_graph.png | Optimization convergence |
| pso_improvement_graph.png | Baseline versus PSO comparison |
| pso_sustainability_index.png | Sustainability index forecast |

---

## Mining Sustainability Performance Index

The project introduces a rating-based Mining Sustainability Performance Index (MSPI).

The index summarizes the distribution of mining operations across different star rating categories.

### Mathematical Formula

$$
MSPI =
\frac{
5N_5+4N_4+3N_3
}{
5(N_5+N_4+N_3)
}
\times100
$$

Where:

- N₅ represents the number of 5-star mines.
- N₄ represents the number of 4-star mines.
- N₃ represents the number of 3-star mines.

### Weighted Average Star Rating

$$
WAR =
\frac{
5N_5+4N_4+3N_3
}{
N_5+N_4+N_3
}
$$

The weighted average rating is normalized to obtain the sustainability performance index.

$$
MSPI = \frac{WAR}{5}\times100
$$

### Purpose of the Index

- Summarize aggregate mining rating performance.
- Compare historical reporting years.
- Identify changes in rating distributions.
- Evaluate projected mining performance.
- Support sustainability-related exploratory analysis.
- Provide an interpretable performance indicator.

The MSPI is a project-defined rating-based proxy and is not an official government sustainability index.

Since the dataset contains only 3-star, 4-star, and 5-star categories, the index describes the included rated mines rather than the entire mining industry.

---

## Annual Growth Analysis

The annual growth rate is calculated using:

$$
Growth\ Rate =
\frac{N_t-N_{t-1}}{N_{t-1}}
\times100
$$

Where:

- Nₜ represents the current reporting year's mine count.
- Nₜ₋₁ represents the previous reporting year's mine count.

Growth analysis is performed to examine changes in:

- Total reported mines.
- 3-star mining operations.
- 4-star mining operations.
- 5-star mining operations.
- Rating distribution.
- Sustainability-related performance indicators.

---

## Model Evaluation Metrics

The system evaluates forecasting models using multiple regression performance metrics.

### Mean Absolute Error

MAE measures the average absolute difference between actual and predicted values.

$$
MAE =
\frac{1}{n}
\sum_{i=1}^{n}
|y_i-\hat{y}_i|
$$

Lower MAE indicates smaller average prediction errors.

### Mean Squared Error

MSE measures the average squared prediction error.

$$
MSE =
\frac{1}{n}
\sum_{i=1}^{n}
(y_i-\hat{y}_i)^2
$$

Lower MSE indicates better performance under squared-error evaluation.

### Root Mean Squared Error

RMSE represents the square root of Mean Squared Error.

$$
RMSE =
\sqrt{
\frac{1}{n}
\sum_{i=1}^{n}
(y_i-\hat{y}_i)^2
}
$$

RMSE penalizes larger prediction errors and is expressed in the same unit as mine counts.

### R² Score

The coefficient of determination measures model performance relative to a mean-value prediction benchmark.

$$
R^2 =
1-
\frac{
\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
}{
\sum_{i=1}^{n}(y_i-\bar{y})^2
}
$$

An R² score closer to 1 indicates a better fit on the evaluated observations.

R² can also be negative when the model performs worse than the benchmark.

### Mean Absolute Percentage Error

MAPE measures average absolute prediction error as a percentage.

$$
MAPE =
\frac{100}{n}
\sum_{i=1}^{n}
\left|
\frac{y_i-\hat{y}_i}{y_i}
\right|
$$

Observations with zero actual values must be handled separately.

### Evaluation Summary

| Metric | Preferred Value |
|--------|-----------------|
| MAE | Lower |
| MSE | Lower |
| RMSE | Lower |
| R² Score | Higher |
| MAPE | Lower |

---

## Comparative Model Analysis

The project compares three major computational approaches.

| Feature | Baseline ML | AIS | PSO |
|---------|-------------|-----|-----|
| Historical Data Analysis | Yes | Yes | Yes |
| Regression Forecasting | Yes | Yes | Yes |
| Neural Network Modeling | Yes | Yes | Yes |
| Population-Based Optimization | No | Yes | Yes |
| Bio-Inspired Optimization | No | Yes | Yes |
| Clonal Selection | No | Yes | No |
| Hypermutation | No | Yes | No |
| Swarm Intelligence | No | No | Yes |
| Personal Best Optimization | No | No | Yes |
| Global Best Optimization | No | No | Yes |
| Parameter Optimization | Conventional | AIS-Based | PSO-Based |
| Future Forecasting | Yes | Yes | Yes |
| Model Serialization | Yes | Yes | Yes |
| Performance Visualization | Yes | Yes | Yes |

The comparative analysis is designed to investigate whether optimization-based approaches improve forecasting performance.

No algorithm is assumed to outperform another without evaluation results.

Comparisons should use identical training periods, testing periods, target variables, and evaluation metrics.

---

## Optimization Improvement Analysis

The percentage improvement in RMSE can be calculated using:

$$
Improvement =
\frac{
RMSE_{baseline}-RMSE_{optimized}
}{
RMSE_{baseline}
}
\times100
$$

Where:

- RMSE baseline represents the conventional model error.
- RMSE optimized represents the AIS or PSO model error.

Interpretation:

- Positive improvement indicates reduced RMSE.
- Zero improvement indicates unchanged RMSE.
- Negative improvement indicates increased RMSE.

The improvement calculation is undefined when baseline RMSE is zero.

---

## Future Mining Performance Forecasting

The project generates illustrative forecasts for five reporting years beyond the final historical observation.

### Forecasting Period

| Reporting Year | Forecast Type |
|----------------|---------------|
| 2024-25 | First-Year Projection |
| 2025-26 | Second-Year Projection |
| 2026-27 | Third-Year Projection |
| 2027-28 | Fourth-Year Projection |
| 2028-29 | Fifth-Year Projection |

The forecasting system estimates:

- Number of 3-star mines.
- Number of 4-star mines.
- Number of 5-star mines.
- Total reported mine counts.
- Future rating distribution.
- Weighted average star rating.
- Mining Sustainability Performance Index.

The PSO implementation uses the category-wise PSO trend model as its default forecasting approach.

These forecasts are extrapolations from the supplied historical dataset and should not be interpreted as verified future or subsequently reported mine counts.

---

## Data Visualization

The project generates multiple statistical and machine learning visualizations.

### Accuracy Graph

Displays regression model performance using evaluation metrics.

File:

`accuracy_graph.png`

### Correlation Heatmap

Represents statistical relationships between numerical and engineered features.

File:

`heatmap.png`

### Model Comparison Graph

Compares prediction errors across forecasting models.

File:

`comparison_graph.png`

### Evaluation Results Graph

Displays MAE, MSE, RMSE, and R² Score.

File:

`results_graph.png`

### Prediction Graph

Displays historical mine counts and future category-wise projections.

File:

`prediction_graph.png`

### Sustainability Index Graph

Displays historical and projected rating-based sustainability performance.

File:

`sustainability_index.png`

### Optimization Convergence Graph

Displays the progression of optimization fitness values across iterations.

Files:

- `ais_convergence_graph.png`
- `pso_convergence_graph.png`

### Additional PSO Visualizations

- Actual versus predicted mine counts.
- Individual 3-star mine forecasts.
- Individual 4-star mine forecasts.
- Individual 5-star mine forecasts.
- Total reported mine forecasts.
- Rating distribution analysis.
- Rating percentage analysis.
- Neural network training loss.
- Future model comparison.
- Baseline versus PSO improvement analysis.

---

## Project Directory Structure

```text
Mining Sustainability Assessment and Star Rating Performance Forecasting System/
│
├── RS_Session_270_AU_4097_B.csv
│
├── model.h5
├── model.pkl
├── config.yaml
├── metadata.json
│
├── accuracy_graph.png
├── heatmap.png
├── comparison_graph.png
├── results.csv
├── results_graph.png
├── predictions.csv
├── prediction_graph.png
├── sustainability_index.png
│
├── ais_model.h5
├── ais_model.pkl
├── ais_config.yaml
├── ais_metadata.json
├── ais_accuracy_graph.png
├── ais_heatmap.png
├── ais_comparison_graph.png
├── ais_results.csv
├── ais_results_graph.png
├── ais_predictions.csv
├── ais_prediction_graph.png
├── ais_convergence_graph.png
│
├── pso_model.h5
├── pso_model.pkl
├── pso_config.yaml
├── pso_metadata.json
├── pso_accuracy_graph.png
├── pso_heatmap.png
├── pso_comparison_graph.png
├── pso_results.csv
├── pso_results_graph.png
├── pso_predictions.csv
├── pso_prediction_graph.png
├── pso_convergence_graph.png
├── pso_convergence.csv
├── pso_actual_vs_predicted.png
├── pso_test_predictions.csv
├── pso_prediction_3_star.png
├── pso_prediction_4_star.png
├── pso_prediction_5_star.png
├── pso_sustainability_index.png
├── pso_total_mines_forecast.png
├── pso_rating_distribution.png
├── pso_rating_percentage.png
├── pso_training_loss.png
├── pso_training_history.csv
├── pso_future_model_comparison.png
├── pso_improvement_results.csv
├── pso_improvement_graph.png
├── pso_processed_dataset.csv
├── pso_historical_sustainability.csv
├── pso_future_sustainability.csv
├── pso_correlation_matrix.csv
├── pso_analysis_summary.json
│
└── README.md
```

The directory structure represents the expected generated artifacts. Optional comparison files may also be generated when compatible baseline and AIS results are available.

---

## Installation and Setup

### Step 1: Install Python

Python 3.10 or another version compatible with the installed TensorFlow release is recommended.

### Step 2: Install Required Dependencies

```bash
pip install numpy pandas scikit-learn tensorflow keras
```

```bash
pip install matplotlib seaborn pyyaml h5py
```

Alternatively, install all dependencies using:

```bash
pip install numpy pandas scikit-learn tensorflow keras matplotlib seaborn pyyaml h5py
```

### Step 3: Install Jupyter Notebook

```bash
pip install notebook
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Configure the Dataset Path

```python
import os

PROJECT_DIR = (
    r"C:\Users\sagni\Downloads"
    r"\Mining Sustainability Assessment and Star Rating "
    r"Performance Forecasting System"
)

DATASET_PATH = os.path.join(
    PROJECT_DIR,
    "RS_Session_270_AU_4097_B.csv"
)
```

### Step 6: Load the Dataset

```python
import pandas as pd

df = pd.read_csv(DATASET_PATH)

print(df.head())

print(df.shape)

print(df.info())
```

### Step 7: Execute Project Implementations

Execute the project code in the following sequence:

1. Baseline Machine Learning model training.
2. Baseline evaluation and visualization.
3. Artificial Immune System optimization.
4. Particle Swarm Optimization.
5. Comparative performance analysis.
6. Future forecasting and sustainability assessment.

All generated outputs are saved inside the configured project directory.

---

## Model Serialization

The project supports multiple model and configuration storage formats.

### H5 Model Format

The H5 format stores trained Artificial Neural Network architectures and weights.

```python
from tensorflow.keras.models import load_model

model = load_model(
    "model.h5",
    compile=False
)

model.summary()
```

### Pickle Model Format

Pickle files store trained machine learning models, preprocessing objects, optimized parameters, and related information.

```python
import pickle

with open("model.pkl", "rb") as file:
    model_bundle = pickle.load(file)

print(model_bundle.keys())
```

Only load pickle files from trusted sources.

### YAML Configuration Format

YAML files store project configuration, model settings, optimization parameters, and forecasting information.

```python
import yaml

with open("config.yaml", "r") as file:
    config = yaml.safe_load(file)

print(config)
```

### JSON Metadata Format

JSON files store structured project information, evaluation results, optimized parameters, and forecast metadata.

```python
import json

with open("metadata.json", "r") as file:
    metadata = json.load(file)

print(metadata)
```

---

## Loading the PSO Optimized Model

```python
import pickle
import numpy as np
import pandas as pd

from tensorflow.keras.models import load_model

with open("pso_model.pkl", "rb") as file:
    bundle = pickle.load(file)

model = load_model(
    "pso_model.h5",
    compile=False
)

feature_scaler = bundle["feature_scaler"]

target_scaler = bundle["target_scaler"]

features = bundle["features"]

base_year = bundle["base_year"]

ratings = bundle["star_ratings"]

# Example: forecast 5-star mines for 2028-29

year = 2028

rating = 5

sample = {
    "Year_Index": year - base_year
}

for category in ratings:

    sample[f"Rating_{category}"] = int(
        rating == category
    )

sample_df = pd.DataFrame(
    [sample]
)[features]

sample_scaled = feature_scaler.transform(
    sample_df
)

prediction_scaled = model.predict(
    sample_scaled,
    verbose=0
)

prediction = target_scaler.inverse_transform(
    prediction_scaled
)[0][0]

prediction = max(
    0,
    round(float(prediction))
)

print("Reporting Year:", "2028-29")

print("Star Rating:", rating)

print("Predicted Number of Mines:", prediction)
```

This example demonstrates the experimental PSO neural network. The default project forecasts use the PSO category trend model.

---

## Project Applications

The proposed system can support exploratory analysis in the following areas:

### Mining Performance Monitoring

Analyze historical mining rating distributions and performance trends.

### Sustainability Assessment

Summarize rating-based sustainability-related indicators across reporting years.

### Government Policy Research

Provide exploratory statistical information for mining performance studies.

### Environmental Management Research

Investigate aggregate rating trends as one component of broader environmental performance analysis.

### Industrial Planning

Generate illustrative future scenarios for mining performance and rating distribution.

### Academic Research

Study the application of machine learning and computational intelligence in mining-related datasets.

### Optimization Research

Compare conventional regression techniques with Artificial Immune System and Particle Swarm Optimization.

### Decision Support Systems

Provide visual and statistical information to support preliminary analytical decisions.

---

## Project Highlights

- AI-based mining performance forecasting.
- Historical star rating analysis.
- Category-specific forecasting models.
- Machine learning and neural network integration.
- Artificial Immune System optimization.
- Particle Swarm Optimization.
- Adaptive inertia-based PSO.
- Neural network parameter optimization.
- Regression hyperparameter optimization.
- Rating-based sustainability index.
- Five-year illustrative forecasting.
- Chronological model evaluation.
- Statistical correlation analysis.
- Automated performance visualization.
- Model comparison and error analysis.
- H5 and PKL model serialization.
- YAML configuration management.
- JSON metadata generation.
- CSV-based statistical reporting.
- Modular and extensible analytical framework.

---

## Research Contributions

The project explores the integration of conventional machine learning and bio-inspired computational intelligence for mining performance forecasting.

The primary methodological contributions include:

1. Transformation of aggregate mining rating data into a longitudinal forecasting dataset.

2. Development of category-specific mining performance forecasting models.

3. Investigation of Artificial Immune System-based model optimization.

4. Investigation of Particle Swarm Optimization-based regression and neural network optimization.

5. Development of a project-defined Mining Sustainability Performance Index.

6. Comparative analysis of conventional and optimization-based forecasting approaches.

7. Integration of forecasting, statistical analysis, optimization, and visualization into a unified analytical framework.

8. Development of reusable model artifacts and structured configuration files.

These contributions represent the project's methodological design rather than a claim of experimentally established scientific novelty.

---

## Limitations

The current implementation has several limitations:

- The dataset contains only three historical reporting years.
- Only nine longitudinal observations are available.
- The chronological holdout contains only three observations.
- The neural network has more trainable parameters than available training observations.
- AIS and PSO optimization may result in overfitting.
- Optimization does not guarantee improved forecasting performance.
- Long-term forecasts contain substantial uncertainty.
- Mine-level operational records are unavailable.
- Geographical and regional mining information is unavailable.
- Environmental variables are not directly included.
- Economic and regulatory changes are not modeled.
- Aggregate rating counts cannot identify individual mine transitions.
- High R² values may partly reflect differences in scale between rating categories rather than reliable temporal forecasting.
- Correlations involving mathematically derived features should not be interpreted as causal relationships.
- The proposed sustainability index is not an official sustainability assessment standard.

The current system should therefore be considered a proof-of-concept research and exploratory forecasting framework.

---

## Future Scope

The project can be extended through the following enhancements:

### Expanded Historical Dataset

Collect additional reporting years to improve forecasting reliability and temporal validation.

### Mine-Level Performance Analysis

Integrate individual mine records to study rating transitions and operational performance.

### Geospatial Mining Analytics

Integrate geographical information systems for regional mining performance analysis.

### Environmental Sustainability Modeling

Include additional variables such as:

- Carbon emissions.
- Water consumption.
- Energy consumption.
- Land restoration.
- Waste generation.
- Biodiversity impact.
- Environmental compliance.

### Advanced Time Series Forecasting

Investigate suitable forecasting techniques when sufficient historical data becomes available.

Potential models include:

- ARIMA.
- SARIMA.
- Prophet.
- Long Short-Term Memory Networks.
- Gated Recurrent Units.
- Temporal Convolutional Networks.
- Transformer-based forecasting.

### Hybrid AIS-PSO Optimization

Develop a combined optimization framework that integrates AIS clonal selection and mutation mechanisms with PSO swarm intelligence.

### Explainable Artificial Intelligence

Integrate model interpretation techniques such as:

- SHAP.
- LIME.
- Feature importance analysis.
- Sensitivity analysis.

### Uncertainty Quantification

Develop forecasting intervals and scenario-based projections to communicate uncertainty.

### Interactive Dashboard

Develop an interactive analytical dashboard using:

- Streamlit.
- Flask.
- FastAPI.
- Plotly.
- Power BI.

### Automated Reporting

Generate periodic mining performance reports and sustainability-related analytical summaries.

### Cloud Deployment

Deploy the forecasting system using cloud-based machine learning infrastructure after sufficient validation.

---

## Expected Outcomes

The proposed project is designed to generate:

- Historical mining performance reports.
- Star rating distribution analysis.
- Category-specific mine count forecasts.
- Rating-based sustainability assessments.
- Conventional machine learning models.
- AIS optimized forecasting models.
- PSO optimized forecasting models.
- Comparative model evaluation reports.
- Optimization convergence analysis.
- Statistical correlation heatmaps.
- Future forecasting visualizations.
- Reusable trained model files.
- Structured configuration and metadata files.

Actual model performance and optimization improvements are determined by executing the implementations and examining the generated evaluation results.

---

## Conclusion

The AI-Based Mining Sustainability Assessment and Star Rating Performance Forecasting System presents an integrated computational framework for analyzing historical mining performance and generating future rating-based projections.

By combining conventional Machine Learning, Artificial Neural Networks, Artificial Immune System optimization, and Particle Swarm Optimization, the project investigates multiple approaches to forecasting and parameter optimization.

The proposed Mining Sustainability Performance Index provides an interpretable summary of aggregate mining star rating distributions.

The integration of statistical analysis, forecasting, optimization, visualization, and model serialization makes the project suitable for academic experimentation and exploratory mining performance research.

Although the current dataset is limited, the framework provides a foundation for future development using larger historical datasets, mine-level operational information, environmental indicators, and advanced forecasting techniques.

---

## Keywords

Artificial Intelligence, Machine Learning, Mining Sustainability, Star Rating Analysis, Mining Performance Forecasting, Artificial Immune System, Particle Swarm Optimization, Artificial Neural Network, Regression Analysis, Sustainability Performance Index, Computational Intelligence, Bio-Inspired Optimization, Swarm Intelligence, Predictive Analytics, Mining Analytics, Environmental Sustainability, Data Science, Time Series Forecasting, Performance Evaluation, Statistical Modeling.

---

## Author

**Sagnik Patra**

Department of Computer Science and Engineering

KIET Group of Institutions

Ghaziabad, Uttar Pradesh, India

---

## Acknowledgements

The project acknowledges the contributions of publicly available mining statistical information and the open-source machine learning and scientific computing community.

Special acknowledgement is extended to the developers and contributors of:

- Python
- NumPy
- Pandas
- Scikit-learn
- TensorFlow
- Keras
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Disclaimer

This project is developed for academic, research, educational, and experimental purposes.

The forecasting results are illustrative projections based on the available historical dataset.

The Mining Sustainability Performance Index is a project-defined rating-based indicator and should not be interpreted as an official environmental or regulatory sustainability assessment.

The generated results should not be used as the sole basis for regulatory decisions, environmental certification, investment decisions, or mining operational planning without additional data and independent validation.

---

## License

The project is intended for academic and research use.

A formal software license may be added by the project owner before public distribution.

---

## Support

If you find this project useful for academic research, machine learning experimentation, sustainability analysis, or computational intelligence studies, consider supporting the repository by giving it a star.

---

**AI-Powered Mining Analytics | Sustainability Assessment | AIS Optimization | PSO Optimization | Intelligent Forecasting**
