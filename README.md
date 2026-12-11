# Stock Market Volatility Predictions Under Changing Market Conditions

## By: Nicholas Li (NetID: nl544)

There are 5 files submitted for this project:

- volatility_forecasting.ipynb
- spy_data.csv
- spy_data_orig_features.csv
- README.md
- Final Report

`spy_data.csv` contains the dataset with my engineered features, while `spy_data_orig_features.csv` contains only the data collected using `yfinance`. `spy_data.csv` isn't used, since my code creates the features and appends them to a dataframe, but I've included it just in case.

I've uploaded all the relevant files to CodeBench, but just in case, the repository link is: https://github.com/nickly5/market-volatility-forecasting

#### Running the Project:

First, make sure `spy_data_orig_features.csv` is in the same directory as `volatility_forecasting.ipynb`.

If, for some reason, the local csv doesn't run, you can uncomment the 2 cells directly under the 'Obtaining Dataset' markdown cell, and make sure to uncomment and run the `pip install yfinance` and `import yfinance` cells.

You can run the project by just running all the cells in `volatility_forecasting.ipynb`. I also made sure to use a set seed to make sure my results are reproducible.

The environment I worked in used Python `3.14.0`, while CodeBench uses Python `3.12.3`. Therefore, the packages I use also have different versions in CodeBench. I've made sure that using the **Python 3** kernel in CodeBench leads to the same results, so graders can simply run the notebook with the **Python 3** kernel.
