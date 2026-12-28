# Cedar County, Nebraska — 2026 General Election Analysis

> **Unofficial Results** — General Election held November 3, 2026. Source workbook: `Cedar County Export #1 (by Mark Cook).xls.xlsx` (derived from the Cedar County EVS Electionware Enhanced XML Results File).

## Download Full Spreadsheet

- **View on GitHub:** [Cedar_County_Export_1_by_Mark_Cook.xlsx](https://github.com/mbenson8989/Nebraska-Election-Analysis-/blob/main/Cedar_County_Export_1_by_Mark_Cook.xlsx)
- **Direct Download (`.xlsx`, 517,666 bytes):** [Download Cedar_County_Export_1_by_Mark_Cook.xlsx](https://raw.githubusercontent.com/mbenson8989/Nebraska-Election-Analysis-/main/Cedar_County_Export_1_by_Mark_Cook.xlsx)

Workbook sheets included: `Election_Summary`, `Precinct_Turnout`, `Contest_Summary`, `Precinct_Results`, `Ballot_Styles`, `Ballot_Style_Inventory`, `Style_Level_Votes`, `Style_Discrepancies`, and `Precinct6_Detail`.

## Election Summary

| Metric | Value |
| --- | --- |
| **Election Title** | General Election |
| **Date** | 2026-11-03 |
| **Total Registration** | 5,777 |
| **Total Ballots Cast** | 4,050 |
| **Turnout %** | 70.11% (70.1%) |
| **Precincts Reported** | 13 / 13 |
| **Status** | Unofficial |

## Key Findings

This is **not** a 4-vote discrepancy — it is a **53-vote structural gap** where an entire statewide contest (**Initiative Measure 442**, Contest 60) is completely absent from Cedar County's largest ballot style and its votes were reassigned to a style with **zero ballots cast**:

1. **Style `1180` (Precinct 6) — Votes Without Ballots:** Style `1180` records **0 ballots cast** (and 0 Senate votes), yet declares **52 blanks cast** and **672 Measure 442 votes** (**564 For + 108 Against**) with zero ballots behind them.
2. **Style `1142` (Precinct 6) — Missing Statewide Contest:** Style `1142` — the largest single ballot style in Cedar County with **730 ballots cast** and **705 U.S. Senate votes** — records **0 Measure 442 votes** (`0 For`, `0 Against`).
3. **The Reconciliation (`52 + 1 = 53`-Vote Structural Gap):** Combining the **52 blanks** declared on Style `1180` with the **672 Measure 442 votes** on Style `1180` (displaced from Style `1142`'s 730 ballots and shifted onto a phantom style ID to mask the absence) still leaves a **53-vote structural discrepancy** (`52 + 1 = 53`) that the clerk's reconciliation math could not absorb.
4. **Countywide Context (Unofficial):** **4,050** ballots cast out of **5,777** registered voters (**70.11%** turnout), **13 / 13** precincts reported, General Election held **November 3, 2026** (unofficial results).
5. **Unique Structural Outliers:**
   - **Style `1142`** is the **only** active ballot style in Cedar County missing **Contest 60 (Initiative Measure 442)**.
   - **Style `1180`** is the **only** ballot style in Cedar County with votes recorded but **zero ballots cast**.

## Precinct 6 Detail (`Precinct6_Detail`)

Precinct 6 (id=63) – Style Comparison: Senate vs Measure 442

| Style ID | Ballots Cast | Blanks Cast | Senate Votes | M442 For | M442 Against | Issue |
| --- | --- | --- | --- | --- | --- | --- |
| 1142 | 730 | 0 | 705 | 0 | 0 | No Measure 442 votes |
| 1143 | 73 | 0 | 72 | 63 | 10 |  |
| 1144 | 71 | 0 | 69 | 59 | 6 |  |
| 1145 | 66 | 0 | 66 | 59 | 5 |  |
| 1146 | 11 | 0 | 10 | 11 | 0 |  |
| 1147 | 35 | 0 | 33 | 30 | 3 |  |
| 1180 | 0 | 52 | 0 | 564 | 108 | Blanks vs Measure 442 votes conflict |

## Style Discrepancies (`Style_Discrepancies`)

Ballot Style Inconsistencies & Discrepancies

| Key Issue: Ballot style IDs are unique per precinct with no crosswalk. Some styles show votes for certain contests but not others, and blanks do not reconcile with vote totals. |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Precinct | Style ID | Ballots Cast | Blanks Cast | Senate Votes (if any) | Measure 442 For | Measure 442 Against | Notes |
| Precinct 1 (1) | 1122 | 41 | 0 | 40 | 32 | 6 |  |
| Precinct 1 (1) | 1123 | 9 | 0 | 9 | 7 | 1 |  |
| Precinct 1 (1) | 1124 | 32 | 0 | 31 | 28 | 4 |  |
| Precinct 1 (1) | 1125 | 30 | 0 | 29 | 24 | 4 |  |
| Precinct 1 (1) | 1126 | 53 | 0 | 52 | 35 | 13 |  |
| Precinct 2 (2_3) | 1127 | 206 | 0 | 197 | 159 | 35 |  |
| Precinct 2 (2_3) | 1128 | 18 | 0 | 17 | 15 | 2 |  |
| Precinct 2 (2_3) | 1129 | 45 | 0 | 43 | 39 | 6 |  |
| Precinct 2 (2_3) | 1130 | 47 | 0 | 46 | 33 | 10 |  |
| Precinct 3 (4) | 1131 | 103 | 0 | 97 | 85 | 14 |  |
| Precinct 3 (4) | 1132 | 65 | 0 | 62 | 46 | 12 |  |
| Precinct 3 (4) | 1133 | 3 | 0 | 3 |  | 3 |  |
| Precinct 4 (5_6_7) | 1136 | 79 | 0 | 78 | 61 | 14 |  |
| Precinct 4 (5_6_7) | 1137 | 15 | 0 | 15 | 13 |  |  |
| Precinct 4 (5_6_7) | 1134 | 100 | 0 | 95 | 80 | 13 |  |
| Precinct 4 (5_6_7) | 1135 | 183 | 0 | 169 | 145 | 27 |  |
| Precinct 5 (13_14) | 1138 | 43 | 0 | 42 | 37 | 6 |  |
| Precinct 5 (13_14) | 1139 | 37 | 0 | 37 | 36 |  |  |
| Precinct 5 (13_14) | 1140 | 42 | 0 | 41 | 31 | 9 |  |
| Precinct 5 (13_14) | 1141 | 8 | 0 | 7 | 7 |  |  |
| Precinct 6 (8_9) | 1142 | 730 | 0 | 705 |  |  | Senate votes present; Measure 442 absent |
| Precinct 6 (8_9) | 1143 | 73 | 0 | 72 | 63 | 10 |  |
| Precinct 6 (8_9) | 1144 | 71 | 0 | 69 | 59 | 6 |  |
| Precinct 6 (8_9) | 1145 | 66 | 0 | 66 | 59 | 5 |  |
| Precinct 6 (8_9) | 1146 | 11 | 0 | 10 | 11 |  |  |
| Precinct 6 (8_9) | 1147 | 35 | 0 | 33 | 30 | 3 |  |
| Precinct 6 (8_9) | 1180 | 0 | 52 |  | 564 | 108 | Blanks declared but Measure 442 votes recorded |
| Precinct 7 (9A) | 1148 | 63 | 0 | 59 | 46 | 11 |  |
| Precinct 7 (9A) | 1149 | 10 | 0 | 10 | 9 | 1 |  |
| Precinct 8 (10_11_12) | 1152 | 2 | 0 | 2 | 2 |  |  |
| Precinct 8 (10_11_12) | 1153 | 61 | 0 | 59 | 49 | 4 |  |
| Precinct 8 (10_11_12) | 1154 | 24 | 0 | 24 | 22 | 2 |  |
| Precinct 8 (10_11_12) | 1155 | 9 | 0 | 9 | 8 | 1 |  |
| Precinct 8 (10_11_12) | 1156 | 5 | 0 | 5 | 5 |  |  |
| Precinct 8 (10_11_12) | 1157 | 59 | 0 | 57 | 46 | 11 |  |
| Precinct 8 (10_11_12) | 1158 | 3 | 0 | 3 | 1 | 2 |  |
| Precinct 8 (10_11_12) | 1150 | 48 | 0 | 45 | 44 | 4 |  |
| Precinct 8 (10_11_12) | 1151 | 45 | 0 | 45 | 41 | 3 |  |
| Precinct 9 (15_16) | 1159 | 197 | 0 | 194 | 155 | 35 |  |
| Precinct 9 (15_16) | 1160 | 17 | 0 | 17 | 13 | 3 |  |
| Precinct 9 (15_16) | 1161 | 62 | 0 | 62 | 53 | 7 |  |
| Precinct 9 (15_16) | 1162 | 84 | 0 | 83 | 74 | 8 |  |
| Precinct 10 (17_18) | 1168 | 18 | 0 | 18 | 17 | 1 |  |
| Precinct 10 (17_18) | 1169 | 0 | 0 |  |  |  |  |
| Precinct 10 (17_18) | 1170 | 3 | 0 | 3 | 3 |  |  |
| Precinct 10 (17_18) | 1163 | 18 | 0 | 17 | 14 | 4 |  |
| Precinct 10 (17_18) | 1164 | 23 | 0 | 23 | 20 | 2 |  |
| Precinct 10 (17_18) | 1165 | 26 | 0 | 26 | 23 | 2 |  |
| Precinct 10 (17_18) | 1166 | 16 | 0 | 16 | 12 | 2 |  |
| Precinct 10 (17_18) | 1167 | 9 | 0 | 9 | 9 |  |  |
| Precinct 11 (19) | 1171 | 388 | 0 | 371 | 303 | 63 |  |
| Precinct 11 (19) | 1172 | 66 | 0 | 64 | 56 | 9 |  |
| Precinct 11 (19) | 1173 | 12 | 0 | 12 | 10 | 2 |  |
| Precinct 12 (20) | 1174 | 50 | 0 | 45 | 31 | 15 |  |
| Precinct 12 (20) | 1175 | 33 | 0 | 32 | 24 | 3 |  |
| Precinct 12 (20) | 1176 | 28 | 0 | 27 | 24 | 4 |  |
| Precinct 13 (21) | 1177 | 418 | 0 | 405 | 337 | 66 |  |
| Precinct 13 (21) | 1178 | 106 | 0 | 104 | 98 | 7 |  |
| Precinct 13 (21) | 1179 | 2 | 0 | 2 | 2 |  |  |
