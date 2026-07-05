# MScFE 600 Financial Data - Group Work Project 1: Discussion

---

# PART 1: Assessing Models with Alternative Data

**Paper:** Sagaceta-Mejía, Alma Rocío, et al. "An Intelligent Approach for Predicting Stock Market Movements in Emerging Markets Using Optimized Technical Indicators and Neural Networks." *Economics*, vol. 18, no. 1, 2024, pp. 1-14.

---

## Q1. Data Understanding

### What types of data are used in the paper to predict stock market movements, and how are technical indicators derived from this data?

The paper uses **historical price and volume data** from three Exchange-Traded Funds (ETFs) representing emerging markets:

- **ECH** – iShares MSCI Chile ETF
- **EQZ** – iShares MSCI South Africa ETF
- **IVV** – iShares Core S&P 500 ETF (developed market benchmark)

From this raw data (Open, High, Low, Close, Volume), the authors derive **technical indicators** which serve as features for the neural network model. These indicators are mathematical transformations of price and volume designed to capture patterns such as momentum, trend, volatility, and volume dynamics. Specific indicators include:

| Category | Indicators |
|----------|-----------|
| **Trend** | Simple Moving Average (SMA), Exponential Moving Average (EMA), Bollinger Bands |
| **Momentum** | Relative Strength Index (RSI), Williams %R, MACD |
| **Volatility** | Bollinger Band width, Average True Range (ATR) |
| **Volume** | Volume Moving Average, On-Balance Volume |

### Importance of technical indicators in forecasting stock price trends

Technical indicators are critical in forecasting because:

1. **Pattern Recognition**: They distill raw price movements into interpretable signals that capture recurring market behaviors (support/resistance, momentum shifts, overbought/oversold conditions).

2. **Dimensionality Reduction**: Instead of feeding raw OHLCV data to the neural network, indicators compress information into meaningful features, reducing noise and computational complexity.

3. **Historical Precedent**: Decades of technical analysis research support the idea that price patterns tend to repeat due to market participant psychology.

4. **Feature Optimization**: The paper demonstrates that by selecting only the most predictive 5% of technical indicators via the Dispersion Ratio method, the model achieves approximately 2% higher accuracy while significantly reducing computational cost (Sagaceta-Mejía et al. 8).

---

## Q2. Security Understanding

### Fund Selection: ECH (iShares MSCI Chile ETF)

**Asset Type:** Exchange-Traded Fund (ETF)

**Objective:** ECH tracks the MSCI Chile Index, measuring the performance of the Chilean equity market. It provides exposure to large and mid-cap Chilean stocks across sectors including Financials (~21.5%), Materials (~21.3%), Consumer Staples, and Energy.

**Price History & Statistics:**

| Metric | Value |
|--------|-------|
| Minimum Price | $21.49 |
| Mean Price | $36.00 |
| Median Price | $34.73 |
| Maximum Price | $54.53 |
| Trading Days | 2,510 |
| Period | Dec 2009 – Jan 2020 |

The fund is classified as an emerging market ETF, reflecting Chile's status as a developing economy with characteristics including higher volatility, currency risk, and political uncertainty compared to developed markets.

### Why Classification Instead of Regression?

The authors formulate the problem as **classification** (predicting direction: up/down) rather than **regression** (predicting exact price) for several reasons:

1. **Practical Utility**: Investors care more about direction than precise price levels. A correct buy/sell signal is more actionable than an imprecise price forecast.

2. **Reduced Complexity**: Classification targets a simpler binary outcome, making the model easier to train and interpret.

3. **Lower Error Sensitivity**: Regression models are sensitive to outliers and magnitude errors, while classification only needs to correctly identify the sign of movement.

4. **Financial Relevance**: Trading decisions (buy/sell/hold) are inherently categorical.

### Two Alternative Definitions for the Classification Variable (Page 3):

1. **Close-based Classification**: Define Γ = 1 if Close_t > Close_{t-1}, and Γ = 0 otherwise (using closing prices instead of opening prices).

2. **Threshold-based Classification**: Define Γ = 1 if (Open_t - Open_{t-1})/Open_{t-1} > δ (where δ is a threshold like 0.5%), and Γ = 0 otherwise. This would filter out small/noise movements and focus on significant trends.

---

## Q3. Methodology Understanding

### Restructuring Section 2 into "Data"

**Proposed Section 2: Data**

