# Capstone Milestone 1

**CST - 590: Computer Science Capstone Project**  
**Nicholas Facciola**  

---

## Capstone Project Proposal

### General Information

**Project Name:** Quant/Qual Trading Bot  
**Author:** Nicholas Facciola  
**Date:** January 15th, 2025  

---

### Project Overview and Project Objectives

#### Problem Statement
The stock market is highly volatile and requires extensive analysis of both historical price trends (quantitative data) and current market sentiment (qualitative data). Most retail investors lack the resources or expertise to combine these data types efficiently, resulting in suboptimal trading decisions and missed opportunities for profit. This project addresses these challenges by developing a hybrid trading bot that integrates machine learning models for quantitative predictions and sentiment analysis for qualitative insights.

#### Background
Algorithmic trading has revolutionized financial markets, but integrating qualitative insights such as news sentiment remains challenging. This project combines:
- **Quantitative analysis:** Predictive modeling of historical stock prices using technical indicators and machine learning algorithms.
- **Qualitative analysis:** Sentiment evaluation of financial news articles using Natural Language Processing (NLP) techniques.

The bot supports decision-making by providing actionable insights, improving both retail and institutional trading strategies.

#### Project Objectives
- **Core Objective:** Develop a robust trading bot combining quantitative and qualitative analysis that maintains above 80% accuracy, adapts to changing market conditions, and operates reliably across diverse market scenarios.

- **Sub Objectives:**
  - Extract, clean, and analyze news articles for sentiment with a turnaround time of under 1 minute per article.
  - Integrate paper trading functionalities using the Alpaca API for realistic trade simulations.
  - Build a user-friendly GUI with training, scheduling, and execution capabilities.

#### Challenges
- **Technical:**
  - Ensuring data quality and availability from multiple sources.
  - Optimizing model performance across diverse market scenarios.
- **Operational:**
  - Handling API rate limits and potential downtime.
  - Balancing computational costs, especially during model training.

#### Benefits and Opportunities
- **For Users:**
  - Automated, data-driven stock trading recommendations.
  - Time savings by eliminating manual data analysis.
- **For Research:**
  - A scalable framework for exploring hybrid trading models.
  - Potential contributions to financial AI research through insights on combining quantitative and qualitative data.

#### Project Scope
The scope of the project includes designing the bot, implementing quantitative and qualitative models, integrating a user-friendly GUI, and validating the bot’s performance through paper trading.

---

### Work Breakdown Structure

| ID | Task                                 | Dependencies        | Status    | Effort Hours | Cost | Start Date  | Planned Completion | Estimate to Completion | Actual Completion | Resource  |
|----|--------------------------------------|---------------------|----------|--------------|------|-------------|--------------------|------------------------|-------------------|-----------|
| 1  | Design Quantitative Model            | -                   | Completed | 40           | $0   | 10/24/2024  | 10/31/2024        | -                      | 10/31/2024        | Developer |
| 2  | Implement quantitative model         | Model design        | Completed | 80           | $0   | 10/31/2024  | 11/14/2024        | -                      | 11/14/2024        | Developer |
| 3  | Design Qualitative Model            | -                   | Completed | 40           | $0   | 11/14/2024  | 11/21/2024        | -                      | 11/21/2024        | Developer |
| 4  | Implement qualitative model         | Model design        | Completed | 40           | $0   | 11/21/2024  | 11/28/2024        | -                      | 11/28/2024        | Developer |
| 5  | Develop GUI                          | Model implementation| Completed | 80           | $0   | 11/28/2024  | 12/12/2024        | -                      | 12/12/2024        | Developer |
| 6  | Integrate Models with Alpaca API     | Model implementations | Completed | 40           | $0   | 12/12/2024  | 12/18/2024        | -                      | 12/18/2024        | Developer |
| 7  | Unit Testing                         | All components developed | Pending | 40           | $0   | 1/2/2025    | 1/8/2025          | 1/8/2025               | -                 | Developer |
| 8  | Integration Testing                  | Unit testing completed | Pending | 40           | $0   | 1/8/2025    | 1/15/2025         | 1/15/2025              | -                 | Developer |
| 9  | System Validation                    | Integration Testing | Pending | 40           | $0   | 1/15/2025   | 1/22/2025         | 1/22/2025              | -                 | Developer |
| 10 | Documentation (User)                | GUI completion      | Pending | 40           | $0   | 1/22/2025   | 1/29/2025         | 1/29/2025              | -                 | Developer |
| 11 | Documentation (Technical)           | System Validation   | Pending | 40           | $0   | 1/29/2025   | 2/05/2025         | 2/05/2025              | -                 | Developer |
| 12 | Final Presentation                   | Documentation       | Pending | 20           | $0   | 2/05/2025   | 2/07/2025         | 2/07/2025              | -                 | Developer |
| 13 | Deployment for Review                | Testing and validation | Pending | 40           | $0   | 2/07/2025   | 2/14/2025         | 2/14/2025              | -                 | Developer |

