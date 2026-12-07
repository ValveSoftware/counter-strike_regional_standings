### Roster Details<br />
Team Name: Rooster<br />
Roster: chelleos, cookie, foggers, rekonz, SkulL<br />
Global Rank: [158](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Asia]( ../../standings_asia_2026_12_07.md)<br />
Regional Rank: [17]( ../../standings_asia_2026_12_07.md)<br />
<br />
Final Rank Value:  805.3<br />
<br />
Final Rank Value (805.3) = Starting Rank Value (811.1) + Head To Head Adjustments (-5.8)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.299[<sup>1</sup>](#table2)
- Bounty Collected: 0.251[<sup>2</sup>](#table1)
- Opponent Network: 0.039[<sup>2</sup>](#table1)
- LAN Wins: 0.294[<sup>2</sup>](#table1)

The average of these factors is 0.221<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 811.1
- 400 + ( ( 0.221 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 811.1


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent          | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                   |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           31 |      977 | 2026-10-28 | Abyssal           | L   | 0.930      | -            | -                | -                | -         |    -9.77 | chelleos, foggers, rekonz, SkulL, TjP    |
|           30 |     1000 | 2026-10-27 | FlyQuest          | L   | 0.924      | -            | -                | -                | -         |    -1.26 | chelleos, foggers, rekonz, SkulL, TjP    |
|           29 |     1004 | 2026-10-26 | Abyssal           | W   | 0.923      | 0.393        | 0.012 (0.004)    | 0.281 (0.102)    | 1 (0.923) |    19.72 | chelleos, foggers, rekonz, SkulL, TjP    |
|           28 |     1392 | 2026-10-17 | Off Chops         | L   | 0.857      | -            | -                | -                | -         |   -10.31 | chelleos, cookie, ju1ces, rekonz, SkulL  |
|           27 |     1395 | 2026-10-16 | FlyQuest          | L   | 0.855      | -            | -                | -                | -         |    -1.03 | chelleos, cookie, ju1ces, rekonz, SkulL  |
|           26 |     1476 | 2026-10-15 | Mindfreak         | W   | 0.844      | 0.350        | 0.001 (0.000)    | 0.152 (0.045)    | 1 (0.844) |     9.07 | chelleos, cookie, ju1ces, rekonz, SkulL  |
|           25 |     1485 | 2026-10-14 | NEXVOID           | L   | 0.842      | -            | -                | -                | -         |    -3.10 | chelleos, cookie, ju1ces, rekonz, SkulL  |
|           24 |     1489 | 2026-10-14 | Rare Atom         | W   | 0.841      | 0.350        | 0.012 (0.004)    | 0.382 (0.112)    | 1 (0.841) |    17.73 | ADK, chelleos, cookie, rekonz, SkulL     |
|           23 |     1525 | 2026-10-14 | MARKandLARRY      | W   | 0.837      | 0.278        | 0.002 (0.000)    | 0.060 (0.014)    | 0 (0.000) |     7.05 | chelleos, foggers, ju1ces, rekonz, SkulL |
|           22 |     1551 | 2026-10-13 | Fruju             | W   | 0.830      | 0.278        | -                | 0.030 (0.007)    | 0 (0.000) |     4.37 | damyo, foggers, ju1ces, rekonz, SkulL    |
|           21 |     1576 | 2026-10-12 | LFO 8             | W   | 0.824      | 0.278        | 0.000 (0.000)    | 0.121 (0.028)    | 0 (0.000) |     6.59 | ADK, foggers, ju1ces, rekonz, SkulL      |
|           20 |     1661 | 2026-10-10 | Fruju             | L   | 0.810      | -            | -                | -                | -         |   -21.38 | chelleos, damyo, foggers, rekonz, SkulL  |
|           19 |     2254 | 2026-09-27 | Ground Zero       | L   | 0.724      | -            | -                | -                | -         |    -8.77 | ADK, chelleos, damyo, rekonz, SkulL      |
|           18 |     2324 | 2026-09-26 | LFO 8             | W   | 0.717      | 0.278        | 0.000 (0.000)    | 0.121 (0.024)    | 0 (0.000) |     5.62 | ADK, chelleos, damyo, rekonz, SkulL      |
|           17 |     2406 | 2026-09-25 | FlyQuest          | L   | 0.710      | -            | -                | -                | -         |    -0.85 | ADK, chelleos, damyo, rekonz, SkulL      |
|           16 |     2549 | 2026-09-23 | Mindfreak         | W   | 0.697      | 0.278        | 0.001 (0.000)    | 0.152 (0.029)    | 0 (0.000) |     8.20 | ADK, chelleos, damyo, rekonz, SkulL      |
|           15 |     3623 | 2026-08-30 | ex-Arcade         | L   | 0.537      | -            | -                | -                | -         |   -13.78 | ADK, chelleos, damyo, rekonz, SkulL      |
|           14 |     3670 | 2026-08-29 | MARKandLARRY      | W   | 0.531      | -            | -                | -                | 0 (0.000) |     1.64 | ADK, chelleos, damyo, rekonz, SkulL      |
|           13 |     3722 | 2026-08-28 | Ground Zero       | L   | 0.524      | -            | -                | -                | -         |    -6.76 | ADK, chelleos, damyo, rekonz, SkulL      |
|           12 |     3819 | 2026-08-26 | MARKandLARRY      | W   | 0.510      | 0.278        | 0.002 (0.000)    | 0.060 (0.009)    | -         |     3.98 | ADK, chelleos, damyo, rekonz, SkulL      |
|           11 |     4215 | 2026-08-11 | Mindfreak         | L   | 0.411      | -            | -                | -                | -         |    -7.76 | ADK, chelleos, JD, rekonz, SkulL         |
|           10 |     4221 | 2026-08-10 | Abyssal           | L   | 0.404      | -            | -                | -                | -         |    -3.82 | ADK, chelleos, ju1ces, rekonz, SkulL     |
|            9 |     4428 | 2026-08-04 | FURY              | W   | 0.364      | -            | -                | -                | -         |     1.63 | ADK, chelleos, ju1ces, rekonz, SkulL     |
|            8 |     4456 | 2026-08-03 | Finishers         | W   | 0.357      | -            | -                | -                | -         |     1.04 | ADK, chelleos, ju1ces, rekonz, SkulL     |
|            7 |     4973 | 2026-07-17 | Mindfreak         | L   | 0.244      | -            | -                | -                | -         |    -4.61 | ADK, chelleos, ju1ces, rekonz, SkulL     |
|            6 |     4987 | 2026-07-16 | THUNDER dOWNUNDER | L   | 0.242      | -            | -                | -                | -         |    -5.52 | ADK, chelleos, ju1ces, rekonz, SkulL     |
|            5 |     4989 | 2026-07-16 | Abyssal           | W   | 0.241      | 0.316        | 0.012 (0.001)    | 0.281 (0.021)    | 1 (0.241) |     5.43 | ADK, chelleos, ju1ces, rekonz, SkulL     |
|            4 |     5470 | 2026-06-18 | Ground Zero       | W   | 0.050      | 0.306        | 0.007 (0.000)    | -                | -         |     0.88 | ADK, chelleos, ju1ces, rekonz, SkulL     |
|            3 |     5480 | 2026-06-17 | LFO 8             | W   | 0.044      | -            | -                | -                | -         |     0.31 | ADK, chelleos, ju1ces, rekonz, SkulL     |
|            2 |     5491 | 2026-06-16 | Ground Zero       | L   | 0.037      | -            | -                | -                | -         |    -0.53 | ADK, chelleos, ju1ces, rekonz, SkulL     |
|            1 |     5505 | 2026-06-15 | LFO 8             | W   | 0.030      | -            | -                | -                | -         |     0.21 | ADK, chelleos, ju1ces, rekonz, SkulL     |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($2,148.51)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-10-18 |      0.864 | $695.00        | $600.16         |
| 2026-10-14 |      0.837 | $1,500.00      | $1,255.68       |
| 2026-08-13 |      0.424 | $350.00        | $148.41         |
| 2026-06-18 |      0.050 | $2,857.00      | $144.26         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
