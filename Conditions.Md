## Section 1: Data Analysis 
    ● Data source description 
    ● Time period used (minimum 2015–2024) 
    ● Gold and Silver price series plots 
    ● Returns distribution analysis 
    ● Rolling correlation analysis 
    ● Missing data and outlier checks 

## Section 2: Statistical Foundation 
    ## Cointegration Analysis 
        ● Engle Granger or Johansen test 
        ● Test statistics and p values 
        ● Interpretation of results 
    ## Stationarity Tests 
        ● Augmented Dickey Fuller test on spread 
        ● P value and interpretation 
        ● Spread visualization 
    ## Spread Construction 
        ● Hedge ratio method used (OLS, rolling OLS, Kalman filter, etc.) 
        ● Justification for method selection 
        ● Hedge ratio evolution chart 
    ## Mean Reversion Properties 
        ● Half life calculation 
        ● Interpretation for trading frequency 

## Section 3: Strategy Logic
    ● Entry conditions 
    ● Exit logic 
    ● Position sizing methodology 
    ● Risk controls and stop logic 
    ● Transaction cost assumptions 
    ● Statistical reasoning behind all rules 
    Every rule must be justified quantitatively.

## Section 4: Backtest Results
    Performance Metrics 
        Total Return  : **
        Annualized Return  : **
        Sharpe Ratio  : **
        Sortino Ratio  : **
        Calmar Ratio  : **
        Maximum Drawdown  : **
        Win Rate  : **
        Profit Factor  : **
        Total Trades  : **
        Average Trade Duration  : **
        Largest Win and Loss : **
        
    Required Visuals 
        ● Equity curve 
        ● Drawdown curve 
        ● Monthly returns heatmap 
        ● Trade return distribution 
        ● MAE and MFE analysis

## Section 5: Validation and Robustness 
    Walk Forward Analysis 
        ● 70 percent in sample 
        ● 30 percent out of sample 
        ● Metric comparison
        Out of sample Sharpe must be at least 80 percent of in sample.
    
    Monte Carlo Simulation 
        ● Minimum 1000 simulations 
        ● Return distribution 
        ● 5th, 50th, 95th percentile outcomes
        ● Probability of drawdown exceeding 20 percent
    
    Parameter Sensitivity 
        ● Test key parameters plus or minus 20 percent 
        ● Performance heatmaps 
        ● Identification of fragile parameters

    Regime Analysis 
        ● Define at least two market regimes 
        ● Performance by regime 
        ● Clear failure conditions 

## Section 6: Risk Assessment
    ● What could structurally break this strategy 
    ● Correlation breakdown risk 
    ● Liquidity and execution risks 
    ● Transaction cost sensitivity 
    ● Explicit stop trading conditions 
    ● Limitations and assumptions 

    All conditions must be met. 
        ● Sharpe Ratio ≥ 1.3 
        ● Maximum Drawdown ≤ 15 percent 
        ● Calmar Ratio ≥ 0.8 
        ● Minimum 50 trades 
        ● Win rate ≥ 50 percent 
        ● No trade contributing more than 25 percent of total profits
        ● Out of sample Sharpe ≥ 80 percent of in sample 
        ● Cointegration p value < 0.05 
        ● Spread stationarity p value < 0.05 