# Gait Analysis under Dual-Task Conditions using Smartphone Sensors
## BSP_Final_Project

This project implements a complete Biomedical Signal Processing (BSP) pipeline to analyze gait patterns. The objective is to differentiate between **Normal Walking** and walking while performing a **Complex Cognitive Task** (Dual-Task paradigm) using accelerometer and gyroscope data collected from a smartphone.

## Repository Structure

### 1. Data Processing (`data_processing.ipynb`)
This script converts the raw, noisy sensor data into clean, synchronized signals.
* **Input:** Raw CSV files from the `raw_data/` folder (Accelerometer & Gyroscope).
* **Output:** Clean CSV files in `clean_data/` and a metadata index `clean_data_indexes.csv`.
* **Key Operations:**
    * **Orientation Invariance:** Calculates Signal Vector Magnitude (SMV) to handle device rotation ($\sqrt{x^2+y^2+z^2}$).
    * **Trimming:** Removes the first and last seconds (Fixed Window: 1s to 16s) to eliminate handling noise.
    * **Interpolation:** Resamples all signals to a fixed **200Hz** frequency to correct for sensor jitter.
    * **Filtering:** Applies a 4th-order **Butterworth Low-Pass Filter** (20Hz cutoff) to remove high-frequency noise.

### 2. Feature Engineering (`feature_engineering.ipynb`)
This notebook extracts scientific gait biomarkers from the clean signals.
* **Input:** Clean CSV files from `clean_data/`.
* **Output:** `all_features.csv` and`features_selected.csv` (Tabular dataset ready for Machine Learning. With all extracted features and some feature selection).
* **Methodology:**
    * **Windowing:** Slices signals into 3-second overlapping windows.
    * **Feature Extraction:**
        * *Time-Domain:* Mean, Std, RMS, Skewness, Kurtosis.
        * *Freq-Domain:* Dominant Frequency (Cadence), Spectral Entropy, Total Power.
        * *Biomarkers:* **Step Time Variability (CV)** using Peak Detection algorithms.
    * **Feature Selection:** Uses **Unsupervised Selection** (Variance Threshold + Correlation Filtering) to prevent data leakage.

### 3. Hypothesis Validation (`manual_experiment.ipynb`)
A statistical experiment to validate the core hypothesis without using "Black Box" Machine Learning.
* **Hypothesis:** "Cognitive load increases step time irregularity."
* **Method:** Analyzes the **Coefficient of Variation (CV)** of step times.
* **Results:**
    * Performs an Independent T-Test to check for statistical significance ($p < 0.05$).
    * Visualizes class separation using density plots.
    * Determines the optimal manual threshold for classification.

### 4. Machine Learning Model Training (`model_training.ipynb`)
A comprehensive notebook for training and evaluating multiple machine learning models to classify walking conditions.
* **Input:** `all_features.csv` (26 features) and `features_selected.csv` (16 features).
* **Output:** Trained models, performance metrics, and visualizations comparing both feature sets.
* **Models Trained:**
    * Logistic Regression
    * Linear Discriminant Analysis (LDA)
    * K-Nearest Neighbors (KNN)
    * Support Vector Machine (SVM)
* **Key Features:**
    * **Subject-Level Splitting:** Uses subject-level train/test split to prevent data leakage (ensures same subject doesn't appear in both train and test sets). One subject is held out for testing.
    * **Feature Scaling:** Applies StandardScaler to all features for all models to ensure consistent performance.
    * **Comprehensive Evaluation:**
        * Accuracy, Precision, Recall, F1-Score
        * ROC-AUC scores
        * 5-fold Cross-Validation
        * Confusion matrices
    * **Visualizations:**
        * Accuracy comparison charts (All Features vs Selected Features)
        * Confusion matrices for all models (with best model highlighted)
        * ROC curves for all models
        * Feature importance plots (Logistic Regression coefficients)
    * **Results Comparison:** Side-by-side comparison of model performance on both feature sets to determine which feature set yields better classification results.

---

## How to Generate the Data

The dataset generation follows a strict scientific pipeline designed to ensure reproducibility and signal quality.

### Step 1: Raw Data Collection
Data was collected using a smartphone attached to the subject's lower back.
* **Sensors:** Accelerometer, Gyroscope.
* **Sampling:** Variable rate (stabilized in Step 2). Recommended 200Hz (or the fastest possible on your smartphone)
* **Protocol:** 4 trials per subject (Normal Walking vs. Complex Math Task).

### Step 2: Signal Processing Pipeline
To generate the `clean_data/` folder, run the processing script. It applies the following chain:
1.  **Load:** Reads raw CSVs and parses Subject ID/Label from filenames.
2.  **Magnitude:** $SMV = \sqrt{A_x^2 + A_y^2 + A_z^2}$.
3.  **Trim:** Cuts exactly from $t=1.0s$ to $t=16.0s$.
4.  **Resample:** Interpolates signals onto a perfect `0.005s` time grid (200Hz).
5.  **Filter:** `scipy.signal.filtfilt` (Low-pass, 20Hz, 4th order).
6.  **Merge:** Aligns Accel and Gyro data into a single dataframe.

### Step 3: Feature Extraction
To generate `features_selected.csv`, run the engineering script.
1.  **Segmentation:** 15s signals $\rightarrow$ 3s windows (50% overlap).
2.  **Extraction:** Python functions calculate 15+ metrics per window.
3.  **Selection:** Features with 0 variance or >95% correlation are dropped automatically.

## Usage

1.  **Install Dependencies:**
    ```bash
    pip install pandas numpy scipy matplotlib seaborn scikit-learn
    ```
2.  **Run Pipeline:**
    * Run `data_processing.ipynb` to clean raw data.
    * Run `feature_engineering.ipynb` to create the dataset.
    * Run `manual_experiment.ipynb` to see statistical validation.
    * Run `model_training.ipynb` to train and evaluate machine learning models on both feature sets.