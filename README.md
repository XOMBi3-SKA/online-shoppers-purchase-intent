# Which online shoppers will buy?

Most people who visit an online shop leave without buying. I used 12,205 visits to one shop to find out which visits end in a purchase, and what a marketing team could do about it.

Built by **Shahriar Kabir Adib**, Master of Business Informatics, Yoobee Colleges, Auckland.

![Buy rate for visits that did and did not reach a page with a value](charts/04_buy_rate_by_page_value.png)

## Headline numbers

| Visits | Visits that bought | Buy rate after reaching a valued page | Buy rate without one | Buyers found in the top 20% of visits |
|---|---|---|---|---|
| 12,205 | 15.6% | 56.3% | 3.9% | 77.0% |

A valued page is one where Google Analytics recorded a page value above zero.

## The question

A shop pays for ads and discounts to bring people in, yet only about one visit in six ends in a sale. A discount for everyone wastes money on people who would have paid full price. So which visits are worth a nudge?

## What I did

![Analysis workflow](diagrams/analysis_workflow.png)

1. **Cleaned the data.** I removed 125 duplicate rows and fixed the month labels, because June was spelled in full and the other months were not. January and April are missing from the data.
2. **Compared buy rates** by page value, visitor type, month, weekend and special days.
3. **Trained three models** on 80% of the visits: logistic regression, a decision tree three questions deep, and a random forest. I kept the other 20% (2,441 visits) for testing.
4. **Grouped the visits** with KMeans to see what kinds of browsing there are.
5. **Tested a targeting rule:** if the shop could only reach one visit in five, how many buyers would it find?

## What I found

**Page value matters most.** Visits that reached a valued page bought 56.3% of the time. The rest bought 3.9% of the time. Page value was also the strongest input in the random forest by a long way.

**New visitors buy more often than returning ones,** 24.9% against 14.1%.

**The busiest month is not the best month.** May had the most visits (3,329). November had the best buy rate, at 25.5%.

| | |
|---|---|
| ![Buy rate by month](charts/02_buy_rate_by_month.png) | ![Buy rate by visitor type](charts/03_buy_rate_by_visitor_type.png) |
| ![Correlation with buying](charts/05_correlation.png) | ![Random forest feature importance](charts/06_feature_importance.png) |

### The three models came out close

| Model | Accuracy | Precision | Recall | F1 | AUC |
|---|---|---|---|---|---|
| Baseline (say nobody buys) | 0.844 | 0 | 0 | 0 | 0.5 |
| Logistic regression | 0.881 | 0.589 | 0.785 | 0.673 | 0.918 |
| Decision tree | 0.875 | 0.571 | 0.812 | 0.670 | 0.912 |
| Random forest | 0.887 | 0.612 | 0.757 | 0.677 | 0.931 |

The baseline gets 84.4% accuracy without finding a single buyer, so accuracy says little here. The forest scored highest on F1 and AUC, but only just. In the test it caught 289 of 382 buyers and raised 183 false alarms.

The decision tree comes down to one question: did the visit reach a valued page? Every branch on the yes side ends in "will buy", and every branch on the no side ends in "will not". That one question found 81.2% of the buyers, so a shop could start there before it builds anything more complex.

### Four kinds of visit

| Group | Visits | Buy rate | Typical product pages (median) | Reached a valued page |
|---|---|---|---|---|
| Ready buyers | 1,829 | 64.6% | 28 | 100% |
| Engaged browsers | 2,367 | 19.9% | 55 | 36.0% |
| Quick browsers | 7,170 | 3.5% | 13 | 0.7% |
| Bouncers | 839 | 0.6% | 1 | 0% |

![Interactive chart of buy rate by customer group](screenshots/interactive_buy_rate_by_group.png)

## What I would tell the shop

1. **Start with the simple rule.** Offer help or a small incentive once a visit reaches a valued page.
2. **Then try the model.** The forest's top 20% of test visits bought at 60.2% and held 77.0% of all buyers.
3. **Help the engaged browsers decide.** They look at the most product pages but only 36% reach a valued one. I would try delivery details or comparison tables before discounts.
4. **Plan around the months that convert,** not the months with the most traffic.
5. **Run an A/B test first,** and tell visitors what is being tracked.

## Limits

- **Page value is close to the answer.** Google Analytics works it out from the pages people saw before past purchases, so it partly reflects buying itself. It is no use before a visit starts.
- **These are links, not causes.** Pushing people onto valued pages may not make them buy.
- **It is one shop, with two months missing,** and the data is several years old. A New Zealand shop would need to retrain on its own visits.
- **I did not tune the models.** I set them up simply so the results are easy to explain.

## Run it yourself

```bash
pip install -r requirements.txt
jupyter notebook online_shoppers_analysis.ipynb
```

I ran the notebook in Google Colab, and the saved outputs are from that run. Keep the scikit-learn version in `requirements.txt` if you want the same random forest numbers. Newer versions build the forest slightly differently: on 1.10.0 its F1 is 0.664 instead of 0.677, which puts it just behind the other two models.

The last two charts in the notebook are interactive and do not show on GitHub. Open the notebook in Colab or Jupyter to hover over them.

## What is in here

| Path | What it is |
|---|---|
| `online_shoppers_analysis.ipynb` | The full analysis with outputs |
| `data/` | The dataset, its source and a column guide |
| `charts/` | The eight charts from the notebook |
| `screenshots/` | The interactive charts and table in Colab |
| `diagrams/` | The workflow diagram, as an image and an editable draw.io file |

## Tools

Python, pandas, scikit-learn, Matplotlib, Plotly, Google Colab, draw.io

## Data source

[Online Shoppers Purchasing Intention Dataset](https://doi.org/10.24432/C5F88Q) by Sakar and Kastro (2018), UCI Machine Learning Repository, used under CC BY 4.0.
