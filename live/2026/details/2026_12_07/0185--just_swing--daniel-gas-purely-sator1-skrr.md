### Roster Details<br />
Team Name: Just Swing<br />
Roster: Daniel, gas, Purely, sATOR1, skrr<br />
Global Rank: [185](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Asia]( ../../standings_asia_2026_12_07.md)<br />
Regional Rank: [19]( ../../standings_asia_2026_12_07.md)<br />
<br />
Final Rank Value:  734.0<br />
<br />
Final Rank Value (734.0) = Starting Rank Value (674.0) + Head To Head Adjustments (60.0)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.305[<sup>1</sup>](#table2)
- Bounty Collected: 0.248[<sup>2</sup>](#table1)
- Opponent Network: 0.035[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.147<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 674.0
- 400 + ( ( 0.147 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 674.0


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent          | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                            |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           19 |     1544 | 2026-10-13 | Alter Ego         | L   | 0.832      | -            | -                | -                | -         |    -4.49 | Daniel, gas, Purely, sATOR1, skrr |
|           18 |     1570 | 2026-10-12 | Lynn Vision       | L   | 0.825      | -            | -                | -                | -         |    -1.46 | Daniel, gas, Purely, sATOR1, skrr |
|           17 |     1645 | 2026-10-10 | Kaleido           | W   | 0.812      | 0.333        | 0.003 (0.001)    | 0.258 (0.070)    | 0 (0.000) |    14.30 | Daniel, gas, Purely, sATOR1, skrr |
|           16 |     1743 | 2026-10-08 | Rare Atom         | W   | 0.799      | 0.333        | 0.012 (0.003)    | 0.382 (0.102)    | 0 (0.000) |    20.02 | Daniel, gas, Purely, sATOR1, skrr |
|           15 |     1818 | 2026-10-07 | BORING PLAYERS    | W   | 0.792      | 0.333        | 0.000 (0.000)    | 0.029 (0.008)    | 0 (0.000) |     3.83 | Daniel, gas, Purely, sATOR1, skrr |
|           14 |     2389 | 2026-09-25 | Kaleido           | L   | 0.711      | -            | -                | -                | -         |   -10.04 | Daniel, gas, Purely, sATOR1, skrr |
|           13 |     2403 | 2026-09-25 | Rare Atom         | L   | 0.710      | -            | -                | -                | -         |    -4.61 | gas, Pupu, Purely, sATOR1, skrr   |
|           12 |     2459 | 2026-09-24 | Haunted House     | W   | 0.705      | 0.333        | 0.000 (0.000)    | 0.026 (0.006)    | 0 (0.000) |     3.36 | Daniel, gas, Purely, sATOR1, skrr |
|           11 |     2529 | 2026-09-23 | NEXVOID           | L   | 0.698      | -            | -                | -                | -         |    -1.40 | Daniel, gas, Purely, sATOR1, skrr |
|           10 |     2605 | 2026-09-22 | the ONE           | W   | 0.692      | 0.333        | 0.000 (0.000)    | 0.028 (0.006)    | 0 (0.000) |     5.97 | Daniel, gas, Purely, sATOR1, skrr |
|            9 |     3514 | 2026-09-01 | Chinggis Warriors | L   | 0.552      | -            | -                | -                | -         |    -0.87 | gas, Purely, qqGOD, sATOR1, skrr  |
|            8 |     3548 | 2026-08-31 | Rare Atom         | L   | 0.545      | -            | -                | -                | -         |    -3.74 | gas, Purely, qqGOD, sATOR1, skrr  |
|            7 |     3557 | 2026-08-31 | NEXVOID           | L   | 0.544      | -            | -                | -                | -         |    -0.95 | gas, Purely, qqGOD, sATOR1, skrr  |
|            6 |     3597 | 2026-08-30 | Alter Ego         | W   | 0.539      | 0.333        | 0.021 (0.004)    | 0.358 (0.064)    | 0 (0.000) |    14.30 | gas, Purely, qqGOD, sATOR1, skrr  |
|            5 |     3662 | 2026-08-29 | Chinggis Warriors | W   | 0.532      | 0.333        | 0.000 (0.000)    | 0.037 (0.007)    | 0 (0.000) |     5.83 | gas, Purely, qqGOD, sATOR1, skrr  |
|            4 |     3711 | 2026-08-28 | Vitalem Aerem     | W   | 0.525      | 0.333        | 0.003 (0.001)    | 0.194 (0.034)    | 0 (0.000) |     8.98 | gas, Purely, qqGOD, sATOR1, skrr  |
|            3 |     3756 | 2026-08-27 | The KnockoutX     | W   | 0.518      | 0.333        | 0.000 (0.000)    | 0.077 (0.013)    | 0 (0.000) |     4.99 | gas, Purely, qqGOD, sATOR1, skrr  |
|            2 |     3808 | 2026-08-26 | Rare Atom         | L   | 0.511      | -            | -                | -                | -         |    -3.29 | gas, Purely, qqGOD, sATOR1, skrr  |
|            1 |     3855 | 2026-08-25 | Kaleido           | W   | 0.505      | 0.333        | 0.003 (0.001)    | 0.258 (0.043)    | 0 (0.000) |     9.26 | gas, Purely, qqGOD, sATOR1, skrr  |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($2,517.16)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.01) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-10-14 |      0.839 | $1,500.00      | $1,257.86       |
| 2026-09-27 |      0.724 | $596.00        | $431.24         |
| 2026-09-01 |      0.552 | $1,500.00      | $828.06         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
