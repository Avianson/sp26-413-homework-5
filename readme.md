## Assignment 5: Web Analytics Dashboard
### CSV & PapaParse
A CSV file is a plain text file that stores data in rows & columns separated by commas PapaParse is used to load the CSV file & convert each row into a JavaScript object that can be worked with in code. The option `dynamicTyping: true` automatically converts number strings into actual numbers, which makes the calculations much easier & more accurate.

### KPI Calculation
The `.reduce()` method is used to loop through all rows of the dataset & combine values into a single result which is ideal for calculating totals & averages from analytics data. In the dashboard, `.reduce()` is used to calculate the total sessions, total revenue, page views, new visitors, average bounce rate, & conversion rate. The final KPI values are formatted with commas, currency symbols, & percentages so they are easier to find & read.

### Chart Types
A bar chart is used to compare traffic sources because it clearly shows differences in total sessions or revenue between categories while a doughnut chart is used to display revenue share because it highlights how each source contributes to the whole, & then a line chart is used to show session trends over time since it makes month‑to‑month changes easier to see. These charts are used to provide both comparison & trend‑based insights.

### Real-World Reflection
This dashboard shows how data with Organic traffic performs the best overall, with the highest sessions & revenue across the most months while Email traffic has lower volume but stronger conversion rates, making it an efficient channel & finally social traffic generating engagement but has higher bounce rates, which may indicate a need for better targeting. This dashboard also helps editors understand performance quickly by turning raw CSV data into clear visuals & actionable insights.