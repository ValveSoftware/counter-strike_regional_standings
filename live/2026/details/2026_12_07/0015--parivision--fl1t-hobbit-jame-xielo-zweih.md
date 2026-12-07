### Roster Details<br />
Team Name: PARIVISION<br />
Roster: FL1T, HObbit, Jame, xiELO, zweih<br />
Global Rank: [15](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [13]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  1566.6<br />
<br />
Final Rank Value (1566.6) = Starting Rank Value (1660.3) + Head To Head Adjustments (-93.7)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.756[<sup>1</sup>](#table2)
- Bounty Collected: 0.653[<sup>2</sup>](#table1)
- Opponent Network: 0.334[<sup>2</sup>](#table1)
- LAN Wins: 0.965[<sup>2</sup>](#table1)

The average of these factors is 0.677<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1660.3
- 400 + ( ( 0.677 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1660.3


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent      | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                 |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           43 |      100 | 2026-11-30 | 100 Thieves   | L   | 1.000      | -            | -                | -                | -         |   -18.21 | FL1T, HObbit, Jame, xiELO, zweih       |
|           42 |      123 | 2026-11-29 | Imperial      | W   | 1.000      | 0.477        | -                | 0.635 (0.303)    | 1 (1.000) |     7.09 | FL1T, HObbit, Jame, xiELO, zweih       |
|           41 |      144 | 2026-11-28 | FlyQuest      | L   | 1.000      | -            | -                | -                | -         |   -21.88 | FL1T, HObbit, Jame, xiELO, zweih       |
|           40 |      158 | 2026-11-28 | Natus Vincere | L   | 1.000      | -            | -                | -                | -         |    -8.36 | FL1T, HObbit, Jame, xiELO, zweih       |
|           39 |      201 | 2026-11-26 | Lynn Vision   | W   | 1.000      | -            | -                | -                | 1 (1.000) |     4.93 | FL1T, HObbit, Jame, xiELO, zweih       |
|           38 |      216 | 2026-11-25 | FaZe          | W   | 1.000      | 0.417        | 0.193 (0.080)    | -                | 1 (1.000) |     8.12 | FL1T, HObbit, Jame, xiELO, zweih       |
|           37 |      225 | 2026-11-24 | FlyQuest      | L   | 1.000      | -            | -                | -                | -         |   -23.56 | FL1T, HObbit, Jame, xiELO, zweih       |
|           36 |      234 | 2026-11-23 | DENDELE       | W   | 1.000      | -            | -                | -                | 1 (1.000) |     7.22 | FL1T, HObbit, Jame, xiELO, zweih       |
|           35 |      377 | 2026-11-16 | HEROIC        | L   | 1.000      | -            | -                | -                | -         |   -20.67 | FL1T, HObbit, Jame, xiELO, zweih       |
|           34 |      392 | 2026-11-15 | 100 Thieves   | L   | 1.000      | -            | -                | -                | -         |   -21.40 | FL1T, HObbit, Jame, xiELO, zweih       |
|           33 |      410 | 2026-11-15 | 33            | W   | 1.000      | -            | -                | -                | -         |     1.10 | FL1T, HObbit, Jame, xiELO, zweih       |
|           32 |      701 | 2026-11-06 | Natus Vincere | L   | 0.990      | -            | -                | -                | -         |   -10.75 | FL1T, HObbit, Jame, xiELO, zweih       |
|           31 |      750 | 2026-11-04 | MOUZ          | L   | 0.977      | -            | -                | -                | -         |    -4.70 | FL1T, HObbit, Jame, xiELO, zweih       |
|           30 |      791 | 2026-11-02 | Liquid        | W   | 0.969      | 1.000        | 0.309 (0.299)    | 0.645 (0.624)    | 1 (0.969) |    10.86 | FL1T, HObbit, Jame, xiELO, zweih       |
|           29 |      804 | 2026-11-02 | G2            | W   | 0.963      | 1.000        | 0.632 (0.608)    | 0.372 (0.358)    | 1 (0.963) |    13.41 | FL1T, HObbit, Jame, xiELO, zweih       |
|           28 |     1132 | 2026-10-22 | The MongolZ   | L   | 0.892      | -            | -                | -                | -         |   -11.17 | FL1T, HObbit, Jame, xiELO, zweih       |
|           27 |     1183 | 2026-10-21 | BIG           | W   | 0.886      | 0.500        | 0.175 (0.078)    | 0.475 (0.210)    | 1 (0.886) |     8.57 | FL1T, HObbit, Jame, xiELO, zweih       |
|           26 |     1219 | 2026-10-20 | fnatic        | W   | 0.880      | 0.500        | -                | 0.737 (0.324)    | 1 (0.880) |     6.54 | FL1T, HObbit, Jame, xiELO, zweih       |
|           25 |     1277 | 2026-10-19 | magic         | W   | 0.873      | 0.500        | 0.173 (0.075)    | 0.647 (0.282)    | 1 (0.873) |     3.19 | FL1T, HObbit, Jame, xiELO, zweih       |
|           24 |     1455 | 2026-10-15 | BETBOOM       | L   | 0.846      | -            | -                | -                | -         |    -7.13 | FL1T, HObbit, Jame, xiELO, zweih       |
|           23 |     1502 | 2026-10-14 | Legacy        | L   | 0.839      | -            | -                | -                | -         |   -13.53 | FL1T, HObbit, Jame, xiELO, zweih       |
|           22 |     1702 | 2026-10-09 | Vitality      | L   | 0.804      | -            | -                | -                | -         |    -5.71 | FL1T, HObbit, Jame, xiELO, zweih       |
|           21 |     1805 | 2026-10-07 | Natus Vincere | W   | 0.792      | 1.000        | 0.578 (0.458)    | 0.418 (0.331)    | 1 (0.792) |    16.17 | FL1T, HObbit, Jame, xiELO, zweih       |
|           20 |     1863 | 2026-10-06 | G2            | W   | 0.785      | 1.000        | 0.632 (0.496)    | 0.372 (0.292)    | -         |    13.26 | FL1T, HObbit, Jame, xiELO, zweih       |
|           19 |     1879 | 2026-10-05 | FURIA         | L   | 0.777      | -            | -                | -                | -         |    -4.33 | FL1T, HObbit, Jame, xiELO, zweih       |
|           18 |     1909 | 2026-10-04 | Spirit        | L   | 0.771      | -            | -                | -                | -         |    -4.97 | FL1T, HObbit, Jame, xiELO, zweih       |
|           17 |     1947 | 2026-10-03 | Legacy        | W   | 0.764      | 1.000        | 0.893 (0.682)    | 0.275 (0.210)    | -         |    13.64 | FL1T, HObbit, Jame, xiELO, zweih       |
|           16 |     3126 | 2026-09-10 | magic         | L   | 0.610      | -            | -                | -                | -         |   -17.02 | FL1T, Jame, slaxejezzz, xiELO, zweih   |
|           15 |     3166 | 2026-09-09 | FURIA         | L   | 0.605      | -            | -                | -                | -         |    -2.97 | FL1T, Jame, slaxejezzz, xiELO, zweih   |
|           14 |     3216 | 2026-09-08 | TYLOO         | W   | 0.598      | 1.000        | 0.154 (0.092)    | -                | -         |     1.25 | FL1T, Jame, slaxejezzz, xiELO, zweih   |
|           13 |     4084 | 2026-08-16 | MOUZ          | L   | 0.445      | -            | -                | -                | -         |    -1.99 | FL1T, Jame, slaxejezzz, xiELO, zweih   |
|           12 |     4142 | 2026-08-14 | 100 Thieves   | W   | 0.433      | 1.000        | 0.153 (0.066)    | 0.928 (0.401)    | -         |     3.93 | FL1T, Jame, slaxejezzz, xiELO, zweih   |
|           11 |     4201 | 2026-08-12 | B8            | L   | 0.418      | -            | -                | -                | -         |    -9.70 | FL1T, Jame, slaxejezzz, xiELO, zweih   |
|           10 |     5086 | 2026-07-12 | 9z            | L   | 0.211      | -            | -                | -                | -         |    -5.75 | HObbit, Jame, slaxejezzz, xiELO, zweih |
|            9 |     5096 | 2026-07-11 | FaZe          | W   | 0.206      | -            | -                | -                | -         |     1.53 | HObbit, Jame, slaxejezzz, xiELO, zweih |
|            8 |     5118 | 2026-07-10 | BIG           | W   | 0.197      | -            | -                | -                | -         |     1.92 | HObbit, Jame, slaxejezzz, xiELO, zweih |
|            7 |     5199 | 2026-07-04 | MIBR          | W   | 0.157      | -            | -                | -                | -         |     1.47 | HObbit, Jame, slaxejezzz, xiELO, zweih |
|            6 |     5217 | 2026-07-03 | Lynn Vision   | W   | 0.150      | -            | -                | -                | -         |     0.42 | HObbit, Jame, slaxejezzz, xiELO, zweih |
|            5 |     5233 | 2026-07-02 | TYLOO         | L   | 0.144      | -            | -                | -                | -         |    -4.29 | HObbit, Jame, slaxejezzz, xiELO, zweih |
|            4 |     5249 | 2026-07-01 | Alliance      | W   | 0.138      | -            | -                | -                | -         |     0.48 | HObbit, Jame, slaxejezzz, xiELO, zweih |
|            3 |     5549 | 2026-06-13 | Legacy        | L   | 0.019      | -            | -                | -                | -         |    -0.34 | BELCHONOKK, Jame, nota, xiELO, zweih   |
|            2 |     5610 | 2026-06-12 | Luminosity    | L   | 0.011      | -            | -                | -                | -         |    -0.30 | BELCHONOKK, Jame, nota, xiELO, zweih   |
|            1 |     5637 | 2026-06-11 | 9z            | L   | 0.004      | -            | -                | -                | -         |    -0.11 | BELCHONOKK, Jame, nota, xiELO, zweih   |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($224,810.33)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.48) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-12-01 |      1.000 | $10,000.00     | $10,000.00      |
| 2026-11-08 |      1.000 | $87,500.00     | $87,500.00      |
| 2026-10-22 |      0.892 | $17,500.00     | $15,616.72      |
| 2026-10-18 |      0.867 | $20,000.00     | $17,335.41      |
| 2026-10-11 |      0.819 | $50,000.00     | $40,958.39      |
| 2026-09-13 |      0.631 | $20,000.00     | $12,618.19      |
| 2026-08-23 |      0.492 | $20,000.00     | $9,842.44       |
| 2026-07-12 |      0.211 | $140,000.00    | $29,489.71      |
| 2026-06-21 |      0.072 | $20,000.00     | $1,449.47       |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
