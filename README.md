# Bike Rental Demand Prediction Using LSTM

## 1. Introduction

Bike-sharing services have become a popular transportation alternative in many cities. However, the demand for rental bicycles often changes depending on the time of day and people's daily activities.

Predicting bicycle rental demand can help service operators manage bicycle availability and reduce the possibility of shortages or unused bicycles.

This project implements a **Long Short-Term Memory (LSTM)** model to predict hourly bicycle rental demand based on historical rental patterns.

LSTM is selected because it is designed to process sequential data and learn temporal relationships between previous and future observations. This makes it suitable for identifying patterns in bicycle rental activities over time.

**Project Objective:**
- Analyze historical bicycle rental patterns.
- Develop an LSTM model to predict hourly rental demand.
- Evaluate the model's prediction performance using MAE and RMSE.

## 2. Case Description

### Problem Identification

Bike-sharing services often experience fluctuations in rental demand throughout the day. This can result in a shortage of bicycles during busy hours or too many unused bicycles during periods of low demand.

Without an accurate demand estimation, operators may find it difficult to manage bicycle availability efficiently.

### Proposed Solution

This project uses an LSTM model to predict the number of bicycle rentals in the next hour by analyzing rental data from the previous 24 hours.

The model learns historical usage patterns to estimate future demand.

### Why LSTM?

LSTM is suitable for this problem because bicycle rental data is sequential. Rental activities at a particular time may be influenced by patterns from previous hours.

LSTM can retain important information from previous observations and learn temporal dependencies, allowing it to recognize recurring rental patterns and generate future predictions.

## 3. Data Description

### Dataset Source

The dataset used in this project is the **Bike Sharing Dataset** obtained from the UCI Machine Learning Repository.

Dataset link: https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset

### Dataset Information

- Dataset Name: Bike Sharing Dataset
- Source: UCI Machine Learning Repository
- Total Records: 17,379 observations
- Data Period: 2011–2012
- Data Frequency: Hourly
- File Used: `hour.csv`

### Selected Features

The original dataset contains several features related to bicycle rentals, time, and weather conditions.

However, this implementation focuses on the `cnt` column.

| Feature | Description |
|---|---|
| `cnt` | Total number of bicycles rented per hour |

The `cnt` feature is used as the target variable for prediction.

### Data Preprocessing

The following preprocessing steps are performed:

1. **Feature Selection:** Select the `cnt` column from the original dataset.
2. **Train-Test Split:** Divide the dataset into 80% training data and 20% testing data while maintaining chronological order.
3. **Normalization:** Apply MinMaxScaler to scale the rental counts between 0 and 1.
4. **Sequence Creation:** Use the previous 24 hourly observations as input to predict the next hourly rental count.

The resulting input sequence has the shape of 24 time steps with 1 feature.

## 4. Performance Analysis

### Model Architecture

The LSTM model consists of the following layers:

| Layer | Configuration | Purpose |
|---|---|---|
| LSTM | 64 units | Learn sequential patterns |
| Dropout | 0.2 | Reduce overfitting |
| LSTM | 32 units | Process learned temporal information |
| Dense | 1 unit | Generate the final prediction |

### Model Configuration

| Parameter | Value |
|---|---|
| Model | LSTM |
| Optimizer | Adam |
| Loss Function | Mean Squared Error |
| Epochs | 20 |
| Batch Size | 32 |
| Training Data | 80% |
| Testing Data | 20% |
| Input Sequence Length | 24 hours |

### Evaluation Metrics

The model is evaluated using two metrics:

**1. Mean Absolute Error (MAE)**

MAE measures the average absolute difference between the actual rental counts and the predicted rental counts.

A lower MAE indicates that the model's predictions are closer to the actual values.

**2. Root Mean Squared Error (RMSE)**

RMSE measures prediction errors while giving greater weight to larger errors.

A lower RMSE indicates better prediction performance and fewer large prediction errors.

### Prediction Results

The model's predictions are compared with actual bicycle rental counts using a visualization graph.

The graph helps identify how well the model follows the actual rental demand patterns.

**Evaluation Results:**

| Metric | Result |
|---|---|
| MAE | 40.050341712711734 |
| RMSE | 57.400100125713955 |

**Performance Discussion:**

[Insert a short discussion based on your actual MAE, RMSE, and prediction graph.]

For example, discuss whether the predicted values follow the general trend of actual rental demand and whether the model struggles to predict sudden increases or decreases.

## 5. Coding

The project is implemented using Python in Google Colab.

### Libraries Used

- Pandas: Data manipulation and processing.
- NumPy: Numerical operations.
- Matplotlib: Data visualization.
- Scikit-learn: Data normalization and model evaluation.
- TensorFlow/Keras: LSTM model development and training.

### Implementation Workflow

The implementation consists of the following steps:

1. Import the required libraries.
2. Download and load the Bike Sharing Dataset.
3. Select the hourly rental count feature (`cnt`).
4. Normalize the data using MinMaxScaler.
5. Create sequential input data using the previous 24 hours.
6. Split the data into training and testing sets.
7. Build the LSTM architecture.
8. Train the model using the training dataset.
9. Evaluate the model using MAE and RMSE.
10. Visualize the actual and predicted rental counts.

### Project Notebook

The complete implementation and execution results are available in the Google Colab notebook.

**Google Colab:** [Insert your Google Colab link here]

**GitHub Repository:** [Insert your GitHub repository link here]

---

## Conclusion

This project demonstrates the application of Long Short-Term Memory (LSTM) for predicting bicycle rental demand using sequential historical data.

By learning rental patterns from the previous 24 hours, the model attempts to estimate the number of bicycle rentals in the following hour.

The project shows how recurrent neural networks can be applied to real-world time-series prediction problems and potentially support better bicycle-sharing resource management.
