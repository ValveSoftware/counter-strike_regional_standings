### Roster Details<br />
Team Name: Iowa Stormboar<br />
Roster: aelor, H0NeST, Scorchyy, TyRa, Valter0k<br />
Global Rank: [176](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [30]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  752.6<br />
<br />
Final Rank Value (752.6) = Starting Rank Value (753.3) + Head To Head Adjustments (-0.7)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.332[<sup>1</sup>](#table2)
- Bounty Collected: 0.268[<sup>2</sup>](#table1)
- Opponent Network: 0.055[<sup>2</sup>](#table1)
- LAN Wins: 0.103[<sup>2</sup>](#table1)

The average of these factors is 0.190<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 753.3
- 400 + ( ( 0.190 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 753.3


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent        | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                       |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           21 |      402 | 2026-11-15 | Voca            | L   | 1.000      | -            | -                | -                | -         |    -3.06 | aelor, H0NeST, mds, nico1ajus, Valter0k      |
|           20 |      429 | 2026-11-14 | It's a Secret   | W   | 1.000      | 0.396        | 0.002 (0.001)    | -                | 1 (1.000) |     6.71 | aelor, H0NeST, mds, nico1ajus, Valter0k      |
|           19 |     1324 | 2026-10-18 | EMPIRE          | L   | 0.867      | -            | -                | -                | -         |   -17.39 | aelor, H0NeST, Maxuel, T0rby, Valter0k       |
|           18 |     1553 | 2026-10-12 | Overtake Sector | L   | 0.828      | -            | -                | -                | -         |   -13.69 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |
|           17 |     1578 | 2026-10-11 | DETONATE        | W   | 0.822      | 0.363        | 0.004 (0.001)    | 0.201 (0.060)    | 0 (0.000) |     9.72 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |
|           16 |     1608 | 2026-10-10 | Zomblers        | L   | 0.815      | -            | -                | -                | -         |   -16.88 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |
|           15 |     1715 | 2026-10-08 | regain          | W   | 0.802      | 0.363        | 0.007 (0.002)    | 0.329 (0.096)    | 0 (0.000) |    11.47 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |
|           14 |     1772 | 2026-10-07 | Wanted Goons    | W   | 0.795      | 0.363        | 0.000 (0.000)    | 0.125 (0.036)    | 0 (0.000) |     5.86 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |
|           13 |     2331 | 2026-09-25 | FarmVille       | L   | 0.715      | -            | -                | -                | -         |   -14.86 | aelor, H0NeST, jsfeltner, Scorchyy, Valter0k |
|           12 |     2341 | 2026-09-25 | Addice          | W   | 0.714      | 0.333        | -                | 0.050 (0.012)    | 0 (0.000) |     3.91 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |
|           11 |     2489 | 2026-09-23 | Marsborne       | L   | 0.701      | -            | -                | -                | -         |    -8.47 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |
|           10 |     2558 | 2026-09-22 | Wanted Goons    | W   | 0.695      | 0.363        | 0.000 (0.000)    | 0.125 (0.032)    | 0 (0.000) |     4.99 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |
|            9 |     2649 | 2026-09-20 | Marsborne       | L   | 0.681      | -            | -                | -                | -         |    -8.62 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |
|            8 |     2765 | 2026-09-17 | FarmVille       | W   | 0.662      | 0.333        | 0.003 (0.001)    | 0.150 (0.033)    | 0 (0.000) |     6.61 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |
|            7 |     2973 | 2026-09-12 | Marsborne       | W   | 0.627      | 0.333        | 0.031 (0.007)    | 0.518 (0.108)    | 0 (0.000) |    11.98 | aelor, H0NeST, jsfeltner, TyRa, Valter0k     |
|            6 |     3012 | 2026-09-11 | SportsBetExpert | L   | 0.622      | -            | -                | -                | -         |    -3.18 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |
|            5 |     3130 | 2026-09-09 | Overtake Sector | W   | 0.608      | 0.333        | 0.021 (0.004)    | 0.379 (0.077)    | 0 (0.000) |     8.87 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |
|            4 |     3268 | 2026-09-06 | Beyond Limits   | W   | 0.587      | -            | -                | -                | 0 (0.000) |     4.20 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |
|            3 |     3315 | 2026-09-05 | SportsBetExpert | L   | 0.582      | -            | -                | -                | -         |    -2.93 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |
|            2 |     3359 | 2026-09-04 | Wanted Goons    | W   | 0.575      | 0.333        | 0.000 (0.000)    | 0.125 (0.024)    | -         |     5.58 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |
|            1 |     3414 | 2026-09-03 | Overtake Sector | W   | 0.568      | 0.333        | 0.021 (0.004)    | 0.379 (0.072)    | -         |     8.48 | aelor, H0NeST, Scorchyy, TyRa, Valter0k      |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($4,635.54)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.01) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-15 |      1.000 | $3,000.00      | $3,000.00       |
| 2026-10-18 |      0.868 | $63.00         | $54.70          |
| 2026-10-14 |      0.842 | $1,500.00      | $1,263.26       |
| 2026-09-13 |      0.635 | $500.00        | $317.59         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
