# Decoding the 2026 Tamil Nadu Assembly Election

What changed between the 2021 and 2026 Tamil Nadu Assembly elections, constituency by constituency. Built for AtliQ Media's one-hour election show as part of the Codebasics Resume Project Challenge. It uses public election data only and reports what changed, not why.

## The Three Stories With The Dashboard
**1. The Flip:** 163 of 234 constituencies (69.7%) elected a different party in 2026 than in 2021. The largest flows were DMK to TVK (65 seats), AIADMK to TVK (26) and INC to TVK (11).

<img width="928" height="509" alt="image" src="https://github.com/user-attachments/assets/00086a4e-eb3e-4f8c-bada-92ff2ef08c25" />

**2. The Vote Share:** TVK debuted at 35.1% of the statewide vote. DMK fell from 38.0% to 24.3% and AIADMK from 33.5% to 21.3%, a combined drop of 25.9 points. TVK's share is about 9 points larger than that drop, so the change was not a straight hand-over between those parties. By region, TVK ranged from 46.9% in Chennai Metro to 31.1% in Central Tamil Nadu.

<img width="943" height="504" alt="image" src="https://github.com/user-attachments/assets/3e38b355-a047-4ea2-b4d5-3506af10edf9" />

**3. The Margin:** The average winning margin fell from 22,871 to 16,784 votes. Seats won with over 50% of valid votes went from 84 to 14, and seats won with under 35% went from 2 to 61.

<img width="936" height="510" alt="image" src="https://github.com/user-attachments/assets/5ab3e310-a230-41ea-a5df-26ebe15c9b31" />


## How They Connect
When three parties compete seriously, a candidate needs more votes than each single rival, not more than everyone combined. The three findings are consistent with that arithmetic.



## 🎥 [Video Walkthrough](https://drive.google.com/file/d/1beTzdQ3XjOBFqGBNjKGo-ixsVQfBRYqY/view)

## <img width="25" height="25" alt="image" src="https://github.com/user-attachments/assets/13e9c6f1-84cb-4fde-83b6-498d3e33677c" />  [Overview & Documentation](https://phantom-jade-006.notion.site/AtliQ-Media-Decoding-the-2026-Tamil-Nadu-Election-39050abed6b1801da998ef6edb091067?pvs=143)



## What is in this repository
```
README.md
requirements.txt
TN_Election_2026_Analysis.ipynb     the analysis, with every figure checked in the notebook
tn_2021_results.csv                 2021 results (4,232 rows)
tn_2026_results.csv                 2026 results (4,257 rows)
constituency_master.csv             234 constituencies: region, district, reservation
```

## How to Run the Analysis
Open TN_Election_2026_Analysis.ipynb in ([Google Colab](https://colab.research.google.com/) → File → Upload notebook).
Click the folder icon on the left and upload the three CSV files.
Choose Runtime → Run all. If every cell finishes without an error, the figures match the data.

Each story section prints its numbers and then asserts them. If every cell runs, every figure in the deck matches the data.

## How the numbers are defined
- The winner of a constituency is the candidate with the most votes. NOTA is not a candidate.
- Valid votes are candidate votes only, with NOTA left out. The last section of the notebook shows how the 50% and 35% counts change if NOTA is counted instead.
- Margin is the winner's votes minus the runner-up's votes.
- A constituency flipped if its 2026 winning party differs from its 2021 winning party. Alliances are not modelled.

## Data sources
| File | Source |
|---|---|
| tn_2021_results.csv | Trivedi Centre for Political Data |
| tn_2026_results.csv | Election Commission of India results portal |
| constituency_master.csv | Constituency master list from the starter pack |

No exit polls, opinion polls, news articles or social media were used.

## Limitations
- 2026 figures come from the live results portal. The audited Form-20 is the final record and may differ marginally.
- The 2026 turnout column is blank in the source file, so there is no turnout analysis.
- Regions are an editorial six-region grouping, not an official classification.
- The analysis shows where seats and votes moved, not why voters chose as they did.

## Markdown
Key figures are checked against the underlying datasets, with notebook assertions used to validate the results.

*A non-partisan data analysis exercise using publicly available election data.*
