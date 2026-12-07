### Roster Details<br />
Team Name: Off Chops<br />
Roster: damyo, dexter, Gratisfaction, Liazz, viridian<br />
Global Rank: [139](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Asia]( ../../standings_asia_2026_12_07.md)<br />
Regional Rank: [15]( ../../standings_asia_2026_12_07.md)<br />
<br />
Final Rank Value:  886.0<br />
<br />
Final Rank Value (886.0) = Starting Rank Value (857.3) + Head To Head Adjustments (28.7)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.318[<sup>1</sup>](#table2)
- Bounty Collected: 0.260[<sup>2</sup>](#table1)
- Opponent Network: 0.047[<sup>2</sup>](#table1)
- LAN Wins: 0.358[<sup>2</sup>](#table1)

The average of these factors is 0.246<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 857.3
- 400 + ( ( 0.246 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 857.3


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent    | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                        |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           19 |      979 | 2026-10-27 | NEXVOID     | L   | 0.929      | -            | -                | -                | -         |    -5.67 | damyo, dexter, Gratisfaction, Liazz, viridian |
|           18 |     1023 | 2026-10-26 | Alter Ego   | L   | 0.916      | -            | -                | -                | -         |   -10.43 | damyo, dexter, Gratisfaction, Liazz, viridian |
|           17 |     1024 | 2026-10-25 | Ground Zero | W   | 0.916      | 0.393        | 0.007 (0.002)    | 0.196 (0.070)    | 1 (0.916) |    12.80 | damyo, dexter, Gratisfaction, Liazz, viridian |
|           16 |     1351 | 2026-10-17 | NEXVOID     | L   | 0.862      | -            | -                | -                | -         |    -4.86 | damyo, dexter, Gratisfaction, Liazz, viridian |
|           15 |     1392 | 2026-10-17 | Rooster     | W   | 0.857      | 0.350        | 0.005 (0.001)    | 0.235 (0.071)    | 1 (0.857) |    10.31 | damyo, dexter, Gratisfaction, Liazz, viridian |
|           14 |     1394 | 2026-10-16 | NEXVOID     | L   | 0.855      | -            | -                | -                | -         |    -4.66 | damyo, dexter, Gratisfaction, Liazz, viridian |
|           13 |     1436 | 2026-10-16 | Abyssal     | W   | 0.850      | 0.350        | 0.012 (0.004)    | 0.281 (0.084)    | 1 (0.850) |    16.27 | damyo, dexter, Gratisfaction, Liazz, viridian |
|           12 |     1442 | 2026-10-16 | Ground Zero | W   | 0.850      | 0.350        | 0.007 (0.002)    | 0.196 (0.058)    | 1 (0.850) |    13.54 | damyo, dexter, Gratisfaction, Liazz, viridian |
|           11 |     1445 | 2026-10-15 | FlyQuest    | L   | 0.848      | -            | -                | -                | -         |    -1.38 | damyo, dexter, Gratisfaction, Liazz, viridian |
|           10 |     1671 | 2026-10-09 | KZG         | L   | 0.808      | -            | -                | -                | -         |   -18.47 | dexter, Gratisfaction, Liazz, TjP, viridian   |
|            9 |     1673 | 2026-10-09 | BGNS Orange | L   | 0.807      | -            | -                | -                | -         |   -22.48 | dexter, Gratisfaction, Liazz, TjP, viridian   |
|            8 |     2178 | 2026-09-29 | FlyQuest    | L   | 0.737      | -            | -                | -                | -         |    -1.57 | dexter, Gratisfaction, Liazz, TjP, viridian   |
|            7 |     2206 | 2026-09-28 | Ground Zero | W   | 0.731      | 0.278        | 0.007 (0.001)    | 0.196 (0.040)    | 0 (0.000) |    10.96 | dexter, Gratisfaction, Liazz, TjP, viridian   |
|            6 |     2259 | 2026-09-27 | FlyQuest    | L   | 0.724      | -            | -                | -                | -         |    -1.48 | dexter, Gratisfaction, Liazz, TjP, viridian   |
|            5 |     2407 | 2026-09-25 | Ground Zero | W   | 0.710      | 0.278        | 0.007 (0.001)    | 0.196 (0.039)    | 0 (0.000) |    10.58 | dexter, Gratisfaction, Liazz, TjP, viridian   |
|            4 |     2551 | 2026-09-23 | ex-Arcade   | W   | 0.697      | 0.278        | 0.000 (0.000)    | 0.135 (0.026)    | 0 (0.000) |     2.76 | dexter, Gratisfaction, Liazz, TjP, viridian   |
|            3 |     3520 | 2026-09-01 | Ground Zero | W   | 0.550      | 0.278        | 0.007 (0.001)    | 0.196 (0.030)    | 0 (0.000) |     8.40 | asap, Gratisfaction, Liazz, TjP, viridian     |
|            2 |     3622 | 2026-08-30 | Ground Zero | W   | 0.537      | 0.278        | 0.007 (0.001)    | 0.196 (0.029)    | 0 (0.000) |     8.55 | asap, Gratisfaction, Liazz, TjP, viridian     |
|            1 |     3724 | 2026-08-28 | Mindfreak   | W   | 0.524      | 0.278        | 0.001 (0.000)    | 0.152 (0.022)    | 0 (0.000) |     5.54 | asap, Gratisfaction, Liazz, TjP, viridian     |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($3,362.38)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.01) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-10-18 |      0.864 | $2,084.00      | $1,799.60       |
| 2026-09-29 |      0.737 | $1,000.00      | $737.10         |
| 2026-09-01 |      0.550 | $1,500.00      | $825.67         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