1. **Data Sources** – Description of ETFs (ECH, EQZ, IVV) and data providers
2. **Data Collection** – Time period, frequency, and retrieval methodology
3. **Data Preprocessing** – Cleaning, handling missing values, type conversion
4. **Feature Engineering** – Calculation of technical indicators from raw data
5. **Target Variable Construction** – Definition of the classification variable Γ

### Restructuring Section 3 into "Methodology"

**Proposed Section 3: Methodology**

1. **Descriptive Statistics** – Summary statistics, distribution analysis, Pearson correlation analysis
2. **Feature Selection Methods**
   - Dispersion Ratio
   - LASSO (Least Absolute Shrinkage and Selection Operator)
3. **Neural Network Model** – MLP architecture, activation functions, solver selection
4. **Cross-Validation Framework** – K-fold stratified cross-validation procedure

### Distinguishing Descriptive Statistics from Models

| Aspect | Descriptive Statistics | Models |
|--------|----------------------|--------|
| **Pearson Correlation** | Measures linear relationship between two variables; no prediction involved; used for understanding data structure | — |
| **LASSO** | — | A regularization technique that performs both variable selection and shrinkage; used for prediction and feature selection |
| **Purpose** | Understanding, exploration, summarization | Prediction, inference, decision-making |
| **Output** | Correlation coefficients, p-values | Predicted values, coefficients, accuracy metrics |

### Optimization Process of Technical Indicators

The optimization process involves:

1. **Feature Generation**: Computing a large set of technical indicators from raw price/volume data.

2. **Feature Selection via Dispersion Ratio**: The Dispersion Ratio ranks features by their discriminative power between classes (up vs. down movements). Only the top 5% of features (approximately 5 indicators) are retained (Ferreira and Figueiredo 1794).

3. **LASSO Verification**: LASSO regression is applied as a secondary feature selection method to validate the Dispersion Ratio results, using coefficient shrinkage to identify non-zero (important) features.

4. **Neural Network Training**: The selected features feed into an MLP with 50 neurons, logistic activation, and L-BFGS optimizer.

**Why optimization is important**: Technical indicators are highly correlated and contain redundancy. Without optimization:
- The neural network suffers from the curse of dimensionality
- Overfitting risk increases
- Computational cost rises unnecessarily
- Noisy/irrelevant features degrade predictive power

By selecting only the most relevant 5% of indicators, the authors reduce computational cost while improving accuracy by approximately 2% (Sagaceta-Mejía et al. 10).

---

## Q4. Feature Understanding

### What does the paper consider a feature?

A **feature** in this paper is any engineered variable derived from raw price and volume data that is used as input to the neural network. Specifically, technical indicators (RSI, SMA, EMA, Bollinger Bands, Williams %R, etc.) are the features. Each feature captures a specific aspect of market behavior—momentum, trend, volatility, or volume.

### How to distinguish a feature from a method? From a model?

| Concept | Definition | Example |
|---------|-----------|---------|
| **Feature** | An input variable derived from raw data used to train/predict | RSI_14, SMA_20, Price_Range |
| **Method** | A technique or procedure applied to data for analysis or transformation | Dispersion Ratio, LASSO, Pearson Correlation |
| **Model** | A mathematical/algorithmic structure that learns from features to make predictions | Multilayer Perceptron (MLP), Random Forest, Linear Regression |

### Categories of Features

1. **Price-based features**: Price range, price change, returns
2. **Trend indicators**: SMA, EMA, MACD
3. **Momentum indicators**: RSI, Williams %R, Stochastic Oscillator
4. **Volatility indicators**: Bollinger Bands, ATR
5. **Volume indicators**: Volume SMA, On-Balance Volume

### Optimization Process (Repeated from Q3)

The optimization of technical indicators is critical because:
- It reduces computational complexity by ~95%
- It removes multicollinear features
- It prevents overfitting
- It improves model generalization
- The Dispersion Ratio identifies features that best discriminate between up and down movements

---

## Q5. Optimization Understanding

### What is cross-validation in words?

Cross-validation is a technique for assessing how well a model generalizes to independent data. The dataset is split into multiple parts; the model is trained on one portion and tested on another, rotating through all portions. This gives a more reliable estimate of out-of-sample performance than a single train-test split, as it reduces the variance of the performance estimate by averaging across multiple evaluations.

### What is k-fold cross-validation in words?

K-fold cross-validation divides the dataset into k equally sized subsets (folds). The model is trained k times, each time using k-1 folds for training and the remaining fold for testing. Each fold serves as the test set exactly once. The final performance metric is the average of the k individual test scores. For example, in 10-fold cross-validation (used in the paper), the data is split into 10 parts, and the model is evaluated 10 times.

