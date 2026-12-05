# Data-Analysis-TELECOM

This project analyzes customer usage and billing data for a prepaid telecom operator to evaluate revenue across its Surf and Ultimate plans. Monthly calls, text, and internet consumption per user, the analysis identifies whether average revenue differs significantly between plans or between users in the New York–New Jersey metro area.

# 📱 Megaline Telecom Plans Analysis (Surf vs. Ultimate)

> Statistical and revenue analysis of 500 users across Surf and Ultimate plans to evaluate usage patterns, overage billing, and plan optimization opportunities.

---

## 📄 Table of Contents

### Technical
- [Introduction](#-introduction)
- [Objective](#-objective)
- [Dataset](#-dataset)
- [Technologies](#-technologies)
- [Methodology](#-methodology)
- [Results](#-results)
- [How to Run](#-how-to-run)

### Business
- [Business Context](#-business-context)
- [Business Problem](#-business-problem)
- [Business Questions](#-business-questions)
- [Key Insights](#-key-insights)
- [Recommendations](#-recommendations)

---

## 🧭 TECHNICAL SECTION

### 📌 Introduction
Analysis of monthly user behavior across calls, SMS messages, and mobile data for Megaline's Surf and Ultimate plans.

### 🎯 Objective
Evaluate monthly consumption distributions, overage revenue impact, regional differences (NY-NJ vs. other regions), and statistical significance between plans.

### 📁 Dataset

| Attribute | Detail |
| :--- | :--- |
| ***Source tables*** | `users`, `calls`, `messages`, `internet`, `plans` |
| ***Sample size*** | 500 users |
| ***Master table*** | `bill_month_user_complete` |
| ***Key metrics*** | Monthly minutes, SMS, GB rounded up, monthly revenue |

### ⚙️ Technologies
- ***Language:*** Python
- ***Libraries:*** Pandas, NumPy, SciPy, Matplotlib, Seaborn
- ***Environment:*** Jupyter Notebook

### 📐 Methodology
1. ***Data Consolidation & Cleaning:*** Merged the five source tables into `bill_month_user_complete` using a left `.merge()` and imputed missing monthly activity with `0`.
2. ***Billing Logic & Feature Engineering:*** Used `np.ceil()` to match billing rounding rules and modular `.apply()` functions to calculate overages per service.
3. ***Statistical & Inferential Testing:*** Evaluated mean, median, variance, and standard deviation, and ran Welch's t-test (`equal_var=False`) alongside direct mean inspection where variance was zero.

### 📊 Results
- **SMS:** Low baseline usage (medians under 30 messages); ~20% of Surf users exceed the 50-SMS limit, while Ultimate's 1,000-SMS cap is largely unused.
- **Data:** Identical median consumption of **42.0 GB** across both plans, exceeding both the 15 GB (Surf) and 30 GB (Ultimate) allowances.
- **Revenue & Calls:** Surf averages **$282.11** (vs. **$166.62** on Ultimate) with higher volatility, while 100% of Ultimate users stay within the 3,000-minute cap ($70.00 fixed).

### 🚀 How to Run
```bash
git clone [https://github.com/sotowen/Data-Analysis-TELECOM.git](https://github.com/sotowen/Data-Analysis-TELECOM.git)
cd Data-Analysis-TELECOM
jupyter notebook
```

## 💼 BUSINESS SECTION

### 🏢 Business Context
Megaline offers two prepaid plans (**Surf** at **$20/month** and **Ultimate** at **$70/month**) and needs to evaluate how users consume voice, SMS, and mobile data across billing cycles to understand revenue drivers and plan profitability.

### ❗ Business Problem
Data overages heavily shape user bills and plan margins, while wide bill volatility on the Surf plan can create friction and churn risk among heavy data users.

### 👥 Stakeholders
| Stakeholder | Interest / What they need from this analysis |
| :--- | :--- |
| ***Finance & Revenue Team*** | Visibility into base vs. overage revenue and billing stability across plans |
| ***Product & Pricing Team*** | Insights on allowance caps (minutes, SMS, GB) and potential tier adjustments |
| ***Customer Retention & Growth*** | Identification of heavy-spending Surf users who may benefit from plan migration |

### ❓ Business Questions
- How do monthly call minutes, SMS messages, and mobile data consumption differ between Surf and Ultimate?
- Which plan generates higher and more predictable monthly revenue?
- Does user behavior in NY-NJ differ significantly from other regions?
- Where are allowances underutilized or saturated across both plans?

### 🔍 Interpretation of Results
- **Data drives usage and bills:** Typical usage reaches a median of **42.0 GB** on both plans, exceeding Surf's **15 GB** limit and Ultimate's **30 GB** limit.
- **Revenue asymmetry:** Surf averages **$282.11** per month (69% higher than Ultimate's **$166.62**), driven by overage charges rather than the $20 base fee.
- **Voice stability on Ultimate:** 100% of Ultimate users stay within the 3,000-minute cap, resulting in a constant **$70.00** call/plan baseline with zero variance in that component.
- **Geographic consistency:** NY-NJ usage aligns closely with other regions, indicating uniform national demand rather than regional disparities.

### 💡 Key Insights
- ***Surf as an Overage Revenue Engine:*** A typical **42 GB** consumption turns a **$20** entry plan into an average bill of **$282.11**, showing heavy reliance on data overages.
- ***Higher Volatility vs. Predictability:*** Surf shows much wider revenue dispersion (std. dev. **$163.23**, variance **26,647**) compared to Ultimate (variance **7,624**), creating unpredictable bills up to **~$400** in high-usage months.
- ***Underutilized Caps on Ultimate:*** Both the 3,000-minute cap and 1,000-SMS allowance leave wide unused headroom, whereas ~20% of Surf users exceed the 50-SMS limit.
- ***Consistent National Demand:*** NY-NJ behavior matches the rest of the country, removing the need for region-specific plan structures.

### ✅ Recommendations
1. ***Reassess Surf Data Allowances:*** Consider raising Surf's included data cap (for example, to **20–25 GB**) to reduce bill shock and protect retention among frequent overage payers.
2. ***Targeted Migration to Ultimate:*** Proactively offer Ultimate to Surf users who consistently spend above **$150/month** so they can move into a more predictable billing structure.
3. ***Optimize Unused Allowances:*** Review high-ceiling limits such as Ultimate's 3,000-minute and 1,000-SMS caps when designing future plan tiers.

### 📈 Expected Impact
- ***Lower Churn Risk:*** More balanced data limits and proactive upgrades for high spenders can reduce dissatisfaction from steep surprise bills on Surf.
- ***Steadier Customer Experience:*** Moving heavy Surf spenders toward Ultimate helps align high monthly bills with clearer plan value while preserving revenue.
