# Hotel Booking Cancellation Predictor

Predicts whether a hotel booking will be canceled, and explains why, using 119,390 real bookings from two hotels in Portugal.

**Tools:** Python, pandas, scikit-learn, SHAP, Matplotlib, Seaborn

## Results

| Model | Test accuracy |
| --- | --- |
| **Random Forest** | **81.5%** |
| Neural network (MLP) | 79.7% |
| Decision Tree | 79.7% |
| KNN | 71.9% |

Always guessing "not canceled" scores 72%. Each model was tuned with grid search and 5-fold cross-validation on a 20,000-booking sample.

## What I found

- Bookings made far ahead with no special requests are the most likely to cancel.
- Non-refundable bookings looked like they canceled 99% of the time. Most were bulk group and travel-agent bookings, and 93% were duplicate rows.
- Dropping 31,994 duplicates and three columns that gave away the answer kept the accuracy honest.

![SHAP plot of the features that matter most](shap_beeswarm.png)

## Limits

The model catches 94% of kept bookings but only 48% of cancellations, because cancellations are the smaller group. Training on more balanced data is the next step.

## Run it

Open `hotel_cancellations.ipynb` in Google Colab and run all cells.

**Data:** [Hotel Booking Demand](https://doi.org/10.1016/j.dib.2018.11.126) (Antonio et al., 2019), from [TidyTuesday](https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-02-11). Setup and confidence interval helpers come from [ds-assets](https://github.com/IndraniMandal/ds-assets).