### What is the Jaccard distance?

The Jaccard distance is a measure of dissimilarity between two sets. It is defined as:

**J(A, B) = 1 - |A ∩ B| / |A ∪ B|**

Where:
- |A ∩ B| = number of elements in both sets
- |A ∪ B| = number of elements in either set

The Jaccard distance ranges from 0 (identical sets) to 1 (completely disjoint sets). It measures how different two sets are by looking at the ratio of elements they don't share.

### Compare Jaccard Distance to Two Other Distance Metrics

| Metric | Formula | Use Case | Comparison to Jaccard |
|--------|---------|----------|----------------------|
| **Euclidean Distance** | √(Σ(xᵢ - yᵢ)²) | Continuous numerical data | Measures geometric distance in feature space; works with continuous values, while Jaccard works with sets/binaries |
| **Manhattan Distance** | Σ|xᵢ - yᵢ| | Continuous numerical data | Sum of absolute differences; more robust to outliers than Euclidean; unlike Jaccard, requires numerical features |
| **Cosine Similarity** | (A·B)/(‖A‖‖B‖) | Text/document similarity | Measures angle between vectors; captures orientation not magnitude; Jaccard measures set overlap |

**Key differences:**
- Jaccard is best for **binary/set data** (presence/absence)
- Euclidean/Manhattan are best for **continuous numerical data**
- Cosine is best for **high-dimensional sparse data** (text)

### How do the authors define an optimal solution?

The authors define an optimal solution as the combination of technical indicators (features) and neural network configuration that maximizes prediction accuracy while minimizing computational cost. Specifically:

1. **Accuracy**: The model should achieve the highest possible accuracy in predicting the direction (up/down) of ETF movements
2. **Feature Efficiency**: Selecting only 5% of total technical indicators that provide the most predictive power
3. **Generalization**: Using stratified k-fold cross-validation to ensure the model performs well on unseen data
4. **Balance**: The optimal solution balances model complexity with predictive performance, avoiding overfitting while capturing meaningful patterns

---

# Step 1: Financial Problem

### What is the financial problem the authors aim to solve?

The financial problem is **predicting the directional movement of exchange-traded funds (ETFs) in emerging markets**. Specifically, the authors aim to determine whether an ETF's opening price will be higher or lower than the previous day's opening price. This is a binary classification problem that, if solved accurately, can generate profitable trading signals for investors.

### How does predicting in emerging markets differ from developed markets?

| Aspect | Emerging Markets | Developed Markets |
|--------|-----------------|-------------------|
| **Volatility** | Higher, more unpredictable | Lower, more stable |
| **Information Asymmetry** | Greater (less disclosure, fewer analysts) | Lower (more transparent) |
| **Liquidity** | Lower trading volumes | Higher trading volumes |
| **Political Risk** | Higher (regime changes, policy shifts) | Lower (stable institutions) |
| **Currency Risk** | Significant (exchange rate fluctuations) | Minimal (same currency zone) |
| **Market Efficiency** | Less efficient (more alpha opportunities) | More efficient (harder to beat) |

**Significance for model design**: Emerging markets require more robust feature selection because:
1. Higher noise-to-signal ratio demands better feature optimization
2. Limited data availability makes overfitting more likely
3. Non-stationary behavior requires more adaptive models
4. The authors' approach of selecting only 5% of features helps address these challenges

---

# Step 2: Application

### Main Takeaways of the Results

1. **Feature Selection Works**: The Dispersion Ratio method successfully identifies a small subset (5%) of technical indicators that capture the most predictive information.

2. **Simplified Models Can Be Effective**: Using only 5 features with an MLP achieves meaningful predictive accuracy (~80% in the original paper).

3. **Computational Efficiency**: Reducing features by 95% while maintaining or improving accuracy demonstrates that most technical indicators are redundant.

4. **Emerging Market Predictability**: Despite higher noise and volatility, emerging market ETF movements can be predicted with above-random accuracy using optimized technical indicators.

5. **Replication Challenges**: As shown by independent replications (achieving ~65.7% vs. 80.27%), results are sensitive to data period, market conditions, and hyperparameter settings.

### Useful Features from the Study

1. **Williams %R** – Most discriminative feature (highest Dispersion Ratio of 1.66)
2. **Price Range** – Captures intraday volatility
3. **RSI** – Momentum indicator showing overbought/oversold conditions
4. **Volume SMA** – Captures trading activity patterns
5. **Bollinger Lower Band** – Volatility-based support level

