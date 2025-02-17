# Capstone Milestone 3
**CST – 590: Computer Science Capstone Project**  
**Nicholas Facciola**

---

## System Entities

Below is a high-level overview of the system entities for the algorithmic trading bot, followed by a diagram showcasing its main components.

1. **User Interface (GUI)**
   - Provides a graphical interface to configure strategies, monitor real-time data, and execute trades.
   - Offers visualization tools (charts for market data, model performance, and P&L).

2. **Configuration Model**
   - Allows users to specify strategy settings, configure risk limits (e.g., stop-loss), and input API keys securely.
   - Includes model hyperparameter settings for fine-tuning the predictive models.

3. **Data Handling Model**
   - Fetches real-time market data and historical data from APIs.
   - Cleans and preprocesses raw data into features used by models.

4. **Prediction & Decision Model**
   - The “brain” of the bot.
   - Trains models using past data and generates predictions (e.g., price movements or volatility).
   - Implements trading logic based on predictions and risk management rules.

5. **Execution & Monitoring**
   - Interfaces with broker APIs to execute buy/sell/hold orders.
   - Monitors trade execution and notifies users of anomalies or completed trades.

6. **Logging & Analytics**
   - Logs every trade, decision, and error for auditing purposes.
   - Analyzes trade performance and provides users with metrics like Sharpe Ratio, Win Rate, and more.