---

### Project Completion

#### Project Completion Criteria
1. Quantitative and qualitative models achieve over 80% accuracy on test datasets.  
2. GUI provides seamless functionalities for training, scheduling, and executing trades.  
3. Successful integration with Alpaca API for paper trading.  
4. Validated results through simulated trades with actionable recommendations.

---

### Assumptions and Constraints

| ID | Description                                                        | Comments                                                           | Type       | Status | Date Entered |
|----|--------------------------------------------------------------------|--------------------------------------------------------------------|------------|--------|--------------|
| 1  | API credentials for Alpaca are available and valid.               | Account required                                                   | Assumption | Open   | 1/3/2025     |
| 2  | Financial news sources provide adequate coverage of listed tickers| Using yahoo finance                                                | Assumption | Open   | 1/3/2025     |
| 3  | Sufficient computational resources are accessible for training    | Certain libraries only compatible with NVIDIA                      | Assumption | Open   | 1/3/2025     |
| 4  | API rate limits may affect data fetching and trading speed.       | Use time.sleep() in between api calls                              | Constraint | Open   | 1/3/2025     |
| 5  | Training models may be slower on non-GPU systems                  | Make a disclaimer to the user. Limited availability of GPUs on local machines may affect training speed. Users should consider cloud-based GPU solutions like Google Colab or AWS. | Constraint | Open   | 1/3/2025     |
| 6  | News sentiment analysis is limited to the quality of scraped articles | Using articles sourced from yahoo finance via the yfinance library in Python. This includes bloomberg, and motley fool articles | Constraint | Open   | 1/3/2025     |

---

### Project Controls

#### Risk Management

| Event Risk              | Risk Probability | Risk Impact | Risk Mitigation                                                                          | Contingency Plan                                  |
|-------------------------|------------------|------------|-------------------------------------------------------------------------------------------|----------------------------------------------------|
| Model overfitting       | High            | High       | Use validation and test sets; apply cross validation                                      | Retrain models with adjusted parameters           |
| API downtime            | Medium          | Medium     | Retry after exponential backoff, falling back to cached data if unavailable for >10 mins  | Use cached data                                   |
| Poor sentiment data quality | High        | High       | Scrape data from Yahoo Finance, MarketWatch, and Bloomberg; introduce anomaly detection   | Adjust weight of qualitative model                |

---

#### Change Control Log

| ID | Change Description                               | Priority | Originator         | Date Entered | Date Assigned | Evaluator          | Status   | Date of Decision | Included in Rev.# |
|----|--------------------------------------------------|----------|--------------------|-------------:|--------------:|--------------------|----------|------------------|-------------------|
| 1  | Addition of Alpaca API paper trading support     | High     | Nicholas Facciola  | 1/3/2025     | 12/2/2024     | Nicholas Facciola  | Approved | 1/3/2025         | 1.1               |
| 2  | Modify GUI to include advanced performance analytics | Low  | Stakeholders       | 1/3/2025     | 12/2/2024     | Nicholas Facciola  | Approved | 1/3/2025         | 1.1               |
| 3  | Increase testing dataset size for quantitative models | Medium | Nicholas Facciola | 1/3/2025     | 12/2/2024     | Nicholas Facciola  | Approved | 1/3/2025         | 1.1               |