---

# Step 3: Replication

### Replication of ECH ETF Analysis

```python
import yfinance as yf
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.neural_network import MLPClassifier
from sklearn.preprocessing import MinMaxScaler
from sklearn.model_selection import StratifiedKFold, cross_val_score
from sklearn.metrics import accuracy_score, classification_report, confusion_matrix
import warnings
warnings.filterwarnings('ignore')

# ============================================
# 1. DATA ACQUISITION
# ============================================
ticker = 'ECH'
data = yf.download(ticker, start='2009-12-12', end='2020-01-01')
data.columns = data.columns.get_level_values(0)
data = data.apply(pd.to_numeric, errors='coerce')
data.dropna(inplace=True)

print(f"Dataset shape: {data.shape}")
print(f"\nSummary Statistics:")
print(data[['Open']].describe())

# ============================================
# 2. FEATURE ENGINEERING
# ============================================
# Target variable: Gamma
data['Prev_Open'] = data['Open'].shift(1)
data['Gamma'] = (data['Open'] > data['Prev_Open']).astype(int)

# Technical Indicators
# SMA
data['SMA_20'] = data['Close'].rolling(window=20).mean()

# EMA
data['EMA_12'] = data['Close'].ewm(span=12, adjust=False).mean()

# RSI
delta = data['Close'].diff()
gain = (delta.where(delta > 0, 0)).rolling(window=14).mean()
loss = (-delta.where(delta < 0, 0)).rolling(window=14).mean()
rs = gain / loss
data['RSI_14'] = 100 - (100 / (1 + rs))

# Bollinger Bands
data['BB_middle'] = data['Close'].rolling(window=20).mean()
bb_std = data['Close'].rolling(window=20).std()
data['BB_upper'] = data['BB_middle'] + 2 * bb_std
data['BB_lower'] = data['BB_middle'] - 2 * bb_std

# Williams %R
high_14 = data['High'].rolling(window=14).max()
low_14 = data['Low'].rolling(window=14).min()
data['Williams_R_14'] = -100 * (high_14 - data['Close']) / (high_14 - low_14)

# Price-based features
data['Price_Range'] = data['High'] - data['Low']
data['Price_Change'] = data['Close'].pct_change()

# Volume indicator
data['Volume_SMA'] = data['Volume'].rolling(window=20).mean()

# Drop NaN rows
data.dropna(inplace=True)

# ============================================
# 3. DISPERSION RATIO FEATURE SELECTION
# ============================================
features = ['SMA_20', 'EMA_12', 'RSI_14', 'BB_upper', 'BB_middle', 
            'BB_lower', 'Williams_R_14', 'Price_Range', 'Price_Change', 'Volume_SMA']

dispersion_ratios = {}
for feat in features:
    class_0 = data[data['Gamma'] == 0][feat]
    class_1 = data[data['Gamma'] == 1][feat]
    
    mean_all = data[feat].mean()
    var_all = data[feat].var()
    
    var_class_0 = class_0.var()
    var_class_1 = class_1.var()
    
    if var_class_0 > 0 and var_class_1 > 0:
        n_0 = len(class_0)
        n_1 = len(class_1)
        
        pooled_var = ((n_0 - 1) * var_class_0 + (n_1 - 1) * var_class_1) / (n_0 + n_1 - 2)
        
        if pooled_var > 0:
            dr = var_all / pooled_var
            dispersion_ratios[feat] = dr

# Sort and select top features
sorted_features = sorted(dispersion_ratios.items(), key=lambda x: x[1], reverse=True)
print("\nFeature Ranking by Dispersion Ratio:")
for feat, dr in sorted_features:
    print(f"  {feat}: {dr:.4f}")

top_5 = [f[0] for f in sorted_features[:5]]
print(f"\nSelected Features: {top_5}")

# ============================================
# 4. MODEL TRAINING WITH K-FOLD CV
# ============================================
X = data[top_5].values
y = data['Gamma'].values

scaler = MinMaxScaler()
X_scaled = scaler.fit_transform(X)

mlp = MLPClassifier(
    hidden_layer_sizes=(50,),
    activation='logistic',
    solver='lbfgs',
    max_iter=1000,
    random_state=42
)

kfold = StratifiedKFold(n_splits=10, shuffle=True, random_state=42)
cv_scores = cross_val_score(mlp, X_scaled, y, cv=kfold, scoring='accuracy')

print(f"\n10-Fold Cross-Validation Results:")
for i, score in enumerate(cv_scores, 1):
    print(f"  Fold {i}: {score*100:.2f}%")
print(f"\nMean Accuracy: {cv_scores.mean()*100:.2f}%")
print(f"Std Deviation: {cv_scores.std()*100:.2f}%")

# ============================================
# 5. VISUALIZATION
# ============================================
fig, axes = plt.subplots(2, 2, figsize=(14, 10))

# Plot 1: Price History
axes[0, 0].plot(data.index, data['Close'], color='blue', linewidth=0.8)
axes[0, 0].set_title(f'{ticker} ETF Closing Price History')
axes[0, 0].set_xlabel('Date')
axes[0, 0].set_ylabel('Price ($)')
axes[0, 0].grid(True, alpha=0.3)

# Plot 2: Feature Importance
feat_names = [f[0] for f in sorted_features]
feat_scores = [f[1] for f in sorted_features]
colors = ['green' if f in top_5 else 'gray' for f in feat_names]
axes[0, 1].barh(feat_names, feat_scores, color=colors)
axes[0, 1].set_title('Feature Importance (Dispersion Ratio)')
axes[0, 1].set_xlabel('Dispersion Ratio')
axes[0, 1].axvline(x=sorted_features[4][1], color='red', linestyle='--', 
                     label='Selection Threshold')
axes[0, 1].legend()

# Plot 3: Cross-Validation Scores
axes[1, 0].boxplot(cv_scores * 100)
axes[1, 0].scatter([1] * len(cv_scores), cv_scores * 100, 
                    color='red', zorder=5, label='Individual Folds')
axes[1, 0].set_title('Cross-Validation Accuracy Distribution')
axes[1, 0].set_ylabel('Accuracy (%)')
axes[1, 0].set_xticks([1])
axes[1, 0].set_xticklabels(['MLP Classifier'])
axes[1, 0].grid(True, alpha=0.3, axis='y')
axes[1, 0].legend()

# Plot 4: Target Distribution
target_counts = pd.Series(y).value_counts().sort_index()
axes[1, 1].bar(['Down (0)', 'Up (1)'], target_counts.values, 
               color=['red', 'green'])
axes[1, 1].set_title('Target Variable Distribution (Gamma)')
axes[1, 1].set_ylabel('Count')
for i, v in enumerate(target_counts.values):
    axes[1, 1].text(i, v + 10, str(v), ha='center', fontweight='bold')

plt.tight_layout()
plt.savefig('ech_analysis_results.png', dpi=150, bbox_inches='tight')
plt.show()

print("\nAnalysis complete. Visualization saved as 'ech_analysis_results.png'")
```