![image](https://github.com/user-attachments/assets/397bc43e-3d98-4999-9d00-0634ae7f06d9)

---

## Mapping of Functional Requirements

The following table maps the functional requirements to their corresponding functions in the source code and lists required dependencies.

| Requirement              | Satisfying Functions/Modules                                              | Dependencies                                      |
|--------------------------|---------------------------------------------------------------------------|---------------------------------------------------|
| **(FR1 - Data Handling)**<br>Fetch and preprocess stock data | `data_download.get_data()`<br>`quant_model.preprocess_all_stocks_data()` | yfinance, tickers.txt                             |
| **(FR2 - Quantitative Model)**<br>Build and train models for quantitative stock price predictions | `quant_model.build_quant_model()`<br>`quant_model.compute_rsi()`<br>`quant_model.compute_macd()`<br>`quant_model.compute_obv()`<br>`quant_model.save_model()`<br>`quant_model.load_model()`<br>`batch_train.batch_train()`<br>`batch_train.train_models()` | scikit-learn, xgboost, tensorflow                |
| **(FR3 - Qualitative Model)**<br>Perform sentiment analysis on financial news | `qual_model.fetch_news()`<br>`qual_model.basic_cleanup()`<br>`qual_model.get_article_text()`<br>`qual_model.add_senitment()`<br>`qual_model.determine_sentiments()` | BeautifulSoup, transformers, pandas, yahoo_fin   |
| **(FR4 - Model Integration)**<br>Combine predictions from both models to generate a decision score | `model_handler.predict_ticker()`<br>`model_manager.make_decisions()`<br>`model_manager.model_generator()` | pandas, pickle                                    |
| **(FR5 - Trade Execution)**<br>Execute buy/sell decisions using Alpaca API | `trade_execution.load_credentials()`<br>`trade_execution.execute_trades()` | alpaca-py, cryptography,<br>buy_sell_decisions.csv |
| **(FR6 - Scheduler)**<br>Automate tasks such as data fetching, model training, and trade execution | `scheduler.Scheduler()`<br>`Scheduler.run_qualitative_model()`<br>`Scheduler.run_quantitative_model()`<br>`Scheduler.run_trade_execution()` | apscheduler, logging                              |
| **(FR7 - Graphical User Interface)**<br>Provide a user-friendly interface for managing the bot | `qt_main_window.MainWindow()`<br>`qt_main_window.ManualTrainTab()`<br>`qt_main_window.TradeExecutionTab()`<br>`qt_main_window.DecisionTab()`<br>`qt_main_window.ScheduleTab()` | PyQt5                                             |
| **(FR8 - Logging and Monitoring)**<br>Log activities and allow users to monitor the bot’s performance | `qt_main_window.PerformanceTab()`<br>`qt_main_window.ReportsTab()` | logging, matplotlib, fpdf                         |
| **(FR9 - Security)**<br>Secure sensitive data, such as API credentials | `qt_main_window.SettingsTab()`<br>`config.json`<br>`encryption_key.key` | cryptography                                      |
| **(FR10 - Configuration and Customization)**<br>Enable users to configure tickers, API credentials, and model weights | `tickers.txt`<br>`model_manager.quant_weight`<br>`model_manager.qual_weight` | n/a                                               |

---

## Source Code Listing

A summary of each file in the program:

- **`batch_train.py`**  
  Defines standalone functions like `batch_train` and `train_models` for model training management.

- **`qual_model.py`**  
  Contains utility functions such as `fetch_news`, `basic_cleanup`, and `determine_setiments` for qualitative model processing.

- **`quant_model.py`**  
  Contains standalone functions like `preprocess_all_stocks_data`, `compute_rsi`, and `build_quant_model` for quantitative model training and feature engineering.

- **`model_handler.py`**  
  Implements utility functions like `get_recent_data`, `preprocess_for_prediction`, and `predict_ticker` for handling data and making predictions.

- **`model_manager.py`**  
  Defines the `model_manager` class which manages the integration of quantitative predictions and qualitative sentiment scores.  
  **Key methods:**  
  - `model_generator()` loads models from disk iteratively.  
  - `load_setiments()` reads sentiment scores from a CSV file.  
  - `make_decisions()` computes decision scores and generates buy/sell/hold recommendations.

- **`trade_execution.py`**  
  Contains utility functions such as `load_credentials` and `execute_trades` for handling API credentials and executing trades.

- **`scheduler.py`**  
  Defines the `scheduler` class which handles the automation of tasks using APScheduler.  
  **Key methods:**  
  - `run_qualitative_model()` executes the qualitative model to update sentiment scores.  
  - `run_quantitative_model()` trains quantitative models on schedule.  
  - `run_trade_execution()` executes trades based on updated decision scores.  
  - `start()` starts the scheduler.  
  - `stop()` stops the scheduler.

- **`data_download.py`**  
  Contains a single function `get_data` for fetching historical stock data.

- **`qt_main_window.py`**  
  Defines several classes for the GUI:
  1. **`MainWindow`**:  
     - Implements the main GUI window with multiple tabs for different features.  
     - **Key attributes**:  
       - `tabs`, a `QTabWidget` containing all the feature tabs  
       - `scheduler`, an instance of the `Scheduler` class for managing automated tasks  
     - **Key methods**:  
       - `on_tab_changed()` handles tab change events (like triggering graph plotting).  

  2. **`WelcomeTab`**  
     - Displays a welcome message and links to resources (e.g., GitHub and Alpaca).

  3. **`ManualTrainTab`**  
     - Allows manual training of quantitative and qualitative models via buttons.  
     - **Key methods**:  
       - `train_quant_model()` initiates training for the quantitative model.  
       - `train_qual_model()` initiates training for the qualitative model.

  4. **`ScheduleTab`**  
     - Manages the automation scheduler for tasks such as model training and trade execution.  
     - **Key methods**:  
       - `start_scheduler()`, starts the scheduler thread.  
       - `stop_scheduler()`, stops the scheduler thread.

  5. **`DecisionTab`**  
     - Displays the buy/sell/hold decisions generated by the models.  
     - **Key methods**:  
       - `load_decisions_from_csv()` reads decisions from a CSV file and populates a table.

  6. **`BuySellTab`**  
     - Allows users to update buy/sell decisions.  
     - **Key methods**:  
       - `execute_trades()` reads decision scores and executes trades.

  7. **`PerformanceTab`**  
     - Visualizes portfolio performance using a graph.  
     - **Key methods**:  
       - `plot_graph()` generates a performance graph based on recent data.

  8. **`ReportTab`**  
     - Generates PDF reports of trading performance and portfolio breakdown.

  9. **`SettingsTab`**  
     - Allows users to configure application settings for the Alpaca API.

  10. **`TrainingWorker`** (a `QThread`)  
      - Manages asynchronous training tasks with progress tracking.  
      - **Key methods**:
        - `run()`, executes the training process.
        - `stop()`, stops the thread gracefully.

  11. **`SchedulerThread`** (another `QThread`)  
      - Defines a thread for running the Scheduler in the background.  
      - **Key methods**:  
        - `run()`, starts the scheduler and executes tasks periodically.
        - `stop()`, requests the thread to stop.

  12. **`DataFetchThread`**  
      - Fetches data for portfolio performance visualization in a background thread.  
      - **Key methods**:  
        - `run()`, fetches and processes data.

- **`app.py`**  
  - Acts as the entry point to initialize the `MainWindow` GUI.

---

## Implementation Plan

### Integration of Required Software

To ensure the bot functions as intended, the following software components need to be integrated:

- **Libraries and APIs:**
  - `yfinance` for data fetching
  - `alpaca-py` for trade execution via the Alpaca API
  - `transformers` for sentiment analysis using pre-trained models
  - `PyQt5` for the graphical user interface
  - `ApsScheduler` for task scheduling

- **Databases**  
  - No database is directly used; instead, CSV files (`all_stock_data.csv`, `sentiment_scores.csv`, and `buy_sell_decisions.csv`) handle temporary data storage and retrieval.

- **Dependencies Management**  
  - If building from source, use the `requirements.txt` file to install dependencies:
    ```
    pip install -r requirements.txt
    ```
  - If running from a bundled application, the dependencies will be packaged within the application directory.

### Deployment Strategy

- **Deployment as an Executable Application:**
  - The bot will be packaged into a standalone executable using tools like PyInstaller.
  - This approach allows users to run the bot without manually installing Python or libraries.

- **Deployment Files:**
  - Windows: `.exe` file
  - Linux: `.appimage` or equivalent

- **Deployment Steps:**
  1. Package the application with:
     ```
     pyinstaller --onedir --noconfirm app.py
     ```
  2. Distribute the packaged file via a release platform (e.g., GitHub).

- **System Compatibility:**
  - Compatible with both Windows and Linux.
  - Verify GPU acceleration support with NVIDIA CUDA if available.

### Environment Configuration

1. Create a `tickers.txt` file for stock symbols to monitor.
2. Encrypt Alpaca API credentials in `alpaca_credentials.json` using the `cryptography` library.

---

## Activities for Implementation

1. **System Setup**
   - Install all required libraries.
   - Set up directories for logs, data, and models.
   - Configure environment variables to prevent multiple app instances.

2. **Deployment Configuration**
   - Package and deploy the GUI application using PyQt5.
   - Ensure robust error handling for missing or incorrect config files.

3. **Model Training and Integration**
   - **Quantitative Model**:  
     - Train initial quantitative models using the GUI’s `ManualTrainTab` or automation.
   - **Qualitative Model**:  
     - Fetch and preprocess financial news, then generate sentiment scores.
   - **Integration**:  
     - Combine predictions:
       ```
       Decision Score = (Quant Weight × Next-Day Return) + (Qual Weight × Sentiment Score)
       ```

4. **Scheduler Activation**
   - Enable automation via the Scheduler tab:
     - **Daily task**: Fetch financial news and update sentiment scores.
     - **Weekly task**: Train quantitative models using historical stock data.
     - **Trade execution**: Trigger trading decisions at market open based on model recommendations.

5. **Testing and Validation**
   - **Paper Trading**:  
     - Verify trading functionality using Alpaca’s paper trading environment.
   - **Performance Monitoring**:  
     - Test portfolio performance visualization and logging features.

6. **Documentation and Support**
   - Provide a `README.md` with instructions for installation, usage, and troubleshooting.
   - Include configuration examples (e.g., `tickers.txt`, `alpaca_credentials.json`).

---

## Potential Impacts

- **Positive**:
  - Simplifies trading by automating data analysis and decision-making.
  - Offers a user-friendly interface for non-technical users.
  - Reduces the manual effort involved in stock trading.

- **Challenges**:
  - Users without GPUs may experience slower model training.
  - Incorrect or missing API credentials can block trade execution.
  - Dependency or Python version issues may hamper installation.

---

## Risk Mitigation

- **API Failure**:  
  - Implement retry mechanisms in `data_download.py` and `trade_execution.py`.
- **Data Corruption**:  
  - Validate the integrity of CSV files before processing.
- **Model Errors**:  
  - Handle exceptions during model training and prediction in `quant_model.py` and `qual_model.py`.

---

## Rollout Plan

1. **Pilot Phase**  
   - Deploy the bot to a small user group for initial testing.  
   - Use paper trading for risk-free evaluation.

2. **Full Deployment**  
   - Package and release the bot as an executable once pilot feedback is addressed.

---
