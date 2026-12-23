# Inc. 5000 Fastest-Growing Companies | Tableau Dashboard

![Tableau Dashboard](dashboard.png)
[View Live on Tableau Public](https://public.tableau.com/app/profile/evelyn.teye/viz/Inc-5000-Fastest-Growing-Companies/Dashboard)

## Business Problem
Which US private companies are growing fastest, which industries are most profitable, and where are they located? Investors and job seekers want to see where growth is concentrated.

## Dataset
Inc. 5000 Fastest-Growing Private Companies (CFI - Tableau Fundamentals Assessment)
5,000 Companies | 3 Tables: FactTable + dimCompany + dimLocation
Period: Companies on list for 1-12 years

## Tools Used
Tableau | Tableau Public

## What I Did
- Connected to Excel in Tableau, Inner Joined FactTable to dimCompany (CompanyID) and dimLocation (LocationID), hid ID columns
- Created Calculated Fields:
    - Profit Ratio = SUM(Profit) / SUM(Revenue)
    - Revenue Per Worker = SUM(Revenue) / SUM(Workers)
    - Profit Per Worker = SUM(Profit) / SUM(Workers)
    - Number of Companies = COUNTD(Company)
    - Profitable vs Unprofitable = IF Profit > 0 THEN "Profitable" ELSE "Unprofitable" END
- Built 4 visuals + 1 floating dashboard (1300 x 800)

## Dashboard
1. **Top N Bar Chart** - Top 10 Companies by Revenue, with Top N Parameter (user can change 5 / 10 / 20) + Industry filter
2. **Scatter Plot** - Revenue vs Profit, coloured Profitable vs Unprofitable, Profit Ratio in tooltip
3. **Treemap by Industry** - Size = Revenue Per Worker, Colour = Profit Per Worker
4. **Map by State** - Number of Companies per State, Colour = Count, Tooltip = % of Total
5. **Filter Action** - Click a State on Map → filters Treemap + Scatter Plot. Clear to reset.

## Key Insights
1. **Total Revenue $215.29B, Profit $38.68B, Margin 18.0%** across 5,000 companies.
2. **1 in 4 companies are unprofitable (1,237)** despite being "fastest-growing" - growth ≠ profit.
3. **Health is biggest by Revenue ($22.02B)**, but IT Services has most companies (733).
4. **California dominates: 694 companies (13.9%)**, 2x more than Texas (404).
5. **Pacific Union Real Estate is #1 by Revenue ($5.53B)** but Prime Therapeutics has highest Profit ($1.03B).
6. **ABC Supply ($4.91B Revenue) lost -$317M** - biggest revenue with big loss, growth at a cost.

## Recommendations
1. **Investors:** Filter by Profit Ratio, not just Revenue - avoid high-revenue loss-makers like ABC Supply.
2. **Job Seekers:** Target Health + IT Services in California / Texas - highest concentration of growth companies.
3. **Founders:** Watch Profit Per Worker - Energy companies are high revenue per worker but volatile profit.
