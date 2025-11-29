# 🚗 Motor Vehicle Manufacturing – Time Series Analysis  
Analysis of Türkiye Motor Vehicle Manufacturing Production Data

Bu repo, Türkiye’de motorlu kara taşıtları imalat sanayisine ait üretim verileri üzerinde yapılan kapsamlı bir **zaman serisi analizi** çalışmasını içerir. Çalışmada veri keşfi, ön işleme, mevsimsellik-trend analizi, durağanlık testleri, çeşitli zaman serisi modellerinin kurulması ve karşılaştırılması gibi adımlar bulunmaktadır.

---

# 🇹🇷 Türkçe Açıklama

## 📌 Projenin Amacı
Bu çalışma, Türkiye motorlu araç imalat endüstrisine ait zaman serisi verilerini kullanarak:

- Trend ve mevsimsellik yapısını incelemek,
- Veriyi durağanlaştırmak,
- SARIMA / SARIMAX modelleri kurmak,
- ETS (Exponential Smoothing) gibi alternatif yöntemleri değerlendirmek,
- Regresyon tabanlı modeller ile karşılaştırma yapmak,
- Artık analizleri ile modellerin uygunluğunu ölçmek,
- En düşük hata metriklerine sahip modeli belirlemek

amaçlarıyla hazırlanmıştır.

Veri, ekonomik analiz, sanayi üretimi tahmini ve makro ekonomik göstergelerin modellenmesi gibi alanlarda kullanılabilir.

---

## 🧪 Kullanılan Yöntemler

### ✔️ Veri Keşfi & Görselleştirme
- Trend ve mevsimsellik incelemeleri  
- Zaman serisi ayrıştırma  
- Aykırı değer tespiti  
- Otokorelasyon & PACF grafikleri  

### ✔️ Durağanlık Testleri
- ADF (Augmented Dickey-Fuller)  
- KPSS testi  
- Fark alma ve log dönüşümleri  

### ✔️ Modeller
- **SARIMA / Seasonal ARIMA**  
- **SARIMAX (regresörlü ARIMA)**  
- **ETS (Error-Trend-Seasonal)**  
- **Regresyon tabanlı tahmin modelleri**  
- Cross-validation ile performans karşılaştırması  

### ✔️ Değerlendirme Metrikleri
- MAE  
- RMSE  
- MAPE  
- R²  
- Artıkların beyaz gürültü olup olmadığının testi  

---

## 📁 Çalışma Dosyaları

- **motor_vehicle_manufacturing1.ipynb**  
  Tüm analiz sürecinin yer aldığı Python Jupyter Notebook dosyası.

Veri seti notebook içinde doğrudan yüklenmekte veya kaynak bağlantısı belirtilmektedir.

# ENG:
# 🚗 Motor Vehicle Manufacturing – Time Series Analysis  
Comprehensive Analysis of Turkey’s Motor Vehicle Manufacturing Production Data

This repository contains an end-to-end time series analysis of Turkey’s motor vehicle manufacturing production dataset. The project includes data exploration, preprocessing, trend and seasonality analysis, stationarity testing, time series modeling, and model comparison.

---

## 📌 Project Objective

The main goals of this study are to:

- Analyze long-term trend and seasonality patterns  
- Apply stationarity tests such as ADF and KPSS  
- Decompose the time series  
- Build SARIMA and SARIMAX models  
- Evaluate ETS (Exponential Smoothing) models  
- Compare regression-based forecasting methods  
- Perform residual diagnostics  
- Identify the best model using error metrics  

This project can support industrial production forecasting, macroeconomic analysis, and economic research.

---

## 🧪 Methods Used

### ✔️ Exploratory Data Analysis
- Visualization of production levels  
- Trend and seasonality inspection  
- Seasonal decomposition  
- Outlier detection  
- ACF & PACF analysis  

### ✔️ Stationarity Testing
- ADF (Augmented Dickey-Fuller) test  
- KPSS test  
- Log transformation and differencing  

### ✔️ Time Series Models
- **SARIMA (Seasonal ARIMA)**  
- **SARIMAX (ARIMA with exogenous variables)**  
- **ETS (Error – Trend – Seasonality models)**  
- **Regression models for forecasting**  
- Cross-validation for model performance comparison  

### ✔️ Evaluation Metrics
- MAE (Mean Absolute Error)  
- RMSE (Root Mean Squared Error)  
- MAPE (Mean Absolute Percentage Error)  
- R² Score  
- Residual white noise checks  

---

## 📁 Project Files

- **motor_vehicle_manufacturing1.ipynb**  
  Contains the entire analysis including preprocessing, modeling, diagnostics, and visualizations.

---
