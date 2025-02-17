# Capstone Milestone 2

**CST - 590: Computer Science Capstone Project**  
**Nicholas Facciola**

---

## Architectural Plan

### Project Information

**Prepared for:** Dr. Jeffrey Butler  
**Project:** Quantitative/Qualitative Trading Bot  
**Prepared by:** Nicholas Facciola  

---

## Design Planning Summary

The **Quant/Qual Trading Bot** is a sophisticated hybrid trading application that leverages advanced machine learning techniques and natural language processing to predict stock market trends. The quantitative component integrates traditional machine learning techniques, including XGBoost and Random Forest, while the qualitative component uses natural language processing (NLP) to assess sentiment from financial news. This integrated approach ensures robust decision-making, balancing numerical and contextual insights, and offers actionable trade recommendations.

- **Primary Goal:** Outperform traditional trading strategies by combining numerical data analysis and contextual sentiment insights.
- **Key Features:**
  - **Quantitative Analysis:** Time-series forecasting using engineered technical indicators such as RSI, MACD, and rolling volatility.
  - **Qualitative Insights:** Sentiment scoring from financial articles, utilizing pre-trained transformer models for text classification.
  - **Hybrid Decision Making:** A weighted model manager combines predictions from both components to generate actionable trade decisions.

Traditional trading algorithms often falter when faced with sequential or unstructured data. The Quant/Qual Bot overcomes these challenges by synergizing structured (numerical) and unstructured (textual) data.

---

## Overview of Design Concepts

The bot’s architecture consists of three primary modules:
1. **Data Acquisition**
2. **Model Training & Prediction**
3. **Trade Execution**

These modules are complemented by a user-friendly GUI and an automated scheduler.

- **Data Acquisition:** Financial and sentiment data are retrieved from Yahoo Finance and other APIs. Preprocessing steps generate predictive features (RSI, MACD, etc.) and sentiment scores.
- **Model Training & Prediction:**
  - **Quantitative Models** (e.g., XGBoost, Random Forest) predict numerical trends.
  - **Qualitative Models** (e.g., DistilBERT) analyze sentiment.
  - Outputs are integrated via a weighted decision engine.
- **Trade Execution:** Decisions are executed through Alpaca’s API, ensuring seamless interaction with financial markets.

---

## Deliverables

### Deliverable Acceptance Log

| ID | Deliverable Description                                     | Comments     |
|----|-------------------------------------------------------------|-------------|
| 1  | Quantitative Model trained on historical stock data.        | Completed   |
| 2  | Qualitative Model analyzing news sentiment.                 | Completed   |
| 3  | Hybrid Decision Engine for buy/sell recommendations.        | Completed   |
| 4  | GUI for user interaction and model management               | In Progress |
| 5  | Back test module to compare performance against benchmarks  | Completed   |
| 6  | Scheduler for automated data fetching and model updates     | In Progress |
| 7  | Secure credentials management for trading APIs              | Completed   |

---

## Detailed Solution Architecture

### Overview

The architectural design of the Quant/Qual Trading Bot is structured to ensure **modularity**, **scalability**, and **ease of maintenance**, enabling seamless integration of new features or updates. The bot integrates multiple models and APIs to process data, train predictive algorithms, and execute trades efficiently.

- **Data Layer:** Fetches, preprocesses, and stores financial + sentiment data. Ensures clean input for downstream models.
- **Model Layer:** Divided into quantitative and qualitative models (XGBoost, Random Forest, Transformer models). Generates predictions and sentiment scores.
- **Integration Layer:** Combines outputs from both models using a weighted decision engine to calculate final trade recommendations.
- **Execution Layer:** Interfaces with trading APIs (Alpaca) to execute buy, sell, or hold decisions securely and efficiently.
- **User Interface Layer:** PyQt-based GUI for manual interactions, visualization, and monitoring.
- **Scheduler:** Automates tasks such as data updates, model training, and trade execution.

---

## Object and Data Elements

Below is a description of the key objects in the Quant/Qual Trading Bot, including their purpose, characteristics, data sources, and collection methods.

1. **Data Fetcher**  
   - **Purpose:** Fetches stock data and news articles for analysis.  
   - **Key Elements:**
     - Tickers: List of stock symbols (tickers.txt).
     - Stock Data: Historical stock prices (yfinance API).
     - News Data: Sentiment-related articles (Yahoo Finance RSS feed).