---

### Roles and Responsibilities

| Name              | Team       | Project Role   | Responsibility                                            |
|-------------------|------------|---------------|----------------------------------------------------------|
| Nicholas Facciola | Developer  | Lead Developer | Oversee design, coding, testing, and documentation       |

---

### Project Schedule

- **Week of 10/24/2024 to 10/31/2024:**
  - Design Quantitative Model (Task 1)

- **Week of 10/31/2024 to 11/14/2024:**
  - Implement Quantitative Model (Task 2)

- **Week of 11/14/2024 to 11/21/2024:**
  - Design Qualitative Model (Task 3)

- **Week of 11/21/2024 to 11/28/2024:**
  - Implement Qualitative Model (Task 4)

- **Week of 11/28/2024 to 12/12/2024:**
  - Develop GUI (Task 5)

- **Week of 12/12/2024 to 12/18/2024:**
  - Integrate Models with Alpaca API (Task 6)

- **Week of 01/02/2025 to 01/08/2025:**
  - Unit Testing (Task 7)

- **Week of 01/08/2025 to 01/15/2025:**
  - Integration Testing (Task 8)

- **Week of 01/15/2025 to 01/22/2025:**
  - System Validation (Task 9)

- **Week of 01/22/2025 to 01/29/2025:**
  - Documentation (User Manual) (Task 10)

- **Week of 01/29/2025 to 02/05/2025:**
  - Documentation (Technical) (Task 11)

- **Week of 02/05/2025 to 02/07/2025:**
  - Final Presentation (Task 12)

- **Week of 02/07/2025 to 02/14/2025:**
  - Deployment for Review (Paper Trading) (Task 13)

---

### Issue Log

| ID | Issue Description                  | Project Impact | Action Plan/Resolution        | Owner            | Importance | Date Entered | Date to Review | Date Resolved |
|----|------------------------------------|---------------|--------------------------------|------------------|------------|-------------:|---------------:|--------------:|
| 1  | API rate limits causing delays     | Medium        | Implement caching and retries  | Nicholas Facciola | Medium     | 1/3/2025     | -             | -            |
| 2  | GPU unavailability for training    | High          | Use cloud based GPU services   | Nicholas Facciola | High       | 1/3/2025     | -             | -            |

---

### Requirements Analysis

#### Use Cases
Traders who use this bot have six primary use cases to consider:

1. **Train Models:**  
   - Initiate quantitative model training to predict stock price trends using technical indicators.  
   - Initiate qualitative model training to assess sentiment using financial news articles.

2. **Schedule Tasks:**  
   - Set up automated schedules for model training, sentiment analysis, and decision generation.

3. **View Buy/Sell Decisions:**  
   - Access the bot's buy/sell/hold recommendations along with decision scores.

4. **Execute Trades:**  
   - Automatically place trades based on the system's recommendations via the Alpaca API.

5. **Analyze Portfolio Performance:**  
   - View performance analytics such as ROI trends, trade success rates, and portfolio volatility.

6. **Manage Tickers:**  
   - Add, edit, or remove stock tickers in the system’s watchlist (tickers.txt file).

7. **Set API credentials:**  
   - Enter and securely store API keys for Alpaca trading.

8. **Trade Analysis:**  
   - Export trade history and decisions to CSV for external analysis.

9. **View Logs:**  
   - Check system logs, including error messages and trade execution summaries, for monitoring and debugging.

