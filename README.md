<div align="center">

<img src="website_title.svg" alt="Website" width="100%">

<div align="Left">

## <img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=700&size=28&duration=2500&pause=1000&repeat=false&color=D4AF37&center=false&vCenter=true&width=700&height=60&lines=Overview" alt="Overview">

<img src="https://readme-typing-svg.demolab.com?font=Courier+New&size=16&duration=2000&pause=1000&repeat=false&color=F7E7B0&width=900&height=30&lines=An+end-to-end+data+analytics+project%3A" alt="An end-to-end data analytics project">
<br>
<img src="https://readme-typing-svg.demolab.com?font=Courier+New&size=16&duration=4000&pause=1000&repeat=false&color=F7E7B0&width=1000&height=30&lines=Raw+CSV+%E2%86%92+MySQL+%28cleaning+%26+analysis%29+%E2%86%92+Power+BI+%28data+model%2C+DAX%2C+interactive+dashboard%29" alt="raw CSV to MySQL to Power BI">

## <img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=700&size=28&duration=2500&pause=1000&repeat=false&color=D4AF37&center=false&vCenter=true&width=700&height=60&lines=View+the+Dashboard" alt="View the Dashboard">
- [Download Power BI file (.pbix)](Website_traffic_analysisi.pbix) (open in Power BI Desktop)
- [View dashboard (PDF)](website_traffic.pdf)
- [SQL queries](Website_traffic_analysis.sql)
 
## <img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=700&size=28&duration=2500&pause=1000&repeat=false&color=D4AF37&center=false&vCenter=true&width=700&height=60&lines=View+the+Work" alt="View the Work">
![Dashboard](Website_traffic_analysis.png)

---
## <img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=700&size=28&duration=2500&pause=1000&repeat=false&color=D4AF37&center=false&vCenter=true&width=700&height=60&lines=Tools" alt="Tools">
<p>
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/DAX-FF6F00?style=flat-square"/>
  <img src="https://img.shields.io/badge/GitHub-FF6F00?style=flat-square"/>
</p>

- **MySQL** – data loading, data quality checks, aggregation queries, view for reporting
  
- **Power BI Desktop** – Power Query, data modeling, DAX, dashboard design
  
- **DAX** – KPI measures, time intelligence
  

---
## <img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=700&size=28&duration=2500&pause=1000&repeat=false&color=D4AF37&center=false&vCenter=true&width=700&height=60&lines=What+I+Did" alt="What I Did">
- SQL: loaded data into MySQL, ran data quality checks (0 nulls, 0 duplicates), analysed sources, campaigns and monthly trends, created a view for Power BI
- Power BI: built a date table and data model, wrote DAX measures (Conversion Rate, sessions-weighted Bounce Rate, Revenue per Session, MoM %), designed an    interactive dashboard with slicers
---

## <img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=700&size=28&duration=2500&pause=1000&repeat=false&color=D4AF37&center=false&vCenter=true&width=700&height=60&lines=Dataset" alt="Dataset">

| Item | Details |
|---|---|
| Rows | 4,000 |
| Period | 1 Jan 2025 – 31 Dec 2025 (365 days) |
| Granularity | Date + hour level |
| Key columns | Date, Country, City, Traffic Source, Campaign, Device, Landing Page, Users, Sessions, Bounce Rate, Conversions, Revenue |

---

## <img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=700&size=28&duration=2500&pause=1000&repeat=false&color=D4AF37&center=false&vCenter=true&width=700&height=60&lines=Workflow" alt="Workflow">

```
CSV  →  MySQL table  →  Data quality checks  →  SQL analysis
     →  SQL view (v_traffic_clean)  →  Power BI (Import)
     →  Date table + relationship  →  DAX measures  →  Dashboard
```

## <img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=700&size=28&duration=2500&pause=1000&repeat=false&color=D4AF37&center=false&vCenter=true&width=700&height=60&lines=Data+Quality+Checks+(SQL)" alt=" Data quality checks (SQL)">

- 4,000 rows loaded, totals reconciled with the source file
- 0 NULL values in key columns
- 0 duplicate rows
- Date range valid (365 distinct days)
- Logic checks passed (`new_users ≤ users ≤ sessions`)

## <img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=700&size=28&duration=2500&pause=1000&repeat=false&color=D4AF37&center=false&vCenter=true&width=700&height=60&lines=SQL+Analysis" alt="SQL Anlaysis">

Key queries (all in [`sql/`](sql/)):

- Overall totals (sessions, conversions, revenue)
- Performance by traffic source
- Top 5 campaigns by revenue
- Monthly sessions and revenue trend

## <img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=700&size=28&duration=2500&pause=1000&repeat=false&color=D4AF37&center=false&vCenter=true&width=700&height=60&lines=Dashboard+Features" alt="Dashboard Features">

- 6 KPI cards: Sessions, Conversions, Revenue, Conversion Rate, Bounce Rate, Revenue per Session
- Monthly sessions trend (line chart)
- Sessions by traffic source (donut)
- Top 10 campaigns by revenue (bar chart)
- Revenue per session by traffic source
- Slicers: Device, Country, Day Type
- Custom night-sky theme
 ---

## <img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=700&size=28&duration=2500&pause=1000&repeat=false&color=D4AF37&center=false&vCenter=true&width=700&height=60&lines=Key+Insights" alt="Key Insights">

1. **Organic Search is the biggest channel**: 34% of sessions and about 32% of revenue (716K). Three of the top four campaigns are SEO.
2. **Email is the highest-quality traffic**: only 8% of sessions, but the best conversion rate (7.67%), lowest bounce rate (32%) and highest revenue per session (4.36).
3. **Social Media underperforms**: 16% of sessions, but the highest bounce rate (57%) and the lowest revenue per session (2.34).


## <img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=700&size=28&duration=2500&pause=1000&repeat=false&color=D4AF37&center=false&vCenter=true&width=700&height=60&lines=Author" alt="Author">

**Kugan J**
Data Analyst | SQL · Power BI · Excel · Python
[LinkedIn](https://linkedin.com/in/kugan-j) · [Portfolio](https://kugan-29.github.io/portfolio)
