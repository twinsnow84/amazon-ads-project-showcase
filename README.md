# amazon-ads-project-showcase
I analyze ads for an amazon account. By studying trends in important statistics such as CTR (click-thru-rate), CVR (conversion-rate), etc., I make helpful insights that I convey to the stakeholder. I use graphs to illustrate the trends I'm witnessing in a clear, easily understandable way.

I called the ad statistics from the Amazon API, and created a database that I can query using SQL. I often convert to pandas and group-by different categorical variables such as color or set to get answers to different questions such as how successful a sale was or which color and set combination is most cost-efficient/successful.

The code that generates weekly reports was written with Claude's help with review and edits, and exploratory Jupyter notebooks were written mostly on my own which helped me practice skills such as pandas, groupby, and calling from Amazon API. Much of the code from the notebooks was pasted into the weekly_report code.

## Results

- The client used the report to **cut bids on two high-spend keywords** and to **shut down an underperforming campaign**.
- The color-coded comparison tables were very useful for reviewing ad costs each week.
- The weekly charts show trends and anomalies that should be dealt with
- Features like the NEW badges and day-of-week-aligned charts were added directly from client feedback.
