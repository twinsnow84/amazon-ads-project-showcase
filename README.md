# Amazon Ads Reporting & Analysis

I analyze ads for an Amazon account. By studying trends in important statistics such as CTR (click-through rate) and CVR (conversion rate), I find insights and share them with the stakeholder. I use graphs to show the trends I'm seeing in a clear, easy-to-understand way.

To do this, I built an automated weekly reporting tool. It pulls the account's Sponsored Products advertising data from the Amazon Ads API, stores it in a database, and turns it into a report that shows where ad money is being wasted and where it's working.

> **The code for this project is private** because it was built for a client. This repo describes the project and shows sample output. All images use **anonymized sample data**: campaign, keyword and product names are made up, and the numbers are scaled and randomized.

## Project size

| | Files | Lines of code |
|---|---|---|
| Python files | 15 | 1,765 |
| Jupyter notebooks | 8 | 943 |
| **Total** | **23** | **2,708** |

Lines of code count non-blank lines, including comments. For notebooks, only code cells are counted. The largest file is the weekly report script, at about 970 lines.

## The problem

The seller runs over 100 Sponsored Products campaigns. Amazon's console shows the numbers but not the story: which campaigns suddenly started spending more, which keywords cost money without selling anything, and how performance is changing week to week, especially heading into the holiday season. Pulling and comparing this by hand every week was slow and easy to get wrong.


## Results

- The client used the report to **cut bids on two high-spend keywords** and to **shut down an underperforming campaign**.
- The color-coded comparison tables were very useful for reviewing ad costs each week.
- The weekly charts show trends and anomalies that should be dealt with.
- Features like the NEW badges and day-of-week-aligned charts were added directly from client feedback.

## What the Weekly Report does

1. **Pulls the data automatically.** Requests the search-term report from the Amazon Ads Reporting API (v3), waits for Amazon to generate it, and downloads it.
2. **Builds up history.** Each pull is merged into a SQLite database that I can query with SQL. The report always covers a rolling 90-day window, even though each API pull is short.
3. **Analyzes it** with pandas: spend, sales, ACOS, click-through rate, conversion rate and cost per click by campaign, keyword and product. Grouping by categories such as product color and set answers questions like how successful a sale was, or which color and set combination is the most cost-efficient.
4. **Generates an HTML report** with charts and color-coded tables, and can email it straight to the client.
5. **Writes a short plain-English summary** using an LLM, calling out keywords and campaigns worth cutting and notable shifts in spend or sales.

## The report

### Performance summary
Headline numbers for the 90-day window, plus the last 7 days compared to an average week.

![KPI cards](images/report-kpis.png)

### Top campaigns: last 7 days vs. the 90-day period
Each value has an arrow showing how it compares to the same campaign's 90-day baseline. Green means better and red means worse, judged by the metric (higher sales is good, higher cost per click is bad). ACOS cells are shaded on a green-to-red scale. A **NEW** badge marks campaigns that weren't in the previous report's top 10, so newly expensive campaigns stand out.

![Top campaigns table](images/report-campaigns.png)

### Top keywords by spend
One row per keyword in each campaign and ad group it runs in, since the same keyword often runs in several places at different costs.

![Top keywords table](images/report-keywords.png)

### Weekly trends
Weeks start on the report's first day, and partial weeks are labeled so a short week doesn't look like a drop.

![Sales, cost and clicks by week](images/chart-sales-cost-clicks.png)

![CTR, CVR and ACOS by week](images/chart-ctr-cvr-acos.png)

The full report also includes daily cost-per-click vs. revenue-per-click, a breakdown by product color and set, and a separate list of keywords duplicated across campaigns.

## How I built it

- **The main reporting code** was written with help from Claude Code. I directed the features, reviewed and edited the code, and tested it against the real data and the client's feedback.
- **The exploratory Jupyter notebooks** I wrote mostly on my own. I used them to explore the data and practice core skills: pandas, `groupby` aggregations, and calling the Amazon Ads API. Much of the code from the notebooks was later reused in the weekly report.

## Tools

| Area | Tools |
|---|---|
| Language | Python, SQL |
| Data | pandas, NumPy, SQLite |
| Charts | matplotlib |
| Data source | Amazon Ads API (Reporting v3), with OAuth token refresh |
| Report | HTML/CSS generated from Python, emailed via SMTP |
| Summary | LLM API |
| Environment | uv, Git, Jupyter |

## Skills shown

- Working with a real-world API: authentication, asynchronous report generation, polling, and handling duplicate requests
- Building a data pipeline that stores history in a database
- Data cleaning, aggregation and metric calculation in pandas and SQL
- Data visualization and report design for a non-technical client
- Turning client feedback into new features
