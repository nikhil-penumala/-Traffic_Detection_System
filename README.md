# 🚦 Traffic Demand Prediction System

## Overview

Traffic congestion is one of the major challenges in modern urban transportation systems. This project presents a machine learning-based Traffic Demand Prediction System that predicts traffic demand using spatial, temporal, road infrastructure, weather, and environmental features.

The system utilizes advanced feature engineering techniques, target encoding, ensemble learning, and stacked regression models to achieve highly accurate traffic demand predictions.

---

## Problem Statement

Accurate traffic demand forecasting is essential for:

* Smart traffic management
* Urban mobility planning
* Congestion reduction
* Route optimization
* Intelligent transportation systems

Traditional approaches often fail to capture complex relationships between road characteristics, location, time, and environmental conditions. This project addresses these challenges using advanced ensemble machine learning techniques.

---

## Dataset Information

### Training Dataset

* Records: **77,299**
* Features: **11**

### Testing Dataset

* Records: **41,778**
* Features: **10**

### Input Features

| Feature       | Description                 |
| ------------- | --------------------------- |
| geohash       | Encoded geographic location |
| day           | Day information             |
| timestamp     | Time of observation         |
| RoadType      | Type of road                |
| NumberofLanes | Number of lanes             |
| LargeVehicles | Large vehicle access        |
| Landmarks     | Presence of landmarks       |
| Temperature   | Ambient temperature         |
| Weather       | Weather condition           |
| demand        | Target variable             |

---

## Feature Engineering

The project performs extensive feature engineering to extract meaningful information from raw traffic data.

### Spatial Features

* Geohash decoding
* Latitude and Longitude extraction
* Location bins
* Geographic clusters
* Distance from geographic center

### Temporal Features

* Day of week
* Week number
* Weekend indicators
* Peak-hour detection
* Morning, afternoon, evening, and night indicators
* Cyclical time encoding using sine and cosine transformations

### Road Features

* Road ranking system
* Lane-based features
* Road capacity indicators

### Environmental Features

* Temperature bins
* Hot and cold condition flags
* Weather encoding

### Interaction Features

* Road × Lanes
* Road × Peak Hours
* Temperature × Peak Hours
* Landmark × Peak Hours
* Vehicle Access × Road Type

### Target Encoding

* Geohash Encoding
* Weather Encoding
* Road Type Encoding
* Geographic Cell Encoding

### Feature Summary

* Original Features: **11**
* Engineered Features: **60**
* Final Model Features: **55**

---

## Machine Learning Models

### Base Models

1. Random Forest Regressor (RF)
2. Extra Trees Regressor (ET)
3. XGBoost Regressor
4. LightGBM Regressor
5. CatBoost Regressor

### Meta Model

* Ridge Regression

### Ensemble Strategy

A stacked ensemble learning framework combines predictions from all base learners using Ridge Regression as the meta-learner.

---

## Model Validation

### Cross Validation

* Method: 5-Fold Cross Validation
* Random Seed: 42

---

## Performance Results

| Model              | OOF R² Score | MAE          |
| ------------------ | ------------ | ------------ |
| Random Forest      | 0.95833      | 0.019476     |
| Extra Trees        | 0.95972      | 0.019424     |
| XGBoost            | 0.92917      | 0.024841     |
| LightGBM           | 0.95838      | 0.019776     |
| CatBoost           | 0.95236      | 0.021128     |
| ⭐ Stacked Ensemble | **0.96190**  | **0.018801** |

### Final Accuracy

**Stacked Ensemble R² Score: 96.19%**

---

## Important Features

Top contributing features identified by the model:

1. Road Type Encoding
2. Road Rank
3. Road × Lanes Interaction
4. Number of Lanes
5. Lane Squared Feature
6. Large Vehicle Access
7. Geohash Encoding
8. Time-Based Features
9. Landmark Presence
10. Temperature × Peak Interaction

---

## Project Workflow

```text
Raw Traffic Data
       │
       ▼
Data Preprocessing
       │
       ▼
Feature Engineering
       │
       ▼
Target Encoding
       │
       ▼
Model Training
(RF + ET + XGB + LGBM + CAT)
       │
       ▼
Stacking Ensemble
       │
       ▼
Traffic Demand Prediction
```

---

## Technologies Used

* Python
* NumPy
* Pandas
* Scikit-Learn
* XGBoost
* LightGBM
* CatBoost
* Matplotlib

---

## Installation

### Clone the Repository

```bash
git clone https://gitlab.com/nikhilpenumala/traffic_detection_system.git
cd traffic_detection_system
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Running the Project

```bash
python main.py
```

The system will:

* Train all ensemble models
* Perform 5-fold cross validation
* Generate feature importance plots
* Generate validation plots
* Create final traffic demand predictions
* Export the submission file

---

## Results

### Generated Outputs

* Feature Importance Analysis
* Validation Performance Graphs
* Residual Analysis
* Model Summary Report
* Final Prediction File (`sub_01.csv`)

### Recommended Visualizations

Add the following screenshots inside the `results/` folder and reference them here:

* Feature Importance Plot
* Actual vs Predicted Graph
* Residual Distribution Plot

Example:

```text
results/
├── feature_importance.png
├── actual_vs_predicted.png
└── residual_distribution.png
```

---

## Applications

* Smart Cities
* Traffic Signal Optimization
* Intelligent Transportation Systems
* Urban Planning
* Traffic Congestion Forecasting
* Mobility Analytics

---

## Future Enhancements

* Real-Time Traffic Prediction
* Deep Learning Models (LSTM, GRU, Transformers)
* IoT Sensor Integration
* Live Traffic Dashboard
* GIS-Based Traffic Visualization
* Cloud Deployment

---

## Author

**Nikhil Penumala**

B.Tech Student | Machine Learning & AI Research Enthusiast

---

## License

This project is intended for academic, research, and educational purposes.
