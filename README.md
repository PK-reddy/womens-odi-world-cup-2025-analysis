# ICC Women’s ODI World Cup 2025 | Ball-by-Ball Analysis

India scored the most runs in the dataset (2,417), while Australia recorded the highest average runs per over (6.26). These measures answer different questions: total runs capture how much a team scored across its innings, while runs per over describe its scoring pace.

This project explores both measures using 13,835 delivery records from 30 matches involving eight teams at five venues. The notebook follows the analysis from raw match JSON to five visualisations.

## Explore the project

| File | How to use it |
| --- | --- |
| [Jupyter notebook](<./Data Visualisation Assignment 25209399.ipynb>) | Inspect the Python code, data-cleaning steps, charts, and saved outputs. |
| [HTML report](<./Data Visualisation Assignment 25209399.html>) | Download and open in a browser to read the completed analysis without installing Python. |

## Findings

- **Team scoring:** India contributed 2,417 of the 11,492 runs recorded (21.03%), followed by South Africa (1,889) and Australia (1,764). These are cumulative totals, so the number and length of each team’s innings matter.
- **Boundary scoring:** Fours and sixes accounted for 10.3% of the deliveries included in the scoring-outcome chart but supplied 53.5% of the batter runs in that chart. Extras are excluded from this calculation.
- **Toss decisions:** Teams chose to field first in 18 of the 30 match records (60%). This measures captaincy preference; establishing whether fielding first improved the chance of winning would require a separate comparison.
- **Dismissals:** Of 407 recorded wickets, 207 were classified as caught. The data records a further 17 as caught and bowled.

## Visualisations

| Chart | Question it answers |
| --- | --- |
| Team run-share pie chart | What proportion of all recorded runs did each team score? |
| Runs-per-delivery lollipop chart | How often did each batting outcome occur, and how much did it contribute to scoring? |
| Runs-per-over box plot | Which teams scored fastest, and how much did their scoring vary from over to over? |
| Winning and losing innings bar chart | How did each team’s average innings total vary by recorded outcome? The chart includes sample sizes. |
| Wicket matchup heatmap | How many dismissals did each bowling side record against each batting side? |

## Data workflow

1. Read one JSON file per match and extract the match date, venue, teams, toss decision, and result.
2. Flatten the nested innings, overs, and deliveries into one row per delivery, retaining batter runs, extras, and dismissal details.
3. Check key fields for missing values and check for duplicate notebook checkpoint files. The saved run found no checkpoint duplicates.
4. Export the match and delivery tables, aggregate innings totals, and build the charts with pandas, Matplotlib, and seaborn.

## Reproduce the analysis

The notebook and HTML export contain the saved results. Running the notebook from the beginning requires the original per-match JSON files, which are separate from these two project files.

1. Place the notebook and match JSON files in the same directory.
2. Install the dependencies with `python -m pip install jupyter pandas matplotlib seaborn`.
3. From that directory, run `jupyter notebook`, open the notebook, and run the cells in order.

The processing cells generate `output_matches_cleaned.csv` and `output_deliveries_cleaned.csv` for the visualisation cells.

## Interpretation note

Five match records have no recorded winner. The notebook’s win/loss chart places innings without a matching winner in the “Lost” group, so those averages can include innings from matches with no recorded winner. For a comparison restricted to decided matches, filter to records with a known winner before grouping innings.
