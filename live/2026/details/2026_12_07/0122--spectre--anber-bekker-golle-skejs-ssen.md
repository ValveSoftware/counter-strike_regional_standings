### Roster Details<br />
Team Name: Spectre<br />
Roster: anber, bekker, Golle, Skejs, sSen<br />
Global Rank: [122](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [86]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  908.8<br />
<br />
Final Rank Value (908.8) = Starting Rank Value (896.9) + Head To Head Adjustments (12.0)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.321[<sup>1</sup>](#table2)
- Bounty Collected: 0.324[<sup>2</sup>](#table1)
- Opponent Network: 0.213[<sup>2</sup>](#table1)
- LAN Wins: 0.209[<sup>2</sup>](#table1)

The average of these factors is 0.267<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 896.9
- 400 + ( ( 0.267 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 896.9


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent         | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                              |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           60 |       58 | 2026-12-03 | MAYBE            | L   | 1.000      | -            | -                | -                | -         |   -14.89 | anber, bekker, Golle, Skejs, sSen   |
|           59 |       80 | 2026-12-01 | BAKS             | W   | 1.000      | 0.384        | 0.013 (0.005)    | 0.990 (0.380)    | 0 (0.000) |    19.66 | anber, bekker, Golle, Skejs, sSen   |
|           58 |      112 | 2026-11-29 | FORZE Reload     | L   | 1.000      | -            | -                | -                | -         |    -7.59 | anber, bekker, Golle, Skejs, sSen   |
|           57 |      178 | 2026-11-27 | Drama            | W   | 1.000      | 0.384        | -                | 0.643 (0.247)    | 0 (0.000) |    11.75 | anber, bekker, Golle, Skejs, sSen   |
|           56 |      187 | 2026-11-26 | Spirit Academy   | L   | 1.000      | -            | -                | -                | -         |   -10.41 | anber, bekker, Golle, Skejs, sSen   |
|           55 |     1453 | 2026-10-15 | ex-ENCE          | L   | 0.846      | -            | -                | -                | -         |   -10.60 | anber, bekker, n1Xen, qx, sSen      |
|           54 |     1464 | 2026-10-15 | BOJONG           | W   | 0.845      | -            | -                | -                | 1 (0.845) |     3.88 | anber, bekker, n1Xen, qx, sSen      |
|           53 |     1483 | 2026-10-15 | WBT              | L   | 0.843      | -            | -                | -                | -         |    -5.64 | anber, bekker, n1Xen, qx, sSen      |
|           52 |     1705 | 2026-10-09 | Sangal           | L   | 0.804      | -            | -                | -                | -         |    -2.41 | anber, bekker, Fessor, n1Xen, sSen  |
|           51 |     1746 | 2026-10-08 | PURE             | L   | 0.798      | -            | -                | -                | -         |    -7.12 | anber, bekker, Fessor, n1Xen, sSen  |
|           50 |     1835 | 2026-10-07 | Gothic           | L   | 0.791      | -            | -                | -                | -         |   -19.72 | anber, bekker, Fessor, n1Xen, sSen  |
|           49 |     1878 | 2026-10-05 | Lunacy           | W   | 0.778      | 0.384        | 0.008 (0.002)    | 0.785 (0.235)    | 0 (0.000) |     7.99 | anber, bekker, Fessor, n1Xen, sSen  |
|           48 |     1940 | 2026-10-03 | Wildcard         | L   | 0.764      | -            | -                | -                | -         |    -2.88 | anber, bekker, Fessor, n1Xen, sSen  |
|           47 |     1962 | 2026-10-02 | Noir Verse       | L   | 0.760      | -            | -                | -                | -         |   -15.43 | anber, bekker, Fessor, n1Xen, sSen  |
|           46 |     1995 | 2026-10-02 | Lazer Cats       | L   | 0.759      | -            | -                | -                | -         |    -9.08 | anber, bekker, Fessor, n1Xen, sSen  |
|           45 |     2059 | 2026-10-01 | Hype Tech        | W   | 0.753      | 0.384        | 0.048 (0.014)    | 1.000 (0.289)    | -         |    13.91 | anber, bekker, Fessor, n1Xen, sSen  |
|           44 |     2194 | 2026-09-28 | Kappa Bar        | W   | 0.733      | 0.384        | 0.008 (0.002)    | 0.610 (0.172)    | -         |     9.87 | anber, bekker, Fessor, n1Xen, sSen  |
|           43 |     2307 | 2026-09-26 | BASEMENT BOYS    | W   | 0.718      | 0.315        | -                | 0.624 (0.141)    | -         |    15.20 | anber, bekker, Fessor, n1Xen, sSen  |
|           42 |     2408 | 2026-09-25 | Lilmix           | W   | 0.710      | -            | -                | -                | -         |     7.12 | anber, bekker, Fessor, n1Xen, sSen  |
|           41 |     2519 | 2026-09-23 | fnatic           | L   | 0.699      | -            | -                | -                | -         |    -1.48 | anber, bekker, Fessor, n1Xen, sSen  |
|           40 |     2546 | 2026-09-23 | 100 Thieves      | L   | 0.698      | -            | -                | -                | -         |    -1.07 | anber, bekker, Fessor, n1Xen, sSen  |
|           39 |     3158 | 2026-09-09 | XMETA            | L   | 0.605      | -            | -                | -                | -         |   -11.57 | anber, bekker, Fessor, n1Xen, sSen  |
|           38 |     3230 | 2026-09-07 | UNiTY            | W   | 0.593      | 0.384        | 0.043 (0.010)    | 0.689 (0.157)    | -         |    12.60 | anber, bekker, Fessor, n1Xen, sSen  |
|           37 |     3304 | 2026-09-06 | HEROIC           | L   | 0.585      | -            | -                | -                | -         |    -0.78 | anber, bekker, Fessor, n1Xen, sSen  |
|           36 |     3349 | 2026-09-05 | PCIFIC           | L   | 0.577      | -            | -                | -                | -         |    -8.93 | anber, bekker, Fessor, n1Xen, sSen  |
|           35 |     3462 | 2026-09-02 | Bushido Wildcats | W   | 0.560      | 0.384        | 0.016 (0.003)    | 0.863 (0.186)    | -         |     9.76 | anber, bekker, Fessor, n1Xen, sSen  |
|           34 |     3486 | 2026-09-02 | SINNERS          | L   | 0.557      | -            | -                | -                | -         |    -1.40 | anber, bekker, Fessor, n1Xen, sSen  |
|           33 |     3654 | 2026-08-29 | BASEMENT BOYS    | W   | 0.532      | 0.435        | 0.008 (0.002)    | 0.624 (0.144)    | -         |    11.92 | anber, bekker, Fessor, n1Xen, sSen  |
|           32 |     3674 | 2026-08-29 | Lunacy           | W   | 0.531      | 0.435        | -                | 0.785 (0.181)    | -         |     6.91 | anber, bekker, Fessor, n1Xen, sSen  |
|           31 |     3751 | 2026-08-27 | QUAZAR           | L   | 0.519      | -            | -                | -                | -         |    -5.45 | anber, bekker, Fessor, n1Xen, sSen  |
|           30 |     3865 | 2026-08-24 | Color            | L   | 0.500      | -            | -                | -                | -         |    -8.48 | anber, bekker, Fessor, n1Xen, sSen  |
|           29 |     3877 | 2026-08-24 | Insiders         | W   | 0.499      | -            | -                | -                | -         |     0.80 | anber, bekker, Fessor, n1Xen, sSen  |
|           28 |     3995 | 2026-08-19 | Color            | L   | 0.466      | -            | -                | -                | -         |    -8.57 | anber, bekker, Fessor, n1Xen, sSen  |
|           27 |     4010 | 2026-08-19 | Banda Chuya      | W   | 0.465      | -            | -                | -                | -         |     4.36 | anber, bekker, Fessor, n1Xen, sSen  |
|           26 |     4029 | 2026-08-18 | OG               | L   | 0.459      | -            | -                | -                | -         |   -10.21 | anber, bekker, Fessor, n1Xen, sSen  |
|           25 |     4041 | 2026-08-18 | Fortress         | W   | 0.458      | -            | -                | -                | -         |     1.40 | anber, bekker, Fessor, n1Xen, sSen  |
|           24 |     4070 | 2026-08-16 | BASEMENT BOYS    | W   | 0.447      | -            | -                | -                | -         |    10.14 | anber, bekker, Fessor, n1Xen, sSen  |
|           23 |     4086 | 2026-08-16 | Lunacy           | W   | 0.445      | -            | -                | -                | -         |     5.62 | anber, bekker, Fessor, n1Xen, sSen  |
|           22 |     4102 | 2026-08-15 | Illyrians        | W   | 0.440      | 0.317        | 0.016 (0.002)    | -                | -         |     5.40 | Altekz, anber, bekker, Fessor, sSen |
|           21 |     4134 | 2026-08-14 | Misa             | W   | 0.433      | -            | -                | -                | -         |     3.91 | anber, bekker, Fessor, n1Xen, sSen  |
|           20 |     4154 | 2026-08-14 | benched gods     | W   | 0.432      | -            | -                | -                | -         |     2.77 | anber, bekker, Fessor, n1Xen, sSen  |
|           19 |     4270 | 2026-08-08 | SAW              | L   | 0.392      | -            | -                | -                | -         |    -1.40 | anber, bekker, Fessor, n1Xen, sSen  |
|           18 |     4342 | 2026-08-07 | QueenConso       | W   | 0.385      | -            | -                | -                | 1 (0.385) |     0.66 | anber, bekker, Fessor, n1Xen, sSen  |
|           17 |     4355 | 2026-08-07 | SAW              | L   | 0.384      | -            | -                | -                | -         |    -1.36 | anber, bekker, Fessor, n1Xen, sSen  |
|           16 |     4418 | 2026-08-04 | fnatic           | L   | 0.366      | -            | -                | -                | -         |    -0.61 | anber, bekker, Fessor, n1Xen, sSen  |
|           15 |     4542 | 2026-07-31 | HOTU             | W   | 0.339      | 0.450        | 0.210 (0.032)    | -                | 1 (0.339) |    10.10 | anber, bekker, Fessor, n1Xen, sSen  |
|           14 |     4556 | 2026-07-31 | XCLAN            | W   | 0.338      | -            | -                | -                | 1 (0.338) |     0.61 | anber, bekker, Fessor, n1Xen, sSen  |
|           13 |     4559 | 2026-07-31 | G2 Ares          | L   | 0.337      | -            | -                | -                | -         |    -3.24 | anber, bekker, Fessor, n1Xen, sSen  |
|           12 |     4581 | 2026-07-30 | Sashi            | L   | 0.333      | -            | -                | -                | -         |    -4.27 | anber, bekker, Fessor, n1Xen, sSen  |
|           11 |     4703 | 2026-07-26 | Atreides         | W   | 0.306      | -            | -                | -                | -         |     2.05 | anber, bekker, Fessor, n1Xen, sSen  |
|           10 |     4785 | 2026-07-24 | Black Phoenix    | W   | 0.292      | 0.384        | 0.089 (0.010)    | -                | -         |     8.75 | anber, bekker, Fessor, n1Xen, sSen  |
|            9 |     4867 | 2026-07-21 | LFO 10           | W   | 0.271      | -            | -                | -                | -         |     2.21 | anber, bekker, Fessor, n1Xen, sSen  |
|            8 |     5370 | 2026-06-25 | Betclic          | L   | 0.098      | -            | -                | -                | -         |    -0.41 | anber, bekker, n1Xen, sh1Fu, sSen   |
|            7 |     5394 | 2026-06-24 | Walczaki         | L   | 0.091      | -            | -                | -                | -         |    -2.15 | anber, bekker, n1Xen, sh1Fu, sSen   |
|            6 |     5407 | 2026-06-23 | INFINITE         | W   | 0.084      | -            | -                | -                | 1 (0.084) |     0.58 | anber, bekker, n1Xen, sh1Fu, sSen   |
|            5 |     5487 | 2026-06-16 | KOLESIE          | L   | 0.038      | -            | -                | -                | -         |    -0.99 | anber, bekker, n1Xen, sh1Fu, sSen   |
|            4 |     5542 | 2026-06-13 | Alliance         | L   | 0.020      | -            | -                | -                | -         |    -0.07 | anber, bekker, n1Xen, sh1Fu, sSen   |
|            3 |     5548 | 2026-06-13 | Gatorian         | W   | 0.019      | -            | -                | -                | 1 (0.019) |     0.04 | anber, bekker, n1Xen, sh1Fu, sSen   |
|            2 |     5561 | 2026-06-13 | Metizport        | L   | 0.018      | -            | -                | -                | -         |    -0.06 | anber, bekker, n1Xen, sh1Fu, sSen   |
|            1 |     5575 | 2026-06-13 | Noir Verse       | W   | 0.017      | -            | -                | -                | 1 (0.017) |     0.26 | anber, bekker, n1Xen, sh1Fu, sSen   |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($3,600.34)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.01) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-08-16 |      0.447 | $4,000.00      | $1,787.79       |
| 2026-08-05 |      0.373 | $4,000.00      | $1,491.80       |
| 2026-06-28 |      0.120 | $2,500.00      | $300.88         |
| 2026-06-14 |      0.026 | $750.00        | $19.87          |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