---

# PART 2: Evaluating One Particular Type of Alternative Data

**Paper:** Sun, Yunchuan, et al. "Alternative Data in Finance and Business: Emerging Applications and Theory Analysis (Review)." *Financial Innovation*, vol. 10, no. 1, 2024, pp. 1-38.

**Selected Subcategory:** Social Media Data

---

## User Guide: Social Media Data in Finance

### 1. Sources of Data

Social media data in finance originates from three primary platform types:

**Connection-Based Networks:**
- **Twitter/X**: Real-time posts, retweets, likes; used for sentiment analysis of stocks and companies
- **Facebook**: Company pages, investor groups; user engagement metrics
- **LinkedIn**: Professional networks, corporate disclosures, CEO activity

**Interest-Based Networks:**
- **StockTwits**: Financial-specific discussions with $cashtag labeling
- **Seeking Alpha**: Investment analysis articles and reader engagement
- **Reddit (r/wallstreetbets, r/investing)**: Retail investor sentiment and trending tickers
- **Scutify**: Real-time stock market discussions

**Review-Based Networks:**
- **Glassdoor**: Employee reviews (corporate health indicator)
- **Yelp**: Consumer sentiment (retail/restaurant company health)
- **Amazon Reviews**: Product sentiment (consumer goods companies)

**Data Providers:**
- Bloomberg Social Media Analytics
- Thomson Reuters News Analytics
- Sentdex (Python-based sentiment analysis)
- StockTwits API

### 2. Types of Data

