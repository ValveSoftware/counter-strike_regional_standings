### Roster Details<br />
Team Name: B8 Academy<br />
Roster: k1n, oju, r0se, segukawa, sherman<br />
Global Rank: [194](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [139]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  722.1<br />
<br />
Final Rank Value (722.1) = Starting Rank Value (737.0) + Head To Head Adjustments (-14.9)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.312[<sup>1</sup>](#table2)
- Bounty Collected: 0.204[<sup>2</sup>](#table1)
- Opponent Network: 0.001[<sup>2</sup>](#table1)
- LAN Wins: 0.206[<sup>2</sup>](#table1)

The average of these factors is 0.181<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 737.0
- 400 + ( ( 0.181 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 737.0


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent    | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                 |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            9 |      254 | 2026-11-22 | IC Prospect | W   | 1.000      | 0.298        | 0.002 (0.001)    | 0.037 (0.011)    | 1 (1.000) |    13.56 | k1n, oju, r0se, segukawa, sherman      |
|            8 |      257 | 2026-11-22 | NEVER       | W   | 1.000      | 0.298        | 0.001 (0.000)    | 0.000 (0.000)    | 1 (1.000) |     8.15 | k1n, oju, r0se, segukawa, sherman      |
|            7 |     1477 | 2026-10-15 | Banda Chuya | L   | 0.844      | -            | -                | -                | -         |   -12.61 | 1njustice, k1n, oju, segukawa, sherman |
|            6 |     1526 | 2026-10-14 | Enjoy       | L   | 0.837      | -            | -                | -                | -         |    -8.31 | 1njustice, k1n, oju, segukawa, sherman |
|            5 |     1892 | 2026-10-04 | KLG         | L   | 0.773      | -            | -                | -                | -         |   -15.34 | k1n, oju, r0se, segukawa, sherman      |
|            4 |     1906 | 2026-10-04 | Erlamand    | W   | 0.771      | 0.274        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     5.24 | k1n, oju, r0se, segukawa, sherman      |
|            3 |     3139 | 2026-09-09 | ZOTIX       | L   | 0.607      | -            | -                | -                | -         |   -12.19 | k1n, kloberg, r0se, segukawa, sherman  |
|            2 |     4232 | 2026-08-09 | LFO 7       | W   | 0.399      | 0.274        | 0.001 (0.000)    | 0.037 (0.004)    | 0 (0.000) |     3.99 | k1n, kloberg, r0se, segukawa, sherman  |
|            1 |     4241 | 2026-08-09 | winstonblue | W   | 0.398      | 0.274        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     2.60 | k1n, kloberg, r0se, segukawa, sherman  |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($2,947.03)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.01) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-22 |      1.000 | $1,983.00      | $1,983.00       |
| 2026-10-04 |      0.773 | $669.00        | $517.00         |
| 2026-08-09 |      0.399 | $1,121.00      | $447.03         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
