# Capstone Milestone 4

**CST - 590: Computer Science Capstone Project**  
**Nicholas Facciola**

---

## Testing Results and Analysis

### Project Information
**Prepared for:** Dr. Jeffrey Butler  
**Project:** Quantitative/Qualitative Trading Bot  
**Prepared by:** Nicholas Facciola

---

## Components Testing

### Test Batch Training (`test_batch_train.py`)

#### Overview
The `test_batch_train.py` script contains unit tests for the `train_models` function in the batch training module. It ensures that the function correctly processes stock data and trains models efficiently.

#### Tested Functionality
- Ensures that historical stock data preprocessing is executed.
- Confirms that models are trained for all available stock tickers.
- Validates that progress updates are triggered correctly.
- Mocks dependencies to simulate data fetching and processing.

#### Test Cases

- **`test_train_models`**  
  - Mocks the following functions:
    - `data_download.get_data`: Simulates fetching stock data.
    - `batch_train.qm.preprocess_all_stocks_data`: Simulates preprocessing stock data.
    - `batch_train.batch_train`: Simulates the model training function.

#### Mocked Functions
- `data_download.get_data`: Simulates fetching stock data.
- `batch_train.qm.preprocess_all_stocks_data`: Simulates preprocessing stock data.
- `batch_train.batch_train`: Simulates the model training function.

