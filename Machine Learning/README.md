# G01_CS-G01 Flood Prediction Project (Multi-Dataset)

This project implements a robust machine learning pipeline for flood prediction using multiple datasets with varying structures. The pipeline automatically performs preprocessing, feature engineering (including lag features), SMOTE balancing, model tuning, and evaluation using a **Soft Voting Classifier** (combining Logistic Regression, Random Forest, Gradient Boosting, and XGBoost).

---

## Features

- Automatic preprocessing for different dataset structures
- Feature engineering (including lag features for time series)
- SMOTE for class imbalance handling
- Hyperparameter tuning for XGBoost
- Soft Voting Classifier for robust predictions
- Evaluation with accuracy, recall, ROC AUC, and classification report

---

## Supported Datasets

1. **data2_with_flood**  
   Structure: `['Year', 'day', 'Time', 'Levels(ft)', 'Inflows(Cs)', 'Disch(Cs)', 'Flood']`

2. **flood_new**  
   Structure: `['Station_Names', 'Year', 'Month', ..., 'LATITUDE', 'LONGITUDE', 'Flood']`

3. **bogra_dataset**  
   Structure: `['Max_Temp', 'Min_Temp', ..., 'ALT', 'Temp_Diff', 'Flood']`

4. **malaysia_rain**  
   Structure: `['STATE', 'DISTRICT', 'YEAR', 'JAN', ..., 'DEC', 'ANNUAL RAINFALL', 'FLOOD']`

5. **india_flood**  
   Structure: `['Latitude', 'Longitude', 'Rainfall (mm)', ..., 'Flood Occurred']`

Each dataset is processed automatically according to its structure.

---

## How to Use

System requirements are listed in `requirements.txt`. Install dependencies with:

```bash
pip install -r requirements.txt
```
To run the pipeline, open [Flood Prediction Pipeline (Multi-Dataset).ipynb] in Jupyter or VS Code and set your dataset:

```python
# Example usage
name = 'malaysia_rain'
filename = '_MalaysiaFloodDataset_MalaysiaFloodDataset.csv'

# Load your dataset
import pandas as pd
df = pd.read_csv(filename)

# Run the prediction pipeline
flood_prediction_pipeline(df, name)
```
Replace `name` and `filename` with your dataset type and file.

---
**Note:**  
Make sure to select a **Python 3** kernel in Jupyter or VS Code before running the notebook.  
If you are using Anaconda, you can create and activate an environment with the required packages:

```bash
conda create -n flood_pred python=3.10
conda activate flood_pred
pip install -r requirements.txt
```
Then, in Jupyter, select the `flood_pred` kernel from the kernel list.

---

## Adding New Datasets

To add a new dataset:
1. Place your CSV file in the project directory.
2. Update the `name` and `filename` variables in the notebook.
3. Ensure your dataset columns match one of the supported structures, or extend the pipeline for new formats.( similar to the columns above )

---

## Citation

If you use this project or datasets, please cite the original sources as referenced in the notebook.
