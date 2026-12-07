### Roster Details<br />
Team Name: ex-Arcade<br />
Roster: 74LOR, Kras, Mechanical, N1ghtraid<br />
Global Rank: [304](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Asia]( ../../standings_asia_2026_12_07.md)<br />
Regional Rank: [36]( ../../standings_asia_2026_12_07.md)<br />
<br />
Final Rank Value:  543.1<br />
<br />
Final Rank Value (543.1) = Starting Rank Value (510.3) + Head To Head Adjustments (32.8)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.203[<sup>2</sup>](#table1)
- Opponent Network: 0.009[<sup>2</sup>](#table1)
- LAN Wins: 0.025[<sup>2</sup>](#table1)

The average of these factors is 0.059<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 510.3
- 400 + ( ( 0.059 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 510.3


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent       | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                         |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           17 |     2402 | 2026-09-25 | Abyssal        | L   | 0.711      | -            | -                | -                | -         |    -1.99 | 74LOR, foggers, Kras, Mechanical, N1ghtraid    |
|           16 |     2474 | 2026-09-24 | MARKandLARRY   | W   | 0.704      | 0.278        | 0.002 (0.000)    | 0.060 (0.012)    | 0 (0.000) |    12.70 | 74LOR, foggers, Kras, Mechanical, N1ghtraid    |
|           15 |     2551 | 2026-09-23 | Off Chops      | L   | 0.697      | -            | -                | -                | -         |    -2.76 | 74LOR, foggers, Kras, Mechanical, N1ghtraid    |
|           14 |     2622 | 2026-09-22 | Fruju          | W   | 0.690      | 0.278        | 0.000 (0.000)    | 0.030 (0.006)    | 0 (0.000) |     9.77 | 74LOR, foggers, Kras, Mechanical, N1ghtraid    |
|           13 |     3068 | 2026-09-10 | madlikewizards | L   | 0.616      | -            | -                | -                | -         |   -10.96 | 74LOR, Kras, Mechanical, N1ghtraid, Winnieeeee |
|           12 |     3250 | 2026-09-06 | Staqued        | W   | 0.589      | 0.250        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     5.83 | 74LOR, Kras, Mechanical, N1ghtraid, Winnieeeee |
|           11 |     3409 | 2026-09-04 | 5dads          | L   | 0.570      | -            | -                | -                | -         |    -7.44 | 74LOR, Kras, Mechanical, N1ghtraid, Winnieeeee |
|           10 |     3558 | 2026-08-31 | Ground Zero    | L   | 0.544      | -            | -                | -                | -         |    -2.41 | 74LOR, Jynx, Kras, Mechanical, N1ghtraid       |
|            9 |     3623 | 2026-08-30 | Rooster        | W   | 0.537      | 0.278        | 0.005 (0.001)    | 0.235 (0.035)    | 0 (0.000) |    13.78 | 74LOR, Jynx, Kras, Mechanical, N1ghtraid       |
|            8 |     3672 | 2026-08-29 | Mindfreak      | W   | 0.531      | 0.278        | 0.001 (0.000)    | 0.152 (0.022)    | 0 (0.000) |    12.82 | Jynx, Kras, Mechanical, N1ghtraid, RoyaL       |
|            7 |     3814 | 2026-08-26 | Mindfreak      | L   | 0.511      | -            | -                | -                | -         |    -3.65 | 74LOR, Kras, Mechanical, N1ghtraid, Winnieeeee |
|            6 |     4354 | 2026-08-07 | Abyssal        | L   | 0.384      | -            | -                | -                | -         |    -0.95 | 74LOR, Kras, Mechanical, N1ghtraid, Winnieeeee |
|            5 |     4384 | 2026-08-06 | BGNS Orange    | W   | 0.378      | 0.305        | 0.000 (0.000)    | 0.030 (0.003)    | 0 (0.000) |     6.32 | 74LOR, Kras, Mechanical, N1ghtraid, Winnieeeee |
|            4 |     4404 | 2026-08-05 | Abyssal        | L   | 0.371      | -            | -                | -                | -         |    -0.86 | 74LOR, Kras, Mechanical, N1ghtraid, Winnieeeee |
|            3 |     4972 | 2026-07-17 | Ground Zero    | L   | 0.244      | -            | -                | -                | -         |    -1.03 | 74LOR, Kras, Mechanical, N1ghtraid, Winnieeeee |
|            2 |     4980 | 2026-07-17 | LFO 8          | W   | 0.243      | 0.316        | 0.000 (0.000)    | 0.121 (0.009)    | 1 (0.243) |     4.63 | 74LOR, Kras, Mechanical, N1ghtraid, Winnieeeee |
|            1 |     4983 | 2026-07-17 | Ground Zero    | L   | 0.243      | -            | -                | -                | -         |    -1.01 | 74LOR, Kras, Mechanical, N1ghtraid, Winnieeeee |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