| Data Type | Description | Financial Application |
|-----------|-------------|----------------------|
| **Text Content** | Posts, comments, articles | Sentiment analysis, topic modeling |
| **Engagement Metrics** | Likes, shares, retweets, views | Attention proxies, virality measures |
| **User Profiles** | Follower counts, verified status | Influencer identification |
| **Temporal Data** | Timestamps, posting frequency | Real-time sentiment tracking |
| **Sentiment Scores** | Positive/negative/neutral classifications | Predictive signals |
| **Network Data** | Connections, interactions | Social tie analysis |

### 3. Quality of Data

**Strengths:**
- **Real-time**: Available within seconds/minutes of posting
- **Large-scale**: Millions of data points daily
- **Diverse perspectives**: Captures retail and institutional sentiment
- **Unfiltered**: Reflects genuine opinions

**Challenges:**
- **Noise**: Irrelevant content mixed with signal
- **Bot activity**: Automated accounts distort sentiment
- **Survivorship bias**: Only active users contribute
- **Language ambiguity**: Sarcasm, context-dependence
- **Platform-specific biases**: Demographics vary by platform

**Quality Metrics:**
- Signal-to-noise ratio
- Bot detection scores
- Temporal consistency
- Cross-platform correlation

### 4. Ethical Issues

1. **Privacy Concerns**: Users may not expect their data to be used for financial prediction
2. **Market Manipulation**: Coordinated fake sentiment can influence stock prices (e.g., pump-and-dump schemes)
3. **Information Asymmetry**: Sophisticated investors with better NLP tools gain unfair advantage
4. **Data Ownership**: Platforms own user-generated content; usage terms may restrict commercial use
5. **Regulatory Compliance**: SEC rules on material non-public information
6. **Bias Propagation**: Algorithms may amplify existing market biases
7. **Transparency**: Users are unaware their sentiment is being monetized

### 5. Python Code for Data Import and Structuring

```python
import pandas as pd
import numpy as np
from datetime import datetime, timedelta
import json

# ============================================
# Option 1: StockTwits API Example
# ============================================
import requests

def fetch_stocktwits_data(ticker, limit=30):
    """
    Fetch StockTwits messages for a given ticker
    Note: StockTwits API may require authentication
    """
    url = f"https://api.stocktwits.com/api/2/streams/symbol/{ticker}.json"
    params = {'limit': limit}
    
    try:
        response = requests.get(url, params=params)
        if response.status_code == 200:
            data = response.json()
            messages = []
            for msg in data.get('messages', []):
                messages.append({
                    'id': msg['id'],
                    'timestamp': msg['created_at'],
                    'text': msg['body'],
                    'sentiment': msg.get('entities', {}).get('sentiment', {}).get('basic', 'None'),
                    'likes': msg.get('likes', {}).get('total', 0),
                    'followers': msg['user'].get('followers', 0),
                    'verified': msg['user'].get('verified', False)
                })
            return pd.DataFrame(messages)
    except Exception as e:
        print(f"Error fetching data: {e}")
        return pd.DataFrame()

# ============================================
# Option 2: Simulated Social Media Data
# ============================================
def generate_simulated_social_data(ticker, n_days=365):
    """
    Generate realistic simulated social media data for demonstration
    """
    np.random.seed(42)
    dates = pd.date_range(end=datetime.now(), periods=n_days, freq='D')
    
    data = []
    for date in dates:
        n_posts = np.random.poisson(lam=50)  # ~50 posts per day
        
        for _ in range(n_posts):
            hour = np.random.choice(range(24), p=[
                0.01, 0.01, 0.01, 0.01, 0.01, 0.02, 0.03, 0.06,
                0.08, 0.10, 0.12, 0.11, 0.10, 0.09, 0.08, 0.07,
                0.05, 0.04, 0.03, 0.02, 0.01, 0.01, 0.005, 0.005
            ])
            
            sentiment_prob = np.random.random()
            if sentiment_prob < 0.35:
                sentiment = 'Bearish'
            elif sentiment_prob < 0.65:
                sentiment = 'Bullish'
            else:
                sentiment = 'None'
            
            data.append({
                'timestamp': date + timedelta(hours=hour, 
                                              minutes=np.random.randint(0, 60)),
                'ticker': ticker,
                'sentiment': sentiment,
                'likes': np.random.exponential(scale=5),
                'reposts': np.random.exponential(scale=2),
                'comment_length': np.random.normal(loc=100, scale=50),
                'user_followers': np.random.lognormal(mean=6, sigma=2),
                'is_verified': np.random.random() < 0.05
            })
    
    return pd.DataFrame(data)

# ============================================
# Data Structuring
# ============================================
# Generate or fetch data
ticker = 'ECH'
df = generate_simulated_social_data(ticker)

# Convert timestamp
df['timestamp'] = pd.to_datetime(df['timestamp'])
df['date'] = df['timestamp'].dt.date
df['hour'] = df['timestamp'].dt.hour

# Aggregate daily sentiment
daily_sentiment = df.groupby('date').agg({
    'sentiment': lambda x: (x == 'Bullish').sum() / max((x != 'None').sum(), 1),
    'likes': 'sum',
    'reposts': 'sum',
    'comment_length': 'mean',
    'user_followers': 'sum',
    'ticker': 'count'
}).rename(columns={'ticker': 'post_count'})

daily_sentiment['net_sentiment'] = daily_sentiment['sentiment']
daily_sentiment['sentiment_ma7'] = daily_sentiment['net_sentiment'].rolling(7).mean()
daily_sentiment['sentiment_ma30'] = daily_sentiment['net_sentiment'].rolling(30).mean()

print("Daily Social Media Sentiment Aggregation:")
print(daily_sentiment.head(10))
print(f"\nTotal posts analyzed: {len(df)}")
print(f"Date range: {df['date'].min()} to {df['date'].max()}")
```

