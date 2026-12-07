### Roster Details<br />
Team Name: BC.Game<br />
Roster: asap, Magisk, mzinho, s1mple, Senzu<br />
Global Rank: [53](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Asia]( ../../standings_asia_2026_12_07.md)<br />
Regional Rank: [4]( ../../standings_asia_2026_12_07.md)<br />
<br />
Final Rank Value:  1231.4<br />
<br />
Final Rank Value (1231.4) = Starting Rank Value (1269.4) + Head To Head Adjustments (-38.1)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.380[<sup>1</sup>](#table2)
- Bounty Collected: 0.405[<sup>2</sup>](#table1)
- Opponent Network: 0.210[<sup>2</sup>](#table1)
- LAN Wins: 0.872[<sup>2</sup>](#table1)

The average of these factors is 0.467<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1269.4
- 400 + ( ( 0.467 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1269.4


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent          | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                    |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           33 |      210 | 2026-11-25 | Chinggis Warriors | L   | 1.000      | -            | -                | -                | -         |   -16.76 | asap, Magisk, mzinho, s1mple, Senzu       |
|           32 |      223 | 2026-11-24 | FaZe              | L   | 1.000      | -            | -                | -                | -         |    -9.24 | asap, Magisk, mzinho, s1mple, Senzu       |
|           31 |      235 | 2026-11-23 | Liquid            | L   | 1.000      | -            | -                | -                | -         |    -5.12 | asap, Magisk, mzinho, s1mple, Senzu       |
|           30 |      882 | 2026-10-30 | OG                | L   | 0.947      | -            | -                | -                | -         |   -27.80 | asap, Magisk, mzinho, s1mple, Senzu       |
|           29 |      886 | 2026-10-30 | Metizport         | L   | 0.947      | -            | -                | -                | -         |   -17.71 | asap, Magisk, mzinho, s1mple, Senzu       |
|           28 |      898 | 2026-10-30 | OG                | W   | 0.946      | -            | -                | -                | 1 (0.946) |     1.59 | asap, Magisk, mzinho, s1mple, Senzu       |
|           27 |     1127 | 2026-10-22 | JiJieHao          | L   | 0.893      | -            | -                | -                | -         |   -11.56 | asap, Magisk, mzinho, s1mple, Senzu       |
|           26 |     1144 | 2026-10-22 | FaZe              | W   | 0.892      | 0.407        | 0.193 (0.070)    | 0.396 (0.144)    | 1 (0.892) |    19.57 | asap, Magisk, mzinho, s1mple, Senzu       |
|           25 |     1160 | 2026-10-21 | Eternal Fire      | L   | 0.887      | -            | -                | -                | -         |   -10.10 | asap, Magisk, mzinho, s1mple, Senzu       |
|           24 |     1191 | 2026-10-21 | Nexus             | W   | 0.885      | 0.407        | 0.021 (0.007)    | 0.851 (0.307)    | 1 (0.885) |     9.96 | asap, Magisk, mzinho, s1mple, Senzu       |
|           23 |     1253 | 2026-10-20 | BBL               | W   | 0.878      | 0.407        | 0.025 (0.009)    | 0.774 (0.277)    | 1 (0.878) |    13.91 | asap, Magisk, mzinho, s1mple, Senzu       |
|           22 |     1295 | 2026-10-19 | WBT               | W   | 0.871      | 0.407        | 0.032 (0.011)    | 0.489 (0.173)    | 1 (0.871) |     9.19 | asap, Magisk, mzinho, s1mple, Senzu       |
|           21 |     1314 | 2026-10-19 | Drama             | W   | 0.870      | 0.407        | -                | 0.643 (0.228)    | 1 (0.870) |     1.25 | asap, Magisk, mzinho, s1mple, Senzu       |
|           20 |     1450 | 2026-10-15 | MIBR              | L   | 0.846      | -            | -                | -                | -         |    -6.06 | asap, Magisk, mzinho, s1mple, Senzu       |
|           19 |     1461 | 2026-10-15 | HEROIC            | L   | 0.845      | -            | -                | -                | -         |    -5.43 | asap, Magisk, mzinho, s1mple, Senzu       |
|           18 |     1468 | 2026-10-15 | MIBR              | W   | 0.845      | 0.477        | 0.284 (0.115)    | 0.479 (0.193)    | 1 (0.845) |    20.67 | asap, Magisk, mzinho, s1mple, Senzu       |
|           17 |     1946 | 2026-10-03 | BBL               | L   | 0.764      | -            | -                | -                | -         |   -11.37 | asap, Magisk, mzinho, s1mple, Senzu       |
|           16 |     1972 | 2026-10-02 | Sashi             | W   | 0.759      | 0.371        | 0.024 (0.007)    | -                | 1 (0.759) |     4.05 | asap, Magisk, mzinho, s1mple, Senzu       |
|           15 |     1988 | 2026-10-02 | BASEMENT BOYS     | W   | 0.759      | 0.371        | -                | 0.624 (0.175)    | 1 (0.759) |     5.23 | asap, Magisk, mzinho, s1mple, Senzu       |
|           14 |     2001 | 2026-10-02 | Voca              | W   | 0.758      | 0.371        | 0.039 (0.011)    | -                | 1 (0.758) |     9.31 | asap, Magisk, mzinho, s1mple, Senzu       |
|           13 |     2012 | 2026-10-02 | Prestige          | L   | 0.758      | -            | -                | -                | -         |   -21.59 | asap, Magisk, mzinho, s1mple, Senzu       |
|           12 |     2036 | 2026-10-02 | Glitch            | W   | 0.758      | -            | -                | -                | -         |     0.51 | asap, Magisk, mzinho, s1mple, Senzu       |
|           11 |     3379 | 2026-09-04 | FOKUS             | L   | 0.573      | -            | -                | -                | -         |   -11.24 | electroNic, Magisk, mzinho, s1mple, Senzu |
|           10 |     3397 | 2026-09-04 | GenOne            | W   | 0.572      | 0.624        | 0.031 (0.011)    | 0.619 (0.221)    | -         |     4.63 | electroNic, Magisk, mzinho, s1mple, Senzu |
|            9 |     4237 | 2026-08-09 | 100 Thieves       | L   | 0.398      | -            | -                | -                | -         |    -3.23 | electroNic, Magisk, mzinho, s1mple, Senzu |
|            8 |     4258 | 2026-08-09 | OG                | W   | 0.397      | -            | -                | -                | -         |     0.63 | electroNic, Magisk, mzinho, s1mple, Senzu |
|            7 |     4335 | 2026-08-07 | 1win              | W   | 0.385      | 0.818        | 0.302 (0.095)    | 0.600 (0.189)    | -         |     9.85 | electroNic, Magisk, mzinho, s1mple, Senzu |
|            6 |     4353 | 2026-08-07 | BASEMENT BOYS     | W   | 0.384      | 0.818        | 0.008 (0.002)    | 0.624 (0.196)    | -         |     3.30 | electroNic, Magisk, mzinho, s1mple, Senzu |
|            5 |     4507 | 2026-08-01 | ex-ENCE           | W   | 0.346      | -            | -                | -                | -         |     2.64 | electroNic, Magisk, mzinho, s1mple, Senzu |
|            4 |     4519 | 2026-08-01 | SINQU             | W   | 0.345      | -            | -                | -                | -         |     0.51 | electroNic, Magisk, mzinho, s1mple, Senzu |
|            3 |     4550 | 2026-07-31 | Trainwrecks       | W   | 0.338      | -            | -                | -                | -         |     0.09 | electroNic, Magisk, mzinho, s1mple, Senzu |
|            2 |     4558 | 2026-07-31 | HAVU              | W   | 0.337      | -            | -                | -                | -         |     2.09 | electroNic, Magisk, mzinho, s1mple, Senzu |
|            1 |     4564 | 2026-07-31 | ROUNDS            | W   | 0.337      | -            | -                | -                | -         |     0.16 | electroNic, Magisk, mzinho, s1mple, Senzu |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($11,081.59)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.02) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-10-23 |      0.900 | $3,500.00      | $3,151.23       |
| 2026-10-17 |      0.860 | $1,500.00      | $1,289.63       |
| 2026-10-03 |      0.766 | $750.00        | $574.71         |
| 2026-08-09 |      0.399 | $7,750.00      | $3,095.56       |
| 2026-08-01 |      0.346 | $8,582.00      | $2,970.46       |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
