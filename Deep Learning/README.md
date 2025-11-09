# G01_CS-G01 Flood Prediction Project

This project aims to predict flood occurrences using historical data and machine learning techniques.
The dataset includes various environmental factors that influence flooding, and the model is designed to
provide insights and predictions based on various datasets.

# Features
```bash
- Data preprocessing and exploration
- Implementation of LSTM and Dense Neural Networks for flood prediction
- Use of SMOTE for handling class imbalance
- Model evaluation with confusion matrix and classification report
```

# Datasets
```bash
- data2_with_flood.csv
- flooddata.csv
- flood_risk_dataset_india.csv
- BograFloodCleaned.csv
- _MalaysiaFloodDataset_MalaysiaFloodDataset.csv
```

# How to run
Install anaconda from [this](http://anaconda.org) on your pc and run following commands
```bash
conda create --name tf-gpu
conda activate tf-gpu
conda install -c aaronzs tensorflow-gpu
conda install -c anaconda cudatoolkit
conda install -c anaconda cudnn
conda install keras-gpu
pip install pandas
pip install sklearn
pip install matplotlib
```
System requirements are in the requirements.txt file, below shows the command to install
```bash
pip install -r requirements.txt
```
Then run csl_final_project.py
```bash
python csl_final_project.py
```
# Some tips on running the code and datasets
```bash
1. Remember to change the path name of the dataset, it may be different with different devices
2. Change the number of
   (a) total_epochs
   (b) look_back
   (c) label_col(which row the flood label 0/1 lays in from dataset)
   (d) input_cols(which row are the input parameters from dataset)
   respectively as user wish to run.
```
