# ts_bachelor_2025_2026

Undergraduate course, academic year **2025–2026**

***

### Homework Assignments

#### Lecture 1 — Introduction to Time Series and Noise
1.1 Environment setup  
1.2 Generate different types of noise (white, brown, pink)  
1.3 Audibly explore generated noise samples  
1.4 Generate simple time series with and without noise  

***

#### Lecture 2 — Decomposition and Stationarity
2.1 Load a time series from a `.csv` file  
2.2 Decompose the series into its components  
2.3 Test the series for stationarity  
2.4 Reconstruct an additive series  
2.5 Reconstruct a multiplicative series  
2.6 Explore autocorrelation and correlograms  

***

#### Lecture 3 — Trend, Seasonality, and AR Models
3.1 Check time series for stationarity  
3.2 Remove trend and retest stationarity  
3.3 Remove seasonality and retest stationarity  
3.4 Compute autocorrelation  
3.5 Compute partial autocorrelation  
3.6 Build an AR (AutoRegressive) model  
3.7 Evaluate model metrics  

***

#### Lecture 4 — Time Series Forecasting and Anomaly Handling
4.1 Forecast using ARMA and ARIMA models  
4.2 Evaluate prediction metrics  
4.3 Introduce missing values  
4.4 Handle missing values using multiple algorithms  
4.5 Detect outliers  
4.6 Remove outliers using various algorithms  

***

#### Lectures 5–6 — Tree-Based Models and Final Project Preparation
5.1 Forecast time series using a decision tree  
5.2 Apply Random Forest for forecasting  
5.3 Compare performance metrics  
5.4 Detect anomalies using Isolation Forest  
5.5 Search for datasets for the final course project  

   - For predictive modeling: multivariate time series  
   - For classification tasks: a collection of univariate series  

***

#### Lecture 7 — Similarity and Classification of Time Series
7.1 Generate 21 signals (time series), 3 classes × 7 samples each  
   *Make them similar within classes but distinct between classes*  
7.2 Compute distances using Euclidean and DTW metrics  
7.3 Briefly describe obtained results  
7.4 Prepare a dataset from generated series  
7.5 Split the dataset into training and test parts  
7.6 Train classifiers: KNN with DTW, KNN with standard distance, and TimeSeriesForest  
7.7 Summarize results  

***

#### Lecture 9 — Shapelets and Time Series Classification
9.1 Generate 20 signals (time series), 2 classes × 10 samples each  
   *Again: maximally similar within class, distinct between classes*  
9.2 Find shapelets  
9.3 Construct a dataset for classification  
9.4 Split into train/test  
9.5 Train any classifier  
9.6 Summarize results  

***

#### Lecture 10 — Sound and Spectral Analysis
10.1 Record two different sounds  
10.2 Compute their spectral characteristics (spectrum, MFCC, GFCC)  
10.3 Build a spectrogram  
10.4 Analyze their similarities and differences  

***

#### Lecture 11 — Audio Filtering and Smoothing
11.1 Find any `.wav` file with a music track  
11.2 Load and visualize it  
11.3 Apply Fourier-based filters (low-pass, high-pass, band-pass, band-stop)  
11.4 Apply exponential, double, and triple exponential smoothing  
11.5 Explore Laplace transform and apply Chebyshev and Butterworth filters (low-, high-, band-, and band-stop)  
11.6 Always include visualizations  

***

#### Lecture 12 — Forecasting with LSTM
Use an LSTM-based model for prediction.  
Dataset: either your project dataset or any public time series dataset from sources such as  
[Kaggle – Predictive Maintenance Dataset](https://www.kaggle.com/datasets/boyangs444/process-data-for-predictive-maintenance)

***

#### Lecture 13 — Forecasting with DeepAR
Use the DeepAR model for forecasting.  
Dataset: ECG data from the previous lecture’s notebook.  

***

### Final Project Requirements

1. Use a **multivariate** time series (some benchmarks from `sktime` framework)
2. Problem type: **classification** or **regression**  
3. Include a **preprocessing pipeline**  
4. Implement **at least three** feature extraction methods  
5. Use **at least two classical** and **three neural** models  
6. Evaluate with **at least five metrics per model**  
7. Provide concise, clear conclusions for each model and for the overall results  

***

Would you like me to format this as a polished syllabus document (with course overview, grading, and resources) or keep it as a clean Markdown reference for your teaching repository (e.g., GitHub or Notion)?