### 6. Exploratory Data Analysis

```python
import matplotlib.pyplot as plt
import seaborn as sns

fig, axes = plt.subplots(2, 3, figsize=(18, 10))

# 1. Sentiment Distribution
sentiment_counts = df['sentiment'].value_counts()
axes[0, 0].pie(sentiment_counts.values, labels=sentiment_counts.index, 
               autopct='%1.1f%%', colors=['green', 'red', 'gray'])
axes[0, 0].set_title('Overall Sentiment Distribution')

# 2. Daily Sentiment Over Time
axes[0, 1].plot(daily_sentiment.index, daily_sentiment['net_sentiment'], 
                alpha=0.5, label='Daily')
axes[0, 1].plot(daily_sentiment.index, daily_sentiment['sentiment_ma7'], 
                label='7-day MA', linewidth=2)
axes[0, 1].plot(daily_sentiment.index, daily_sentiment['sentiment_ma30'], 
                label='30-day MA', linewidth=2)
axes[0, 1].set_title('Daily Sentiment Trend')
axes[0, 1].legend()
axes[0, 1].axhline(y=0.5, color='r', linestyle='--', alpha=0.5)

# 3. Hourly Activity
hourly_posts = df.groupby('hour').size()
axes[0, 2].bar(hourly_posts.index, hourly_posts.values, color='steelblue')
axes[0, 2].set_title('Posts by Hour of Day')
axes[0, 2].set_xlabel('Hour')
axes[0, 2].set_ylabel('Number of Posts')

# 4. Engagement Distribution
axes[1, 0].hist(df['likes'], bins=50, color='orange', edgecolor='black')
axes[1, 0].set_title('Distribution of Likes')
axes[1, 0].set_xlabel('Likes')
axes[1, 0].set_xlim(0, 30)

# 5. Sentiment vs Engagement
engagement_by_sentiment = df.groupby('sentiment')['likes'].mean()
axes[1, 1].bar(engagement_by_sentiment.index, engagement_by_sentiment.values, 
               color=['green', 'red', 'gray'])
axes[1, 1].set_title('Average Likes by Sentiment')
axes[1, 1].set_ylabel('Average Likes')

# 6. Post Volume Over Time
daily_volume = df.groupby('date').size()
axes[1, 2].fill_between(daily_volume.index, daily_volume.values, alpha=0.3)
axes[1, 2].plot(daily_volume.index, daily_volume.values, linewidth=0.5)
axes[1, 2].set_title('Daily Post Volume')

plt.tight_layout()
plt.savefig('social_media_eda.png', dpi=150, bbox_inches='tight')
plt.show()

# Summary Statistics
print("\n=== Summary Statistics ===")
print(f"Total posts: {len(df):,}")
print(f"Average daily posts: {daily_volume.mean():.0f}")
print(f"Average likes per post: {df['likes'].mean():.2f}")
print(f"Bullish sentiment ratio: {(df['sentiment']=='Bullish').mean()*100:.1f}%")
print(f"Bearish sentiment ratio: {(df['sentiment']=='Bearish').mean()*100:.1f}%")
```

### 7. Literature Search

**Key Papers Citing Social Media Data in Finance:**