![image](https://github.com/user-attachments/assets/b9c49410-9c07-4cdc-8ff4-89892cecc3e1)

---

### System Design

The Quant/Qual Trading Bot system design outlines the end-to-end workflow, integrating data collection, model training, decision-making, and trade execution in a seamless and automated process. Users begin by setting up stock tickers and API credentials, after which the system preprocesses historical stock data into features such as RSI, MACD, and OBV. Financial news is cleaned and classified into sentiment scores. These inputs are combined using weighted scores for actionable trade decisions. These inputs are processed through quantitative and qualitative machine learning models to generate actionable trading recommendations, which users can review and optionally modify before executing trades via the Alpaca API. The system also includes performance monitoring and an automated scheduler to handle recurring tasks such as data fetching, training, and decision generation, ensuring efficiency and reliability. The scheduler automates task execution at pre-defined intervals (e.g., daily sentiment analysis at 6 AM and weekly model training on Saturdays). Users can modify these times through the GUI. The design is modular and scalable, enabling robust operation and future enhancements.

![image](https://github.com/user-attachments/assets/d1b8029c-381b-4fa6-b247-276f87b22c33)

---

### Technical Requirements

Below is a list of technical requirements that this project will fulfill:

#### System Requirements

1. **Data Collection**
   - Retrieve historical stock data using the Yahoo Finance API.
   - Scrape financial news articles for sentiment analysis with appropriate NLP libraries.

2. **Quantitative Model Training**
   - Train models on stock data using machine learning algorithms (e.g., XGBoost, Random Forest) to predict next-day returns.
   - Implement features such as RSI, MACD, OBV, and lagged returns.

3. **Qualitative Model Training**
   - Analyze sentiment from financial news using transformer-based models.
   - Summarize large text inputs and clean data to remove filler text.

4. **Decision Integration**
   - Combine predictions from the quantitative model and sentiment scores from the qualitative model using a weighted formula to generate buy/sell/hold decisions.

5. **Trade Execution**
   - Execute trades via the Alpaca API with secure storage and encryption of API credentials.

6. **User Interface**
   - Provide a GUI using PyQt5 for functionalities such as manual training, scheduling, viewing recommendations, executing trades, and analyzing performance.

7. **Automated Scheduling**
   - Implement a scheduler to automate tasks like data fetching, model training, and decision generation using APScheduler.

8. **Error Logging**
   - Maintain detailed logs for error tracking, trade execution, and scheduler activity.

9. **Performance Monitoring**
   - Generate reports and visualizations of portfolio performance, including ROI and volatility.

10. **Security**
    - Encrypt sensitive data (e.g., API credentials) using secure encryption techniques such as Fernet.

#### Software Requirements
- **Programming Language:** Python 3.9 or later (core programming language for the bot).
- **Libraries/Dependencies:**
  - Machine Learning: TensorFlow, Scikit-learn, XGBoost
  - NLP: Hugging Face Transformers
  - API and Data Handling: yfinance, requests
  - GUI: PyQt5
  - Scheduler: APScheduler
  - Visualization: Matplotlib, Pandas
  - Security: Cryptography library
- **API Requirements:**
  - Yahoo Finance API for historical stock data retrieval.
  - Alpaca API for executing paper trades.
- **Operating System:** Supported on Linux (Ubuntu) and Windows 10/11.
- **Storage:** Local storage for data files (all_stock_data.csv, sentiment_scores.csv) and log files.

#### Hardware Requirements
- **Minimum Requirements:**
  - Processor: Intel i5 or equivalent
  - RAM: 8GB
  - Storage: 10GB free
- **Recommended Requirements:**
  - Processor: Intel i7 or AMD Ryzen 7
  - RAM: 16GB
  - GPU: NVIDIA GPU with CUDA support (e.g., RTX 3060 or better)

#### System Logical Model
The logical design of the Quant/Qual Trading Bot describes the flow of information through its core components, focusing on how data is sourced, processed, and utilized to generate trading decisions and monitor performance. The system retrieves real-time and historical market data, which is cleaned, validated, and transformed into engineered features through a preprocessing module. This data is then analyzed by machine learning models for quantitative predictions (e.g., stock returns) and qualitative sentiment scoring. The trading strategy engine integrates these outputs to determine actions—buy, sell, or hold—based on decision scores. The bot executes trades through the Alpaca API, logs all actions, and provides performance monitoring, which tracks portfolio metrics and identifies risks. Users interact with the system through a graphical interface, allowing them to review decisions, configure settings, and analyze performance, ensuring a seamless and efficient trading experience.

![image](https://github.com/user-attachments/assets/a52c57c7-3bc0-4d4b-91b4-f637f12faab9)

---

### Reports

This application has the option to generate one report:

- **Performance Report**  
  - **Description:** Summarizes the bot's performance by analyzing executed trades and comparing portfolio performance against benchmarks (e.g., S&P 500).  
  - **Details Included:**
    - Total portfolio value and returns over time
    - Comparison of portfolio returns to benchmark indices
    - Asset allocation (percentage by stock)
  - Generated in the GUI and exported as a PDF if requested.

---

### Screen Definitions and Layouts

Below is a screenshot and description of each screen in the trading bot dashboard app:

#### Welcome Screen
- Entry point to the Quant/Qual Trading Bot dashboard.
- Users can:
  - Visit the GitHub Wiki to understand how to use the bot.
  - Sign up for an Alpaca API account by clicking the "Visit Alpaca" button.
  - View the current application version at the bottom of the screen.

#### Manual Training Screen
- Allows users to manually train the bot's machine learning models.
- Users can:
  - Train the Quantitative Model to predict stock movements using historical data.
  - Train the Qualitative Model to analyze sentiment from financial news.
  - View the training progress or readiness of the system via a status indicator.

#### Scheduled Training Screen
- Provides options to automate tasks by scheduling them.
- Users can:
  - Start the scheduler to automate repetitive tasks like training, data fetching, and decision generation.
  - Stop the scheduler to pause all automated activities.
  - View a status message indicating scheduler activity.

#### Update Buy/Sell Decisions Screen
- Allows users to generate updated buy, sell, or hold decisions based on the latest market data and model predictions.
- Users can:
  - Click the "Update Decisions" button to process new data and generate fresh recommendations.
  - View the status of the decision update process (e.g., Ready or In Progress).

#### View Decisions Screen
- Displays a table of the latest buy/sell/hold decisions made by the bot.
- Includes:
  - Ticker symbols
  - Predicted return, sentiment score, and combined decision score
  - Final recommended action (Buy, Sell, or Hold)

#### Execute Trades Screen
- Enables users to execute trades based on the generated decisions.
- Users can:
  - Click the "Execute Trades" button to place buy or sell orders through the Alpaca API.
  - View a status indicator confirming whether the system is ready or actively executing trades.

#### Performance Graph Screen
- Provides a graphical representation of the bot’s portfolio performance over time.
- Users can:
  - Analyze ROI, success rates, and other metrics.
  - Refresh the graph to display the latest data.

#### Reports Screen
- Allows users to generate and download a detailed performance report.
- Users can:
  - Click the "Download Report" button to get a comprehensive summary of the bot’s performance, including trade outcomes, decision accuracy, and portfolio trends.

#### Settings Screen
- Used to configure Alpaca API credentials.
- Users can:
  - Enter their Alpaca API Key and Secret.
  - Save the credentials securely.
  - View a status message indicating the system’s readiness to accept credentials.

---

### Security

Due to the sensitive nature of financial data and trading operations, the AI-Driven Algorithmic Trading Bot system has significant security requirements. Here's a summary:

| Security Aspect     | Description                                            | Mitigation Strategy                                    |
|---------------------|--------------------------------------------------------|--------------------------------------------------------|
| Data Encryption     | Protect sensitive market data and trading algorithms   | Implement SSL/TLS for data encryption                 |
| Network Security    | Prevent unauthorized network access                    | Firewall implementation, intrusion detection systems   |
| Data Integrity      | Ensure accuracy and consistency of trading data        | Regular data backups, integrity checks                |
| Compliance          | Adhere to financial regulations                        | Implement compliance management tools                 |
| Incident Response   | Handle security breaches effectively                   | Maintain an incident response plan                    |

#### Statement of Security Issues
1. **Data Encryption:** Protects sensitive financial data and proprietary trading algorithms.  
2. **Network Security:** Relies on real-time data and automatic trade execution, requiring strong protection against network-based attacks.  
3. **Data Integrity:** Essential for ensuring reliable market data and trading records.  
4. **Compliance:** Must comply with relevant financial regulations and remain adaptable to changes.  
5. **Incident Response:** High-impact nature of potential breaches requires a robust plan for quick mitigation.

---
