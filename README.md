# AI-Based Demand Forecasting and Inventory Replenishment System  
### Capstone Project – Maestría en Inteligencia Artificial Aplicada

This repository contains the experimental notebooks and prototype implementation of an **AI-based decision support system for demand forecasting and inventory replenishment** developed as part of the **Applied Artificial Intelligence Master's Capstone Project**.

The project analyzes historical sales and inventory movements to generate **demand predictions and replenishment recommendations** for products (SKUs) within the Veritex inventory management context.

The system integrates **machine learning models, inventory planning rules, and data analytics techniques** to support operational decision-making and reduce inventory stockouts or overstock situations.

---

# Project Objective

The main objective of this project is to:

- Predict product demand using historical sales data  
- Evaluate multiple machine learning models for forecasting  
- Apply inventory management logic to generate replenishment recommendations  
- Develop a prototype architecture integrating data processing, predictive models, and business logic  
- Support inventory planning through data-driven decision-making  

---

# System Architecture

The proposed solution follows a **four-layer architecture**:
Data Layer
↓
AI Model Layer
↓
Business Logic Layer
↓
Presentation Layer (Dashboard)


### Data Layer
Stores historical inventory and sales records extracted from operational reports.

### AI Model Layer
Implements demand forecasting models using machine learning algorithms.

### Business Logic Layer
Applies inventory policies such as:

- Reorder point  
- Safety stock  
- Demand during lead time  
- Replenishment quantity  

### Presentation Layer
A future dashboard will visualize:

- demand predictions  
- inventory levels  
- stock alerts  
- replenishment recommendations  

---

# Repository Structure

/notebooks

PoC 1 LR RF GB.ipynb
Initial experimentation with classical ML models
- Linear Regression
- Random Forest
- Gradient Boosting

PoC 2 MLP CNN LSTM.ipynb
Experiments with neural network models
- MLP
- CNN
- LSTM

PoC 3 Prediccion.ipynb
Demand forecasting pipeline and model comparison

PoC 4 Incertidumbre.ipynb
Prediction uncertainty estimation and confidence intervals

PoC 4 IQR.ipynb
Outlier detection using statistical techniques


Additional datasets and experiment artifacts may be added as the project evolves.

---

# Data Description

The dataset is derived from **inventory movement reports (Kardex)** and includes:

- Date  
- SKU (product identifier)  
- Quantity In (inventory entry)  
- Quantity Out (sales)  
- Net inventory movement  

The demand variable used for modeling corresponds to:


Additional datasets and experiment artifacts may be added as the project evolves.

---

# Data Description

The dataset is derived from **inventory movement reports (Kardex)** and includes:

- Date  
- SKU (product identifier)  
- Quantity In (inventory entry)  
- Quantity Out (sales)  
- Net inventory movement  

The demand variable used for modeling corresponds to:
Demand = Quantity Out (Sales)


Data is aggregated by **day and by SKU**.

---

# Machine Learning Models Evaluated

Several predictive models were evaluated during experimentation.

## Baseline Models

- Naïve Forecast  
- Moving Average  

## Machine Learning Models

- Linear Regression  
- Random Forest  
- Gradient Boosting  
- XGBoost  

## Neural Network Models

- MLP (Multi-Layer Perceptron)  
- CNN (Convolutional Neural Network)  
- LSTM (Long Short-Term Memory)  

Model performance is evaluated using regression metrics.

---

# Evaluation Metrics

The following metrics are used to evaluate model performance:

- **MAE** — Mean Absolute Error  
- **RMSE** — Root Mean Squared Error  
- **sMAPE** — Symmetric Mean Absolute Percentage Error  
- **R²** — Coefficient of Determination  

These metrics allow comparison between baseline models and machine learning models.

---

# Inventory Recommendation Logic

The system integrates forecasting results with inventory management policies.

## Reorder Point
ROP = Demand during Lead Time + Safety Stock

## Safety Stock
Safety Stock = Z * σ * sqrt(Lead Time)


Where:

- **Z** = service level factor  
- **σ** = demand standard deviation  

Based on predicted demand and inventory levels, the system generates **replenishment recommendations**.

---

# Technologies Used

Python is the main programming language used in this project.

Key libraries include:

- pandas  
- numpy  
- scikit-learn  
- tensorflow / keras  
- matplotlib  
- seaborn  

The notebooks were primarily developed using:

- **Google Colab**  
- **Jupyter Notebook**

---

# How to Run the Notebooks

Clone the repository:

```bash
git clone https://github.com/yourusername/veritex-demand-forecasting
```
Install dependencies:

pip install pandas numpy scikit-learn tensorflow matplotlib seaborn

Open the notebooks:
jupyter notebook

Alternatively, notebooks can be executed directly in Google Colab.

Current Status

Current development stage:

Data preparation pipeline implemented
Multiple forecasting models evaluated
Inventory logic implemented
Uncertainty estimation experiments performed

Next steps include:

expanding the dataset
integrating automated pipelines
implementing the dashboard interface
scaling the system to additional SKUs
Ethical Considerations

This project does not use personal or sensitive data.

All datasets correspond to operational inventory and sales records.

The system is designed as a decision support tool, meaning that its recommendations should assist human decision-making rather than replace it.

Author

Ariel Fernando Carrillo Viera
Master's Program in Applied Artificial Intelligence
UDLA – Universidad de las Américas