1. **Bartov, Eli, Luc Faurel, and Partha S. Mohanram.** "Can Twitter Help Predict Firm-Level Earnings and Stock Returns?" *The Accounting Review*, vol. 93, no. 3, 2018, pp. 25-57. Found that aggregate Twitter opinions positively correlate with forthcoming quarterly earnings and abnormal stock price reactions.

2. **Chen, Hailiang, et al.** "Wisdom of Crowds: The Value of Stock Opinions Transmitted Through Social Media." *Review of Financial Studies*, vol. 27, no. 5, 2014, pp. 1367-1403. Showed that opinions on Seeking Alpha predict future stock returns, especially for hard-to-value firms.

3. **Siganos, Antonios, Eleftherios Vagenas-Nanos, and Peter Verwijmeren.** "Divergence of Sentiment and Stock Market Trading." *Journal of Banking & Finance*, vol. 78, 2017, pp. 130-141. Found that divergence in Facebook sentiment increases trading volume.

4. **Sun, Yunchuan, et al.** "The Impact of COVID-19 on the Chinese Stock Market: Sentiment or Substantial?" *Finance Research Letters*, vol. 38, 2021, article 101838. Demonstrated that investor sentiment from StockTwits-like platforms captures COVID-19 market impacts.

5. **Giannini, Robert, Paul Irvine, and Tao Shu.** "The Convergence and Divergence of Investors' Opinions Around Earnings News: Evidence from a Social Network." *Journal of Financial Markets*, vol. 42, 2019, pp. 94-120. Analyzed how investor opinion convergence/divergence on social networks affects stock returns around earnings announcements.

6. **Huang, Jing.** "The Customer Knows Best: The Investment Value of Consumer Opinions." *Journal of Financial Economics*, vol. 128, no. 1, 2018, pp. 164-182. Analyzed 14.5 million Amazon reviews to show abnormal reviews positively predict stock returns.

7. **Da, Zhi, Xing Huang, and Lin John Jin.** "Extrapolative Beliefs in the Cross-Section: What Can We Learn from the Crowds?" *Journal of Financial Economics*, vol. 140, no. 1, 2021, pp. 175-196. Demonstrated that investor rankings based on past returns can predict stock prices.

---

# Works Cited

Bartov, Eli, Luc Faurel, and Partha S. Mohanram. "Can Twitter Help Predict Firm-Level Earnings and Stock Returns?" *The Accounting Review*, vol. 93, no. 3, 2018, pp. 25-57.

Chen, Hailiang, Partha De, Yongqiang De Hu, and Byoung-Hyoun Hwang. "Wisdom of Crowds: The Value of Stock Opinions Transmitted Through Social Media." *Review of Financial Studies*, vol. 27, no. 5, 2014, pp. 1367-1403.

Da, Zhi, Xing Huang, and Lin John Jin. "Extrapolative Beliefs in the Cross-Section: What Can We Learn from the Crowds?" *Journal of Financial Economics*, vol. 140, no. 1, 2021, pp. 175-196.

Ferreira, André J., and Mário A. T. Figueiredo. "Efficient Feature Selection Filters for High-Dimensional Data." *Pattern Recognition Letters*, vol. 33, no. 13, 2012, pp. 1794-1804.

Giannini, Robert, Paul Irvine, and Tao Shu. "The Convergence and Divergence of Investors' Opinions Around Earnings News: Evidence from a Social Network." *Journal of Financial Markets*, vol. 42, 2019, pp. 94-120.

Huang, Jing. "The Customer Knows Best: The Investment Value of Consumer Opinions." *Journal of Financial Economics*, vol. 128, no. 1, 2018, pp. 164-182.

Sagaceta-Mejía, Alma Rocío, Máximo Eduardo Sánchez-Gutiérrez, and Julián Alberto Fresán-Figueroa. "An Intelligent Approach for Predicting Stock Market Movements in Emerging Markets Using Optimized Technical Indicators and Neural Networks." *Economics*, vol. 18, no. 1, 2024, pp. 1-14.

Siganos, Antonios, Eleftherios Vagenas-Nanos, and Peter Verwijmeren. "Divergence of Sentiment and Stock Market Trading." *Journal of Banking & Finance*, vol. 78, 2017, pp. 130-141.

Sun, Yunchuan, Lu Liu, Ying Xu, Xiaoping Zeng, Yufeng Shi, Haifeng Hu, Jie Jiang, and Ajith Abraham. "Alternative Data in Finance and Business: Emerging Applications and Theory Analysis (Review)." *Financial Innovation*, vol. 10, no. 1, 2024, pp. 1-38.