2. **Quantitative Model**  
   - **Purpose:** Processes historical stock data to generate predictions.  
   - **Key Elements:**
     - Feature Data: Stock features (RSI, MACD, OBV, etc.).
     - Model: XGBoost and Random Forest trained on features.
     - Results: Predicted next-day returns.

3. **Qualitative Model**  
   - **Purpose:** Analyzes sentiment from news articles.  
   - **Key Elements:**
     - Text Data: Cleaned and summarized text data.
     - Model: Pre-trained transformer (DistilBERT).
     - Sentiment Scores: Sentiment score for each stock.

4. **Model Manager**  
   - **Purpose:** Combines predictions from quantitative and qualitative models.  
   - **Key Elements:**
     - Quantitative Predictions: Next-day returns from quantitative models.
     - Sentiment Scores: Scores from qualitative models.
     - Decision Scores: Weighted combination of predictions and scores.
     - Actions: Buy/Sell/Hold recommendations.

5. **Trade Executor**  
   - **Purpose:** Executes trading decisions via Alpaca API.  
   - **Key Elements:**
     - Decisions: Buy/Sell/Hold recommendations.
     - API: Alpaca trading API.
     - Security: Encrypted credentials.

6. **Scheduler**  
   - **Purpose:** Automates repetitive tasks like model training and trading.  
   - **Key Elements:**
     - Tasks: Data fetching, model training, and trade execution.
     - Schedule: CRON jobs using APScheduler.

