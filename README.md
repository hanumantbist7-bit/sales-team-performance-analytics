Sales Team Performance Analytics
An Excel reporting system for a 50-executive sales team: a daily dashboard, a monthly revenue tracker and a top/bottom performer report. All data is simulated.

The business problem
A sales leader manages 50 executives across 5 teams and needs to answer three questions every day:
1. How did the team perform today and this month against target?
2. Who is converting leads well, and who is not?
3. Is a weak result caused by low effort (calls, talk time) or low conversion (revenue per lead)?

I built this project from the kind of reporting I handled as a Unit Leader, using simulated data.

Dataset (simulated)
Item	                Size
Records	              1,500 daily call-log rows
Executives	          50, across Teams A to E
Period	              30 days (November 2026)
Total revenue	        ₹2.73 Cr
Total calls	          1,13,665
Total leads consumed	75,756
Total incentive paid	₹5.72 L

Fields in the raw sheet: date, executive name, team, number of calls, talk time (mins), leads consumed, revenue, incentive and daily target (week-offs carry no target).

Tools
Excel: PivotTables, Slicers, XLOOKUP, SUMIFS, AVERAGEIFS, GETPIVOTDATA

How the workbook is organised
Sheet	                        What it shows
RAW_nov2026	                  The daily call log, one row per executive per day.
Daily Productivity Dashboard	A single-day view driven by a date slicer: total revenue, total calls, average talk time and                                  revenue per lead, with every executive ranked.
REVENUE_TRACKER	              The month at a glance for each executive: calls, talk time, leads, revenue, incentive, revenue                                per lead, target achievement and rank.
Top_Bottom_Report	            The top 5 and bottom 5 executives compared side by side, with insights and an action plan

Metric definitions
* Revenue per lead = revenue ÷ leads consumed
* Revenue per call = revenue ÷ number of calls
* Revenue per talk minute = revenue ÷ talk time
* Target achievement % = revenue ÷ target
* Team-level averages are calculated from totals (total revenue ÷ total leads), not as averages of individual ratios.

Screenshots

Daily Productivity Dashboard
Daily Productivity Dashboard

Revenue Tracker
Revenue Tracker

Top and Bottom Performers
Top and Bottom Performers

Key findings
The top 5 and bottom 5 executives are ranked by revenue per lead.

Metric	                  Top 5	         Bottom 5	     Ratio
Revenue	                  ₹52,57,300	   ₹12,91,700	   4.07x
Average calls	             3,210	       1,546	       2.08x
Average talk time (mins)	 7,252	       3,233	       2.24x
Talk time per call (mins)	 2.26	         2.09	         nearly the same
Revenue per call	         ₹328	         ₹167	         1.96x
Revenue per talk minute	   ₹145	         ₹80	         1.81x
Revenue per lead	         ₹484	         ₹252	         1.92x
Average incentive	         ₹28,977	     ₹3,489	       8.31x
Target achievement	       168.50%	     41.99%	       4.01x

1. The gap comes from both effort and conversion. The bottom 5 made about half the calls of the top 5, and even at the same call volume they would earn about 49% less revenue, because each call and each lead converts worse.
2. Targets were almost the same for both groups (a ratio of 1.02x), yet achievement differed by 126.5 percentage points. The difference is performance, not target setting.
3. The incentive structure rewards what matters. Top performers earned about 8x more incentive, driven by revenue-per-lead conversion and target overachievement, not by raw call activity alone.
4. Team E supplies 4 of the top 5 and 2 of the bottom 5. Its playbook works, but a few of its executives need targeted coaching. Teams A, B and D have no one in the top 5, so they would benefit most from team-level best-practice sharing.
5. A near-target group is the quickest win. Five executives sit between 93% and 99% of target, and together they need only about ₹1.23 L more revenue to reach 100%.

Recommendations
1. Fix activity first for the lowest performers. Set daily call and talk-time benchmarks with a daily check-in.
2. Fix conversion through call listening. Run live call-listening and pitch-calibration sessions with top performers, focused on qualification, objection handling and closing.
3. Lift the near-target group. One targeted call-listening audit for each of the five executives within 1 to 7 points of 100%.
4. Pair top and bottom performers for peer mentoring, and run a cross-team pitch clinic for Teams A, B and D.

Limitations
* The data is simulated and covers one month, so the findings show my analytical approach, not real market behaviour.
* The daily dashboard shows a single day (1 Nov 2026) unless the date slicer is changed.

How to open
1. Download the .xlsx file from this repository.
2. Open it in Excel 365 or Excel 2021 or later, because the workbook uses XLOOKUP and slicers.
3. If prompted, click Enable Editing. To refresh the pivots, use Data, Refresh All.
About me

I'm Hanumant Bist, a data analyst with a revenue operations background (4.8 years at NoBroker, most recently as a Unit Leader). This project is part of my portfolio.
LinkedIn - https://www.linkedin.com/in/hanumant-bist-55322020b/
