# Monthly Rainfall Prediction System (GM-RainCast)

My Final Year Project at Universiti Pertahanan Nasional Malaysia (UPNM). It is a Django web system that forecasts next month's rainfall at the Gua Musang station in Kelantan.

> The source code is private until the project has been assessed. This page describes the system and its results.

![Dashboard](dashboard.png)

## What it does

- Forecasts next month as **Dry, Normal or Wet**, with the probability of each and a rainfall range
- Shows charts of past rainfall, and past forecasts against what actually fell
- Lets users add, upload and edit monthly records
- Has login, password reset and an admin page for managing users

![Forecast page](forecast.png)

## Machine learning

- **Data:** 540 months of rainfall records (519 original, 21 filled in)
- **Features:** rainfall in previous months, 3-month totals and averages, and a monsoon indicator
- **Models compared:** Logistic Regression, Support Vector Classifier and Random Forest
- **Selected model:** Logistic Regression

The model is right 58.5% of the time across three classes, compared with about 33% for random guessing. I tested it on years it had never seen.

| Result on unseen test years | Score |
|---|---|
| Accuracy | 58.5% |
| Macro F1 | 0.574 |
| Heidke Skill Score | 0.366 (above 0 is better than chance) |

I also ran 20 experiments to improve the model. None beat the original, so I kept it.

**Tools:** Python, pandas, scikit-learn, Django, MySQL, Chart.js