![image](https://github.com/user-attachments/assets/1ca9455b-ee3f-4f06-8f4a-9ea605c3e757)

---

## System Diagrams

The following system diagrams illustrate how the major components of the bot interact:

1. **Overall System Workflow Diagram**  
   Shows how the primary components (Data Acquisition, Model Training, Decision Engine, Trade Execution) interact.

![image](https://github.com/user-attachments/assets/0cb5367a-3138-4f45-8138-319cf04a3669)

2. **Data Acquisition Flowchart**  
   Outlines steps for fetching and preprocessing data.

![image](https://github.com/user-attachments/assets/00577ae1-1293-4b4d-aeb0-262df9de2b89)

3. **Quantitative Model Workflow**  
   Demonstrates how the quantitative model processes data and generates predictions.

![image](https://github.com/user-attachments/assets/0c636a50-eea0-4c26-8bd3-1bdc5ce1eded)

4. **Qualitative Model Workflow**  
   Explains the sentiment analysis process for news articles.

![image](https://github.com/user-attachments/assets/59f67ed5-588e-4e20-98cb-95032d7103a7)

5. **Decision Engine Workflow**  
   Illustrates how predictions and sentiment scores are combined to generate recommendations.

![image](https://github.com/user-attachments/assets/f2301465-2afe-4a83-a6b2-0b2076a30ccd)

6. **Trade Execution Workflow**  
   Shows the steps in executing trades via Alpaca API.

![image](https://github.com/user-attachments/assets/527f0188-b1a3-4f13-92f3-272683f709e6)

---

## Sequence Diagrams

Below are in-depth diagrams showing the workflows of key components, packages, and classes within the Quant/Qual Trading Bot:

- **Data Acquisition (data_download.py)**
  - Details fetching, processing, and storing of stock/news data.

![image](https://github.com/user-attachments/assets/767f0f76-970f-446a-9225-91cb33f28f64)

- **Quantitative Model Workflow (quant_model.py)**
  - Demonstrates how the quantitative model is trained and used for predictions.

![image](https://github.com/user-attachments/assets/bee11320-f231-4733-9906-956a4d23bc18)

- **Qualitative Model Workflow (qual_model.py)**
  - Focuses on the qualitative model’s sentiment analysis process.

![image](https://github.com/user-attachments/assets/fa0ae4f2-3877-497e-afa0-7375cc91d7c4)

- **Decision Engine Workflow (model_manager.py)**
  - Illustrates how predictions and sentiment scores are combined to generate decisions.

![image](https://github.com/user-attachments/assets/25ba1946-96ad-4698-a22d-062ba8b2c0ba)

- **Trade Execution Workflow (trade_execution.py)**
  - Details placing trade decisions via Alpaca API.

![image](https://github.com/user-attachments/assets/30c31b69-90a8-43c6-ad16-a1ddb4ed8e68)

---

## Algorithms

### Quantitative Model Algorithms

The quantitative model predicts next-day stock returns using historical market data and machine learning techniques. Key steps:

#### Feature Engineering

- **Lagged Returns**  
Compute percentage changes in stock prices over the past few days:
`lagged_return_t = (price_t - price_(t-1)) / price_(t-1)`

- **Technical Indicators**  
- **RSI (Relative Strength Index):** Measures overbought/oversold conditions.
- **MACD (Moving Average Convergence Divergence):** Difference between short-term (12-day) EMA and long-term (26-day) EMA.
- **OBV (On-Balance Volume):** Cumulative volume adjusted for price changes.

#### Model Training

- **Algorithms:**  
- **XGBoost**  
  - A gradient-boosting algorithm optimized for tabular data.  
  - Minimizes a loss function (e.g., MSE) using decision trees.  
  - Hyperparameter tuning with RandomizedSearchCV.
- **Random Forest**  
  - Ensemble of decision trees, reducing overfitting by averaging predictions.  
  - Configured with parameters like `n_estimators` and `max_depth`.
- **Stacking Regressor**  
  - Combines predictions from XGBoost and Random Forest using a linear regression meta-model.  
  - Formula:
    ```
    final_prediction = alpha * xgboost_prediction + beta * rf_prediction
    ```

#### Prediction

The trained model uses the most recent values of technical indicators and features to predict the next-day return for each stock.

---

### Qualitative Model Algorithms

The qualitative model analyzes financial news to compute sentiment scores.

#### Text Preprocessing

1. **Text Extraction**  
 - Use BeautifulSoup to retrieve the main content from news articles.
2. **Cleaning**  
 - Remove filler text, disclaimers, and promotional material using regex.
 - Normalize text (lowercase, remove non-alphanumeric characters).
3. **Summarization**  
 - Use Hugging Face's transformer-based summarization pipeline to condense lengthy articles into key points.

#### Sentiment Analysis

- **Algorithm:** Pre-trained transformer model (`distilbert-base-uncased-finetuned-sst-2-english`).
- **Steps:**  
- For each article, classify sentiment into **Positive**, **Negative**, or **Neutral**.
- Aggregate article-level sentiments to compute a stock-level score:
  ```
  stock_sentiment_score = average(article_sentiment_scores)
  ```

#### Parallel Processing

- Use Python's `ThreadPoolExecutor` to process multiple tickers/articles concurrently for efficiency.

---

### Decision Engine Algorithm

Integrates outputs from the quantitative and qualitative models to generate actionable trade recommendations.

- **Weighted Scoring**  
`decision_score = w_quant * quant_prediction + w_qual * sentiment_score`

Where `w_quant` and `w_qual` are weights for the quantitative and qualitative components.

- **Recommendation Rules**  
- **Buy** if `decision_score > 1`
- **Sell** if `decision_score < 0`
- **Hold** if `0 <= decision_score <= 1`

---

### Trade Execution Algorithm

Places trades using the Alpaca API.

1. **Load API Credentials**  
 - Decrypt using Fernet for secure handling.
2. **Load Buy/Sell Decisions**  
 - Read decisions from a CSV file generated by the decision engine.
3. **Place Trades**  
 - For each stock:
   - **Buy** if the decision is “Buy”.
   - **Sell** if the decision is “Sell” (and user holds sufficient quantity).
 - Submit orders via Alpaca’s API.

---

### Scheduler Algorithm

Automates recurring tasks (e.g., model training, trade execution).

1. **Initialize Scheduler**  
 - Use APScheduler for periodic tasks.
2. **Add Jobs**  
 - Fetch data daily at a set time.
 - Train quantitative models weekly.
 - Execute trades daily.
3. **Monitor**  
 - Log all job executions and handle exceptions gracefully.

---

## Detailed Specifications

Below is a detailed specification of all screens, interfaces, integration points, processes, conversions, and reports within the Quant/Qual Trading Bot system.

### Screens (GUI)

1. **Welcome Screen**  
 - **Description:** Landing page of the bot.  
 - **Key Features:**  
   - Overview of the bot’s purpose.  
   - Links to resources (GitHub Wiki, Alpaca website).  
   - Displays the application version.  
 - **UI Elements:**  
   - Title: *"Welcome to the Qual/Quant Trading Bot Dashboard!"*  
   - Buttons:
     - *"Visit GitHub Wiki"* (Opens documentation).
     - *"Visit Alpaca"* (Links to Alpaca signup/login).

2. **Manual Training Screen**  
 - **Description:** Allows users to manually train the quantitative and qualitative models.  
 - **Key Features:**  
   - Buttons to train models.  
   - Progress bar for training status.  
   - Status label for success or error messages.  
 - **UI Elements:**  
   - Buttons: *"Train Quantitative Model"*, *"Train Qualitative Model"*.  
   - Progress Bar, Status Label.

3. **Scheduled Training Screen**  
 - **Description:** Manages the training scheduler.  
 - **Key Features:**  
   - Start/stop buttons for the scheduler.  
   - Status indicator (running or stopped).  
 - **UI Elements:**  
   - Buttons: *"Start Scheduler"*, *"Stop Scheduler"*.  
   - Status Label: *"Scheduler is running"* or *"Scheduler is stopped"*.

4. **Update Buy/Sell Decisions Screen**  
 - **Description:** Updates recommendations based on model predictions.  
 - **Key Features:**  
   - Initiates decision-making with combined quantitative + qualitative results.  
   - Checks if necessary data/models are available.  
 - **UI Elements:**
   - Button: *"Update Decisions"*.  
   - Status Label: *"Decisions Updated Successfully"* or errors.

5. **View Decisions Screen**  
 - **Description:** Displays the latest buy/sell/hold recommendations.  
 - **Key Features:**  
   - Reads recommendations from CSV.  
   - Table format showing predictions, sentiment, and final action.  
 - **UI Elements:**  
   - Table Columns: *Ticker, Predicted Return, Sentiment Score, Decision Score, Action*.  
   - Status Label for last CSV modification date.

6. **Execute Trades Screen**  
 - **Description:** Places trades based on recommendations.  
 - **Key Features:**  
   - Executes buy/sell orders via Alpaca API.  
   - Displays trade status/errors.  
 - **UI Elements:**  
   - Button: *"Execute Trades"*.  
   - Status Label, Progress Bar.

7. **Performance Graph Screen**  
 - **Description:** Shows portfolio performance over time.  
 - **Key Features:**  
   - Graphs portfolio returns.  
   - Comparison against benchmark indices.  
 - **UI Elements:**  
   - Interactive plot using Matplotlib.

8. **Settings Screen**  
 - **Description:** Configures API keys, weights, and other bot parameters.  
 - **Key Features:**  
   - Update Alpaca credentials.  
   - Set weights for quantitative/qualitative models.  
 - **UI Elements:**  
   - Input Fields: *API Key, API Secret*.  
   - Sliders: *Adjust weighting for decision engine*.

---

### Integration Points

1. **Alpaca API**  
 - **Purpose:** Executes trades based on recommendations.  
 - **Endpoints:** `POST /v2/orders`, `GET /v2/positions`  
 - **Integration:**
   - Credentials stored securely (encrypted).
   - Handles errors for invalid credentials, rate limits, or failed trades.

2. **Yahoo Finance API**  
 - **Purpose:** Fetch historical stock data.  
 - **Endpoints:** `yfinance.download`  
 - **Integration:** Converts raw data into structured CSV for model training.

3. **Yahoo Finance RSS Feed**  
 - **Purpose:** Retrieves financial news articles.  
 - **Integration:** Uses BeautifulSoup for parsing RSS feeds and cleaning text.

---

### Process

1. **Data Fetching**  
 - Load stock tickers from `tickers.txt`.  
 - Fetch historical data via Yahoo Finance API.  
 - Fetch news via Yahoo Finance RSS.  
 - Preprocess data for technical indicators and sentiment.  
 - Save processed data to CSV.

2. **Model Training**  
 - **Quantitative:**
   - Load processed stock data.
   - Train XGBoost + Random Forest.
   - Tune hyperparameters (RandomizedSearchCV).
   - Save trained models in `/models`.
 - **Qualitative:**
   - Load preprocessed news data.
   - Analyze sentiment via DistilBERT.
   - Save sentiment scores to `sentiment_scores.csv`.

3. **Decision Making**  
 - Load quantitative predictions.
 - Load qualitative sentiment scores.
 - Combine via weighted formula.
 - Generate buy/sell/hold recommendations.
 - Save to `buy_sell_decisions.csv`.

4. **Trade Execution**  
 - Load Alpaca credentials.
 - Load decisions from CSV.
 - Place buy/sell orders via Alpaca API.
 - Log success/fail outcomes.

---

### Conversions

- **Technical Indicators:** Converts raw price/volume data into RSI, MACD, OBV, etc.  
- **News Sentiment:** Converts raw article text into sentiment scores.  
- **CSV Outputs:**  
- `all_stock_data.csv`: Preprocessed stock data.  
- `sentiment_scores.csv`: Sentiment scores per ticker.  
- `buy_sell_decisions.csv`: Final recommendations.

---

### Reports

#### Performance Reports
- **Content:** Portfolio returns over time, benchmark comparison (S&P 500), trade history.  
- **Format:** Interactive plot via Matplotlib in the GUI, optional PDF export.

#### Logs
- **Content:** Data fetching, model training, trade execution, error logs.  
- **Format:** Plain text in `/logs`.

---

## Requirements

### Packages and Software Libraries

#### Core Libraries

- **Numpy**  
- Numerical computations, matrix operations, rolling statistics.
- **Pandas**  
- Data manipulation (DataFrames), CSV I/O.
- **Matplotlib**  
- Visualization for technical indicators and performance graphs.
- **scikit-learn**  
- Machine learning (Random Forest, data preprocessing, hyperparam tuning).
- **XGBoost**  
- Gradient boosting for tabular data.
- **TensorFlow**  
- Deep learning backend (possible future neural network extensions).
- **Transformers**  
- Pre-trained NLP models (DistilBERT).
- **BeautifulSoup4**  
- Web scraping of RSS feeds.
- **Yfinance**  
- Fetching historical stock market data.
- **APScheduler**  
- Scheduling tasks (data fetch, training, trade execution).
- **Cryptography (Fernet)**  
- Encrypting/decrypting sensitive credentials.
- **PyQt5**  
- GUI development framework.
- **alpaca-py**  
- Alpaca trading API interface.

#### Additional Utilities

- **fpdf**  
- PDF generation for performance reports.
- **Logging**  
- Event/error tracking (e.g., data fetching, model training).
- **Threading**  
- Parallel processing for sentiment analysis.
- **Pickle**  
- Model serialization (`models/` directory).

---

### Hardware

- **Minimum Requirements:**  
- CPU: Intel i5 or equivalent  
- RAM: 8 GB  
- Storage: 5 GB free disk space  
- **Recommended Requirements:**  
- GPU: NVIDIA GPU with CUDA support (GTX 1060 or higher)  
- RAM: 16 GB or more  
- SSD storage recommended

---

### Software Technologies

- **Operating System**  
- **Linux (Ubuntu):** Preferred for stability and GPU driver compatibility  
- **Windows 10/11:** Supported with minor environment variable adjustments
- **APIs**  
- **Yahoo Finance:** Historical data (via `yfinance`).  
- **Yahoo Finance RSS Feed:** News articles for sentiment.  
- **Alpaca API:** Trade execution and position data.

---

## Security

The Quant/Qual Trading Bot implements several measures to protect data and ensure secure operations:

- **Credential Encryption:** API credentials (Alpaca) are stored encrypted using `cryptography.fernet`, decrypted only at runtime.  
- **HTTPS Usage:** All external API communications (Yahoo Finance, Alpaca) use secure HTTP protocols.  
- **Firewall/Proxy Compatibility:** The bot can run behind firewalls or proxies to block unauthorized access.  
- **Paper Trading:** Only paper trading is enabled during development to prevent financial risk.  
- **Validation:** All user inputs (e.g., ticker symbols) are validated to guard against malicious data.  
- **Single Instance:** The bot runs as a single instance to avoid duplicate trades or conflicts.  
- **Logging System:** Tracks data fetching, training, and trade execution but excludes sensitive details.  
- **Virtual Environment:** Python virtualenv or conda environment is used to isolate dependencies.

### Summary of Security Resources

| Resource             | Purpose                                        |
|----------------------|------------------------------------------------|
| **cryptography**     | Encrypt API keys and sensitive data            |
| **logging**          | Securely log system activities (excl. secrets) |
| **pip-audit**, Dependabot | Detect dependency vulnerabilities             |
| **virtualenv, conda**| Isolate the application environment            |
| Firewalls, IP Whitelisting | Protect against unauthorized network access  |
| **Alpaca paper trading** | Safely test trades in a sandbox environment    |


