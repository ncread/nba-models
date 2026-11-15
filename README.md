<h1 style="color:blue; text-align:center">NBA MVP Prediction Modeling</h1>

[![Run fetch_mvp.py](https://github.com/ncread/nba-models/actions/workflows/fetch_mvp.yaml/badge.svg?branch=main)](https://github.com/ncread/nba-models/actions/workflows/fetch_mvp.yaml)
[![Run fetch_weekly.py](https://github.com/ncread/nba-models/actions/workflows/fetch_weekly.yaml/badge.svg?branch=main)](https://github.com/ncread/nba-models/actions/workflows/fetch_weekly.yaml)
<!-- <div style="display:flex; justify-content:center; align-items:center">
    <img style="text-align:center" src="https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExcWhibzNzNzkzOTNpMjRrN3hkdTdpaDdmcXVyZGYxaHk5ZnZlM255dSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/kGuwoQZRC2eTeYgtN2/giphy.gif" alt="Scotty Waving">
</div>
<br> -->

## Overview
<div style="display:flex">
    <img src="https://media3.giphy.com/media/v1.    Y2lkPTc5MGI3NjExM2o2NjM1b3ZpYTNqeXU3dDB1ZzNwMjB6Z2EyenJjZWhhanJ0b2FyaiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/Ph7nbx5SKE6bwnc3fj/giphy.gif" alt="DRose dunking on Dragic">
    <p style="margin-left:10px; font-size:16px">Throughout each NBA season the MVP standings are a popular topic, especially since journalists and broadcasters vote on the award and can contribute to public discourse. Just as professional basketball is a game of runs, so too is the MVP race. In late November when the season-ending award conversation starts to heat up for the diehards, only roughly six weeks of games have been played, making the progression of MVP predictions throughout the remainder of the season so compelling to follow. <br><br> The following project leverages machine learning techniques to generate NBA MVP predictions trained on historical data sourced from Basketball Reference and the NBA official website. Specifically, the MVP voter share for each player is being predicted, thus this is a regression model. Data for the current season is acquired weekly (early Monday AM) and fed into models trained on MVP results from 1997 through the most recently completed season. <br><br> Model predictions can be found <a href="https://noahcread.com/nba-models/">here</a>, displaying the week-to-week fluctuations in the predicted standings.</p>
</div>


## Project Structure
A few python scripts are run at varying frequencies in-season to extract updated data. Other python files are involved in the model training process during the offseason. Data that is transformed and ready for inference aptly lives in the inference/ folder, and corresponding predictions once again aptly live in the predictions/ folder. Predictions.json contains the weekly information (with predictions) that is ultimately served to the web application. 
```bash
nba-models/
├── code
│   ├── feature_selection.ipynb
│   ├── fetch_historical.py
│   ├── fetch_mvp.py
│   ├── fetch_weekly.py
│   ├── helpers.py
│   ├── predict.py
│   ├── production_train.py
│   ├── providers.py
│   ├── test.py
│   ├── train.py
│   ├── transform.py
│   └── tune.py
├── data
│   ├── inference
│   │   └── 2027
│   │       └── 2026-11-09.parquet
│   ├── predictions
│   │   ├── df
│   │   │   └── 2026-11-09.parquet
│   │   └── predictions.json
│   ├── predictions_df.csv
│   ├── raw
│   │   ├── 1997
│   │   │   └── ...
│   │   └── 2027
│   │       └── weekly
│   │           └── 2026-11-09
│   │               ├── adv_team_stats.csv
│   │               ├── pie.csv
│   │               ├── plyr_advanced.csv
│   │               └── plyr_per_game.csv
│   └── train
│       ├── 1997.parquet
│       ├── ...
│       └── 2026.parquet
├── index.html
├── model
│   ├── best_params_2026.json
│   ├── best_params_latest.json
│   ├── xgb_prod_2026.pkl
│   ├── xgb_prod_latest.pkl
│   └── xgb_test_2026.pkl
├── notes.txt
├── pyproject.toml
├── README.md
├── seasons.json
├── style.css
└── uv.lock
```

## Feature Origin & Engineering
Initial set of features are grabbed from either [Basketball Reference](https://www.basketball-reference.com/) or [the official NBA website](https://www.nba.com/):


| Origin | Features |  
|-----------|---------|
| BBall Ref | pts, ast, trb, stocks (stl+blk), eFG%, MP, PER, TS%, USG%, WS, BPM, VORP, Team Win % |
| NBA.com | PIE (player impact estimate) |

Prior to modeling, correlations between features were analyzed and decisions were made to ensure that highly correlated variables were not both included.
<br>
Typically for tree-based algorithms, the benefit to scaling the data lies in lower computational costs rather than ensuring features are on the same scale. This project is computationally non-intensive so there is no cost to worry about; however, in this case where the data is "grouped" by season, standardization using intra-season z-scores is a worthwhile transformation. Z-score standardization essentially corrects for dynamic feature distributions, which for our purposes reduces the impact of the significant temporal shifts in offensive production that the NBA has seen over the last decade plus. This project initially was going to include data from seasons dating all the way back to 1975, but due to data scarcity the 1996-97 season was chosen as the first season. Even with the adjusted training data start, there are significant increases in stats over the last 30 years so intra-season standardization is beneficial.


## Modeling
For now, just one model (xgboost) was utilized for the predictions, though down the road the goal is to try out a variety of models, compare the results and deploy the best.
