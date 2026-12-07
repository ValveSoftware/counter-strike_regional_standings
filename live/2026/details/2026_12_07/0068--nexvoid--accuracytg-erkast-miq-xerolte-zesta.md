### Roster Details<br />
Team Name: NEXVOID<br />
Roster: AccuracyTG, erkaSt, MiQ, xerolte, Zesta<br />
Global Rank: [68](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Asia]( ../../standings_asia_2026_12_07.md)<br />
Regional Rank: [7]( ../../standings_asia_2026_12_07.md)<br />
<br />
Final Rank Value:  1127.5<br />
<br />
Final Rank Value (1127.5) = Starting Rank Value (1231.7) + Head To Head Adjustments (-104.2)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.419[<sup>1</sup>](#table2)
- Bounty Collected: 0.356[<sup>2</sup>](#table1)
- Opponent Network: 0.101[<sup>2</sup>](#table1)
- LAN Wins: 0.910[<sup>2</sup>](#table1)

The average of these factors is 0.447<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1231.7
- 400 + ( ( 0.447 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1231.7


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent          | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                     |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           50 |      876 | 2026-10-31 | Alter Ego         | L   | 0.950      | -            | -                | -                | -         |   -19.66 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           49 |      877 | 2026-10-30 | Abyssal           | W   | 0.949      | 0.393        | 0.012 (0.005)    | 0.281 (0.105)    | 1 (0.949) |     6.77 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           48 |      913 | 2026-10-29 | FlyQuest          | L   | 0.942      | -            | -                | -                | -         |    -6.44 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           47 |      979 | 2026-10-27 | Off Chops         | W   | 0.929      | -            | -                | -                | 1 (0.929) |     5.67 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           46 |     1022 | 2026-10-26 | Ground Zero       | W   | 0.917      | 0.393        | -                | 0.196 (0.071)    | 1 (0.917) |     4.69 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           45 |     1025 | 2026-10-25 | Alter Ego         | L   | 0.915      | -            | -                | -                | -         |   -20.63 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           44 |     1113 | 2026-10-23 | Rare Atom         | L   | 0.897      | -            | -                | -                | -         |   -22.70 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           43 |     1157 | 2026-10-21 | Morningstar       | W   | 0.889      | -            | -                | -                | 1 (0.889) |     1.74 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           42 |     1190 | 2026-10-21 | Chinggis Warriors | L   | 0.885      | -            | -                | -                | -         |   -11.52 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           41 |     1247 | 2026-10-20 | Vitalem Aerem     | W   | 0.878      | -            | -                | -                | 1 (0.878) |     1.93 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           40 |     1350 | 2026-10-18 | FlyQuest          | W   | 0.864      | 0.350        | 0.067 (0.020)    | 0.550 (0.166)    | 1 (0.864) |    20.64 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           39 |     1351 | 2026-10-17 | Off Chops         | W   | 0.862      | -            | -                | -                | 1 (0.862) |     4.86 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           38 |     1393 | 2026-10-16 | FlyQuest          | L   | 0.856      | -            | -                | -                | -         |    -6.09 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           37 |     1394 | 2026-10-16 | Off Chops         | W   | 0.855      | -            | -                | -                | 1 (0.855) |     4.66 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           36 |     1485 | 2026-10-14 | Rooster           | W   | 0.842      | -            | -                | -                | 1 (0.842) |     3.10 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           35 |     1487 | 2026-10-14 | Mindfreak         | W   | 0.841      | -            | -                | -                | 1 (0.841) |     1.60 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           34 |     1606 | 2026-10-11 | Chinggis Warriors | L   | 0.816      | -            | -                | -                | -         |   -10.02 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           33 |     1663 | 2026-10-10 | 5star             | L   | 0.810      | -            | -                | -                | -         |   -13.19 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           32 |     1764 | 2026-10-08 | The Huns          | W   | 0.797      | 0.284        | 0.071 (0.016)    | 0.338 (0.077)    | -         |     6.15 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           31 |     1951 | 2026-10-03 | The Huns          | L   | 0.763      | -            | -                | -                | -         |   -18.33 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           30 |     2040 | 2026-10-02 | the ONE           | W   | 0.757      | -            | -                | -                | -         |     0.55 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           29 |     2045 | 2026-10-01 | Chinggis Warriors | L   | 0.756      | -            | -                | -                | -         |   -10.50 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           28 |     2138 | 2026-09-29 | Space             | W   | 0.742      | -            | -                | -                | -         |     0.31 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           27 |     2158 | 2026-09-29 | Lynn Vision       | W   | 0.739      | 0.333        | 0.101 (0.025)    | 0.439 (0.108)    | -         |    12.99 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           26 |     2198 | 2026-09-28 | The Huns          | W   | 0.732      | 0.333        | 0.071 (0.017)    | 0.338 (0.083)    | -         |     5.47 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           25 |     2240 | 2026-09-27 | Lynn Vision       | L   | 0.725      | -            | -                | -                | -         |   -10.02 | AccuracyTG, Diesen, erkaSt, xerolte, Zesta |
|           24 |     2384 | 2026-09-25 | Legion            | W   | 0.712      | -            | -                | -                | -         |     0.89 | AccuracyTG, Diesen, erkaSt, xerolte, Zesta |
|           23 |     2529 | 2026-09-23 | Just Swing        | W   | 0.698      | -            | -                | -                | -         |     1.40 | AccuracyTG, Diesen, erkaSt, xerolte, Zesta |
|           22 |     2601 | 2026-09-22 | bLight blue       | W   | 0.692      | -            | -                | -                | -         |     0.36 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           21 |     3109 | 2026-09-10 | TYLOO             | L   | 0.611      | -            | -                | -                | -         |    -9.62 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           20 |     3119 | 2026-09-10 | 5star             | W   | 0.611      | 0.624        | 0.074 (0.028)    | 0.268 (0.102)    | -         |     8.91 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           19 |     3165 | 2026-09-09 | TYLOO             | L   | 0.605      | -            | -                | -                | -         |    -9.61 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           18 |     3185 | 2026-09-09 | 5star             | W   | 0.604      | 0.624        | 0.074 (0.028)    | 0.268 (0.101)    | -         |     8.44 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           17 |     3454 | 2026-09-03 | Chinggis Warriors | L   | 0.563      | -            | -                | -                | -         |    -7.87 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           16 |     3487 | 2026-09-02 | Lynn Vision       | L   | 0.557      | -            | -                | -                | -         |    -8.09 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           15 |     3491 | 2026-09-02 | FlyQuest          | L   | 0.556      | -            | -                | -                | -         |    -4.40 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           14 |     3496 | 2026-09-01 | Kaleido           | W   | 0.556      | 0.769        | -                | 0.258 (0.110)    | -         |     1.07 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           13 |     3511 | 2026-09-01 | Rare Atom         | W   | 0.552      | -            | -                | -                | -         |     3.30 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           12 |     3517 | 2026-09-01 | 5star             | L   | 0.551      | -            | -                | -                | -         |   -10.98 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           11 |     3557 | 2026-08-31 | Just Swing        | W   | 0.544      | 0.769        | -                | 0.217 (0.091)    | -         |     0.95 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|           10 |     3604 | 2026-08-30 | Rare Atom         | W   | 0.538      | -            | -                | -                | -         |     2.91 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|            9 |     3708 | 2026-08-28 | Chinggis Warriors | W   | 0.525      | -            | -                | -                | -         |     0.47 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|            8 |     3800 | 2026-08-26 | Alter Ego         | W   | 0.512      | -            | -                | -                | -         |     3.66 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|            7 |     3854 | 2026-08-25 | The KnockoutX     | W   | 0.505      | -            | -                | -                | -         |     0.34 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|            6 |     3893 | 2026-08-24 | Chinggis Warriors | W   | 0.497      | -            | -                | -                | -         |     0.42 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|            5 |     3917 | 2026-08-23 | Kaleido           | L   | 0.490      | -            | -                | -                | -         |   -14.61 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|            4 |     3934 | 2026-08-22 | Alter Ego         | L   | 0.485      | -            | -                | -                | -         |   -12.52 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|            3 |     4760 | 2026-07-25 | The Huns          | W   | 0.297      | 0.281        | 0.071 (0.006)    | -                | -         |     2.36 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|            2 |     4799 | 2026-07-24 | The Huns          | W   | 0.290      | 0.281        | 0.071 (0.006)    | -                | -         |     2.29 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |
|            1 |     4827 | 2026-07-23 | 5star             | W   | 0.283      | 0.281        | 0.074 (0.006)    | -                | -         |     3.63 | AccuracyTG, erkaSt, MiQ, xerolte, Zesta    |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($19,434.96)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.04) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-10-31 |      0.956 | $4,266.00      | $4,077.81       |
| 2026-10-24 |      0.904 | $900.00        | $813.19         |
| 2026-10-18 |      0.864 | $7,641.00      | $6,598.25       |
| 2026-10-11 |      0.817 | $375.00        | $306.46         |
| 2026-10-04 |      0.771 | $1,000.00      | $770.75         |
| 2026-09-29 |      0.739 | $5,000.00      | $3,693.80       |
| 2026-09-01 |      0.552 | $5,000.00      | $2,760.22       |
| 2026-07-25 |      0.297 | $1,395.00      | $414.49         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
