### Roster Details<br />
Team Name: RBLS<br />
Roster: aragornN, arrozdoce, Icarus, Shr, stadodo<br />
Global Rank: [69](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [48]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  1125.0<br />
<br />
Final Rank Value (1125.0) = Starting Rank Value (1142.6) + Head To Head Adjustments (-17.5)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.355[<sup>1</sup>](#table2)
- Bounty Collected: 0.312[<sup>2</sup>](#table1)
- Opponent Network: 0.224[<sup>2</sup>](#table1)
- LAN Wins: 0.704[<sup>2</sup>](#table1)

The average of these factors is 0.399<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1142.6
- 400 + ( ( 0.399 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1142.6


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent        | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                    |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           23 |      250 | 2026-11-22 | Famalicão       | L   | 1.000      | -            | -                | -                | -         |   -25.12 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|           22 |      286 | 2026-11-21 | ABT             | W   | 1.000      | -            | -                | -                | 1 (1.000) |     3.31 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|           21 |      500 | 2026-11-12 | BBL             | L   | 1.000      | -            | -                | -                | -         |    -9.51 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|           20 |      704 | 2026-11-05 | PCIFIC          | W   | 0.987      | 0.317        | 0.040 (0.013)    | 0.920 (0.288)    | 0 (0.000) |     8.85 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|           19 |      713 | 2026-11-05 | mellren         | W   | 0.985      | 0.317        | 0.024 (0.007)    | 0.918 (0.287)    | -         |     5.48 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|           18 |      731 | 2026-11-04 | benched gods    | W   | 0.980      | 0.317        | -                | 0.559 (0.173)    | -         |     3.02 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|           17 |      758 | 2026-11-03 | PCIFIC          | W   | 0.973      | 0.317        | 0.040 (0.012)    | 0.920 (0.284)    | -         |     8.11 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|           16 |      775 | 2026-11-03 | MAYBE           | W   | 0.972      | 0.317        | 0.003 (0.001)    | 0.906 (0.279)    | -         |     4.08 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|           15 |     1759 | 2026-10-08 | G2 Ares         | L   | 0.798      | -            | -                | -                | -         |   -18.63 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|           14 |     1784 | 2026-10-07 | SAW             | W   | 0.793      | 0.349        | 0.040 (0.011)    | 0.622 (0.172)    | 1 (0.793) |    15.97 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|           13 |     1788 | 2026-10-07 | Famalicão       | W   | 0.793      | 0.349        | 0.006 (0.002)    | -                | 1 (0.793) |     4.57 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|           12 |     1804 | 2026-10-07 | Sangal          | L   | 0.793      | -            | -                | -                | -         |    -5.80 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|           11 |     1807 | 2026-10-07 | NAVI Junior     | W   | 0.792      | 0.349        | 0.010 (0.003)    | 0.523 (0.145)    | 1 (0.792) |     8.63 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|           10 |     1817 | 2026-10-07 | Lazer Cats      | L   | 0.792      | -            | -                | -                | -         |   -15.25 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|            9 |     2227 | 2026-09-27 | INFINITE        | L   | 0.726      | -            | -                | -                | -         |   -11.72 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|            8 |     2239 | 2026-09-27 | SAW             | L   | 0.725      | -            | -                | -                | -         |    -7.79 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|            7 |     2302 | 2026-09-26 | Nordic Partners | W   | 0.718      | 0.406        | 0.003 (0.001)    | -                | 1 (0.718) |     3.30 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|            6 |     2429 | 2026-09-24 | BASEMENT BOYS   | W   | 0.706      | 0.406        | 0.008 (0.002)    | 0.624 (0.179)    | 1 (0.706) |     9.26 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|            5 |     2443 | 2026-09-24 | BARCA           | W   | 0.705      | 0.406        | 0.034 (0.010)    | -                | 1 (0.705) |     8.73 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|            4 |     2704 | 2026-09-19 | WBT             | L   | 0.671      | -            | -                | -                | -         |    -9.70 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|            3 |     2773 | 2026-09-17 | MAYBE           | W   | 0.661      | 0.362        | -                | 0.906 (0.217)    | 1 (0.661) |     3.20 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|            2 |     2777 | 2026-09-17 | Eternal Fire    | L   | 0.660      | -            | -                | -                | -         |    -3.71 | aragornN, arrozdoce, Icarus, Shr, stadodo |
|            1 |     2789 | 2026-09-17 | MAYBE           | W   | 0.659      | 0.362        | -                | 0.906 (0.216)    | 1 (0.659) |     3.21 | aragornN, arrozdoce, Icarus, Shr, stadodo |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($7,264.87)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.02) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-22 |      1.000 | $1,652.00      | $1,652.00       |
| 2026-11-05 |      0.987 | $4,000.00      | $3,946.69       |
| 2026-09-27 |      0.726 | $2,294.00      | $1,666.18       |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
