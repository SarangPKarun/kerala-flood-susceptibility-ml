# Flood Susceptibility Prediction using Machine Learning

This project analyzes flood susceptibility, specifically focused on the Kerala region, using machine learning techniques. It utilizes various geographical and meteorological features to predict flood risks.

## Project Overview

The core of this project is a Jupyter Notebook (`code.ipynb`) that performs:
- **Data Preprocessing**: Cleaning data and handling outliers.
- **Exploratory Data Analysis (EDA)**: Visualizing features like rainfall depth, slope, and distance to streams.
- **Model Building**: Using Logistic Regression to predict flood susceptibility.
- **Evaluation**: Assessing model performance with ROC-AUC and confusion matrices.

## Features Used

The analysis considers the following features:
- **Rainfall Depth** (`rainfalldepth90`)
- **Slope** (`slope90`)
- **Elevation** (`dem90`)
- **Distance to Stream** (`distancetostream90`)
- **Stream Density** (`streamdensity90`)
- **Topographic Wetness Index (TWI)** (`twi90`)
- **Standardized Precipitation Index (SPI)** (`spi90`)
- **Land Use/Land Cover** (`lulc90`)
- **Curve Number** (`curvenumber90`)
- **Aspect & Profile Curvature**

## Prerequisites

To run this project, you need Python installed along with the following libraries:
- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scipy`
- `scikit-learn`
- `statsmodels`

## Setup Instructions (Conda)

You can set up a Conda environment to run this project using the following commands:

```bash
# Create a new conda environment named 'flood-analysis' with Python 3.10
conda create -n flood-analysis python=3.10

# Activate the environment
conda activate flood-analysis

# Install required packages
conda install pandas numpy matplotlib seaborn scipy scikit-learn statsmodels
```

## Usage

1.  Ensure you have the `features.csv` dataset in the project directory.
2.  Launch Jupyter Notebook:
    ```bash
    jupyter notebook
    ```
3.  Open `code.ipynb` and run the cells to execute the analysis.