#### Test Outcome
The test confirms that the batch training process successfully handles multiple tickers and updates progress accordingly.  
![image](https://github.com/user-attachments/assets/2e057acb-a8c8-42a1-8071-cc5c20bfb8a3)

---

### Test Qualitative Model (`test_qual_model.py`)

#### Overview
The `test_qual_model.py` script tests the qualitative model by ensuring that financial news articles are fetched, cleaned, and analyzed correctly.

#### Tested Functionality
- Ensures that financial news data is retrieved correctly.
- Confirms that sentiment analysis is performed accurately.
- Validates the text preprocessing pipeline.
- Ensures that progress updates are triggered correctly.

#### Test Cases

- **`test_update_progress`**  
  - Mocks the following functions:
    - `fetch_news`: Simulates retrieving financial news articles.
    - `get_article_text`: Simulates extracting article content.
    - `pipeline`: Simulates running sentiment analysis on articles.
  - Simulates two tickers (`AAPL`, `GOOGL`) with sample news articles.
  - Ensures that sentiment analysis correctly assigns sentiment labels.
  - Confirms that the progress callback is executed with the expected values.

#### Mocked Functions
- `fetch_news`: Fetches financial news articles.
- `get_article_text`: Extracts article text from URLs.
- `pipeline`: Executes sentiment analysis.

#### Test Outcome
The test confirms that the qualitative model correctly processes news articles, extracts sentiment scores, and triggers progress updates appropriately.  
![image](https://github.com/user-attachments/assets/fbd3fc19-beee-41df-bbd6-9085f939404c)

---

## Requirements Testing

### Test Scheduler (`test_scheduler.py`)

#### Overview
The `test_scheduler.py` script tests the functionality of the `Scheduler` class to ensure that scheduled tasks execute correctly and handle errors properly.

#### Tested Functionality
- Ensures that the qualitative model is executed as scheduled.
- Validates logging behavior for tracking execution progress.
- Confirms that exceptions are handled gracefully.

#### Test Cases

- **`test_run_qualitative_model_success`**  
  - Mocks the `qual_model.determine_sentiments` function.  
  - Mocks the `logging` module.  
  - Ensures that `determine_sentiments` is executed once.  
  - Confirms that logging captures the start and completion of execution.

- **`test_run_qualitative_model_failure`**  
  - Mocks `qual_model.determine_sentiments` to raise an exception.  
  - Mocks the `logging` module.  
  - Ensures that the error is logged properly.  
  - Confirms that execution does not crash when an error occurs.

#### Mocked Functions
- `qual_model.determine_sentiments`: Executes the qualitative model.
- `logging`: Captures execution progress and errors.

#### Test Outcome
The test ensures that the scheduler executes tasks as expected and properly logs failures.  
![image](https://github.com/user-attachments/assets/4d307fc1-ed7d-453a-9541-5c9b939fef5c)

---

### Test Trade Execution (`test_trade_execution.py`)

#### Overview
The `test_trade_execution.py` script tests the `execute_trades` function to ensure that trades are executed correctly based on the generated buy/sell decisions.

#### Tested Functionality
- Ensures that encrypted API credentials are correctly loaded.
- Validates the existence and readability of the buy/sell decisions file.
- Confirms that market orders are submitted correctly.

#### Test Cases

- **`test_load_credentials_success`**  
  - Mocks file operations and decryption.  
  - Ensures that API credentials are successfully retrieved.  
  - Confirms that credentials are in the expected format.

- **`test_load_credentials_missing_files`**  
  - Mocks file existence checks to return `False`.  
  - Ensures that the function returns `False` when credential files are missing.

- **`test_load_credentials_decryption_error`**  
  - Mocks decryption to raise an exception.  
  - Ensures that errors in decryption do not crash execution.  
  - Confirms that the function fails gracefully.

- **`test_execute_trades_success`**  
  - Mocks API credential loading, trade execution, and file reading.  
  - Simulates a valid buy/sell decision file.  
  - Ensures that trades are executed correctly.  
  - Confirms that the correct number of trades is placed.

#### Mocked Functions
- `load_credentials`: Retrieves API credentials.
- `os.path.exists`: Checks file existence.
- `open`: Reads files securely.
- `Fernet`: Handles encryption and decryption.
- `TradingClient.submit_order`: Submits market orders.

#### Test Outcome
The test confirms that API credentials are securely loaded, the buy/sell file is validated, and trades are executed correctly without unexpected failures.  
![image](https://github.com/user-attachments/assets/eceb2049-ecb2-435e-93f5-cb28d7c2c49a)

---

## System Testing

### Test Main Window (`test_main_window.py`)

#### Overview
The `test_main_window.py` script ensures that the graphical user interface (GUI) initializes correctly, and all essential tables are present and functional.

#### Tested Functionality
- Ensures that all required tabs are loaded correctly.
- Confirms that each tab instance is properly initialized.
- Validates that the GUI components interact correctly.

#### Test Cases

- **`test_initial_tabs`**  
  - Confirms that the main window has exactly 9 tabs.  
  - Verifies that each tab has the correct title, including:  
    1. Welcome  
    2. Manual Training  
    3. Scheduled Training  
    4. Update Buy/Sell Decisions  
    5. View Decisions  
    6. Execute Trades  
    7. Performance Graph  
    8. Reports  
    9. Settings

- **`test_welcome_tab`**  
  - Confirms that the `WelcomeTab` instance is correctly initialized.

- **`test_manual_train_tab`**  
  - Confirms that the `ManualTrainTab` instance is correctly initialized.

- **`test_schedule_tab`**  
  - Confirms that the `ScheduleTab` instance is correctly initialized.

- **`test_buy_sell_tab`**  
  - Confirms that the `BuySellTab` instance is correctly initialized.

- **`test_decision_tab`**  
  - Confirms that the `DecisionTab` instance is correctly initialized.

- **`test_trade_execution_tab`**  
  - Confirms that the `TradeExecutionTab` instance is correctly initialized.

- **`test_performance_tab`**  
  - Confirms that the `PerformanceTab` instance is correctly initialized.

#### Test Outcome
Ensures that the main window initializes properly and all tabs are loaded correctly.  
![image](https://github.com/user-attachments/assets/17301a48-2c8f-465b-ac9e-043c3f8dbb12)

---

### Test Model Manager (`test_model_manager.py`)

#### Overview
The `test_model_manager.py` script validates the functionality of the `ModelManager` class, ensuring it correctly loads sentiment scores, processes models, and generates trading decisions.

#### Tested Functionality
- Ensures that sentiment scores are correctly loaded.
- Confirms that trained models are processed correctly.
- Validates the decision-making process for stock trading.

#### Test Cases

- **`test_model_generator`**  
  - Mocks the existence of model files.  
  - Ensures that models are correctly loaded.  
  - Confirms that models are properly associated with their respective stock tickers.

- **`test_make_decisions`**  
  - Mocks the model generator to return sample models.  
  - Mocks the `predict_ticker` function to simulate model predictions.  
  - Ensures that buy/sell decisions are generated correctly.  
  - Verifies that the decision file is created and written properly.

#### Mocked Functions
- `os.path.exists`: Simulates file existence checks.
- `pandas.read_csv`: Mocks loading of sentiment scores.
- `builtins.open`: Mocks file writing operations.
- `pickle.load`: Simulates model loading.
- `model_handler.predict_ticker`: Mocks stock return predictions.

#### Test Outcome
The test ensures that the `ModelManager` correctly loads sentiment scores, processes models, and generates buy/sell decisions accurately.  
![image](https://github.com/user-attachments/assets/11b069d2-c782-4259-843b-89e0202526e0)
