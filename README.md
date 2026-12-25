# E-Commerce-Conversion-Funnel-Analysis

### 📸 Dashboard Previews

#### Part 1: Concept Funnel — Ideal Customer Journey
![Concept Funnel](Funnel_Analysis1.png)

#### Part 2: Real Data Funnel — RetailRocket
![Real Data Funnel](Funnel_Analysis2.png)

---

## 📝 About This Project
...

 About This Project
 
Conversion rates aren't just percentages — they tell you where your business is losing customers and where you're doing well. I built this project in two parts to compare how we expect customers to convert, against what actually happens in the real world. Understanding the difference changes how you approach business decisions.
 
 
 
 Part 1: Concept Funnel, What We'd Expect
 
This is the healthy, steady flow every online store hopes to see. Each stage naturally narrows down, and conversion happens consistently at every step.

| Stage | Visitors | Conversion Rate |
|---|---|---|
| **Visited Website** | 10,000 | — |
| **Viewed Product** | 4,500 | 45.0% |
| **Added to Cart** | 1,200 | 26.7% |
| **Completed Purchase** | 360 | 30.0% |
| **Overall Conversion** | — | **3.6%** |

What this means for business:
A 3–4% total conversion is generally seen as a healthy benchmark. In this ideal scenario, the drop-off is predictable, some people browse and leave, but a reasonable number move forward at each stage.
 
 
 
📈 Part 2: Real Data — What Actually Happens
 
Using the RetailRocket dataset (1.01 million user events), the picture changes significantly and that's incredibly useful information.

| Stage | Events | Conversion Rate |
|---|---|---|
| **Product Views** | 1,013,165 | — |
| **Added to Cart** | 26,756 | **2.64%** |
| **Completed Purchase** | 8,654 | **32.34%** |
| **Overall Conversion** | — | **0.85%** |


 What the Numbers Tell Us Business Focus
 
 The Big Insight: Where to Focus Efforts
 
- Only 2.64% of viewers add anything to cart — this is your biggest opportunity. If you can improve this from 2.64% to even just 3.5%, that's 33% more potential customers entering your sales funnel.
​
- Once someone adds an item to cart, 32.34% do buy — that's actually a strong result. It means your pricing, product pages, and checkout are working well. Your main problem isn't closing the sale — it's getting people interested enough to take the first step.
​
- 0.85% overall conversion — this is realistic. Many businesses assume they should be at 3%+ across the board. Understanding your actual baseline stops you from chasing unrealistic targets and helps you set achievable goals:
​
- Goal 1: Improve product page engagement → raise view-to-cart from 2.64% to 3.5%
​
- Goal 2: Optimise traffic sources → bring in visitors who are more likely to buy
​
- Goal 3: Maintain that strong 32% cart-to-purchase rate
 
 Why This Matters
 
Every percentage point you improve at the top of the funnel multiplies all the way down. Going from 2.64% to 4% adding to cart doesn't just mean more people have items in their basket — it means roughly 50% more completed purchases, without changing a single thing about your checkout process.

 Dataset Source
 
The RetailRocket e-commerce dataset file is quite large (over 500MB), so I haven't included it directly in this repository. You can download the full original dataset here:
 
RetailRocket Recommender System Dataset


https://www.kaggle.com/code/shumailazubair/retailrocket-funnel-analysis/edit

 
Files used from the dataset:
 
-  events.csv, user interaction events (views, add-to-cart, transactions)
​
-  category_tree.csv  — product category information
 
All analysis, calculations, and visualisations in this project were done using the above source data.
  
 
 Tools Used
 
- Excel: dataset preparation and concept funnel build
​
- Power BI Desktop: funnel visualisation, conversion calculations, dashboard design
​
- RetailRocket Dataset (Kaggle), real-world e-commerce user behaviour data
 
 
 
 Final Thoughts
 
Numbers on a chart are one thing knowing which number to move is what creates business value. This project showed me that sometimes the most important metric isn't your final conversion rate, it's that first step from "just looking" to "genuinely interested." Everything else builds from there.
