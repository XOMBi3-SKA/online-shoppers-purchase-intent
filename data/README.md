# Data

`online_shoppers_intention.csv` holds 12,330 visits to one unnamed online shop, with 18 columns.

**Source:** Sakar, C. and Kastro, Y. (2018). *Online Shoppers Purchasing Intention Dataset*. UCI Machine Learning Repository. https://doi.org/10.24432/C5F88Q

**Licence:** Creative Commons Attribution 4.0 (CC BY 4.0). I downloaded the copy on [Kaggle](https://www.kaggle.com/datasets/imakash3011/online-shoppers-purchasing-intention-dataset). The file here is unchanged. All cleaning happens in the notebook.

| Column | Meaning |
|---|---|
| Administrative, Informational, ProductRelated | How many account, information and product pages the visitor opened |
| The three `_Duration` columns | Seconds spent on each of those page types |
| BounceRates | Share of people who landed on these pages and left straight away |
| ExitRates | Share of page views that were the last page of a visit |
| PageValues | Google Analytics page value: the average value of the pages visited before a purchase |
| SpecialDay | How close the visit was to a gift day such as Mother's Day (0 is none, 1 is the peak) |
| Month, Weekend | When the visit happened |
| VisitorType | New, returning or other |
| OperatingSystems, Browser, Region, TrafficType | Number codes with no key, so I left them out of the models |
| Revenue | The target: did the visit end in a purchase? |
