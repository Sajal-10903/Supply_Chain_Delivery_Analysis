# 🚚 Supply Chain Delivery Analysis

**Measuring shipping time and delivery delays** across shipping modes in a supply-chain orders dataset, including how data-quality problems affect the result.

![Python](https://img.shields.io/badge/Python-pandas-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Data Quality](https://img.shields.io/badge/⚠️-Data%20quality%20issues%20found-critical)

**Jump to:** [Approach](#-approach) · [Findings](#-findings) · [Data-quality issues](#-data-quality-issues) · [Run it](#-run-it)

---

## 🔍 Approach

```mermaid
flowchart LR
    A["Orders<br/>15,549 rows"] --> B["Parse dates<br/>order_date, shipping_date"]
    B --> C["shipping_days =<br/>shipping_date − order_date"]
    C --> D["Filter to −30..60 days<br/>8,565 rows kept"]
    D --> E["delayed = shipping_days > 1"]
    E --> F["Delay rate overall<br/>and by shipping mode"]
```

- **Delay definition:** an order is `delayed` if it shipped more than 1 day after it was ordered.
- **Comparison:** delay rate by shipping mode (First Class, Same Day, Second Class, Standard Class).

---

## 📊 Findings

**After filtering, 66.9% of orders count as delayed (> 1 day).**

| Shipping mode | Delayed orders |
|---|---|
| Second Class | **68.9%** |
| First Class | 67.7% |
| Standard Class | 67.1% |
| Same Day | 57.2% |

> 💡 Delay rates are similar across most modes, and even "Same Day" orders exceed the 1-day threshold more than half the time.

---

## 🚨 Data-quality issues

**These matter more than the percentages above.**

| Issue | Detail |
|---|---|
| ⛔ Impossible durations | Before filtering, `shipping_days` ranged from **−1,429 to +1,430 days**. Negative values mean the shipping date is before the order date. |
| ✂️ Heavy filtering | Keeping only −30 to +60 days removed **~45% of the rows** (15,549 → 8,565). Even after the filter, the range still starts at −30 — negative durations remain. |
| 📏 Arbitrary threshold | "Delayed = more than 1 day" is a simplifying assumption, not a promised delivery date. |
| 🤨 Suspicious patterns | Same Day orders being delayed 57% of the time points to unreliable date fields in the source data. |

> Because of this, the delay rates are best read as a demonstration of the method, **not** as reliable logistics conclusions.

<details>
<summary><b>💡 What I would do next</b></summary>

- Investigate why shipping dates precede order dates and drop or correct those rows explicitly, rather than clipping by range.
- Compare against scheduled shipping days if that field exists in the dataset, so "late" means late against a promise.
- Add the region-wise breakdown (the dataset includes region columns), which is not in the notebook yet.

</details>

---

## 🚀 Run it

```bash
git clone https://github.com/Sajal-10903/Supply_Chain_Delivery_Analysis.git
cd Supply_Chain_Delivery_Analysis
pip install -r requirements.txt
jupyter notebook Supply_Chain_Delivery_Analysis.ipynb
```

> 📁 The dataset is not included in the repository. The notebook reads it from `data/delivery_data.csv` (a supply-chain/logistics orders dataset from Kaggle with columns such as `order_date`, `shipping_date`, `shipping_mode`, `order_region`) — create a `data/` folder and place the file there.

---

**Author:** [Sajal Raj](https://github.com/Sajal-10903) · [Portfolio](https://sajalraj-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/sajal-raj-456b31252/)
