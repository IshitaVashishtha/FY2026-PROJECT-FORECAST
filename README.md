[Download the Excel model](FY26_Project_Cost_Model.xlsx)

![Summary](Summary.png)
![Assumptions](Assumptions.png)
![Checks](Checks.png)

# FY26 Project Labour Cost Model: Actual vs Budget vs Forecast

In one sentence

I built an Excel model that shows what my projects have actually spent on people, what I planned to spend (budget), and what I **expect to spend for the rest of the year (forecast).

## The question I wanted to answer
Will our people costs for the year (Oct 2025 – Sep 2026) stay within budget? And which projects and teams are pushing the cost up or down?

## Words used in this project
- **Actual:** what was really spent so far.
- **Budget:** what I planned to spend.
- **Forecast:** my estimate of what will be spent in the months still to come.
- **Outlook:** actual + forecast, which is my best guess for the whole year.
- **Variance:** the difference between outlook and budget. If it is above zero, we are spending more than planned.
- **Loaded cost:** the cost of someone's hours plus the extra company overhead on top (hours × hourly rate × (1 + overhead %)).

## The data
- A public dataset from Kaggle: https://www.kaggle.com/datasets/annakondratiuk/financials-report-actuals-forecasted-planned.
- It lists 55 assignments (an employee working on a project): 5 projects, 15 employees, 5 departments.
- It has actual hours for 4 months only: Oct 2025 – Jan 2026. The later months are empty because they haven't happened yet.
- The names are fictional.
- Before uploading the raw file here, check the dataset's licence. If sharing it isn't allowed, just link to Kaggle.

## What I did, step by step
1. **Checked the data.** I confirmed the costs add up: hours × hourly rate = cost, and adding overhead gives the loaded cost. Everything matched.
2. **Created a budget.** The dataset has no budget, so I made one. For each project I set a standard number of hours per person per month, based on the Oct–Dec average, rounded to the nearest 5. This is **my assumption**, and a real company would use its approved budget.
3. **Built the forecast.** For each person, I took their average hours over the last 3 months and used it for each remaining month, then multiplied by their loaded hourly rate.
4. **Combined actual and forecast.** Months that are finished use real numbers. Months still to come use the forecast. That gives the year outlook.
5. **Added three scenarios.** Base (no change), High workload (10% more hours, 3% higher rates) and Low workload (10% fewer hours).
6. **Added a "roll forward" switch.** When a new month ends, I paste in the new hours and move the switch by one month. The model then updates by itself.
7. **Added checks.** A Checks tab confirms that my totals match the original file and that nothing is missing.
8. **Tested it.** I switched between the scenarios and rolled the model forward one month to make sure it still worked.

## What I found (Base scenario)
| | |
|---|---|
| Budget for the year | $5.35M |
| Actual spent so far (Oct–Jan) | $1.79M, only 0.2% above plan |
| Forecast for the rest of the year (Feb–Sep) | $3.62M |
| Expected total for the year (outlook) | $5.41M, which is **$59.5k (1.1%) over budget** |

- **Projects:** Interstellar is the furthest over budget (+6.3%), then The Matrix (+2.9%). Blade Runner is under budget (-3.9%).
- **Departments:** Automation is over budget (+8.4%). QA is well under (-17.3%).
- **Scenarios:** In the High workload case the year costs $5.89M (10.1% over budget). In the Low workload case it costs $5.05M (5.7% under).

Because I created the budget myself, these results show how the method works. They are not facts about a real company.

## How I used Claude
1. I uploaded my data and asked Claude to explain what it contained and whether the cost numbers were consistent.
2. I decided the question and the assumptions: how the budget is set, how many months the forecast averages, and how big the scenarios are.
3. Claude designed the tabs and built the Excel model with live formulas, so numbers update when I change an input.
4. Claude added the scenarios, the roll-forward switch and the Checks tab.
5. Claude recalculated the file, and I double-checked the main totals against the original data.
6. I tested the scenarios, rolled the model forward once, and reviewed the assumptions before sharing.

In short, **Claude built the spreadsheet, and I made the decisions and checked the results.** The `Guide` tab inside the Excel file lists these steps and the prompts I used.

## Limits of this project
- I only have 4 months of real data, so the forecast is simple. It does not account for busy or quiet seasons.
- The budget is my own assumption.
- It covers people costs only. It has no revenue or other expenses.
- This is a practice project on a public dataset.

## How to update the model each month
1. Paste the new month's hours into the `Actuals` tab.
2. On the `Assumptions` tab, increase **Last closed month** by 1.
3. Also update columns Q–S on the `Actuals` tab, or the first few checks will show "CHECK". That is expected.

## Files in this project
- `FY26_Project_Cost_Model.xlsx`: the Excel model (start with the `Summary` tab)
- `README.md`: this explanation
