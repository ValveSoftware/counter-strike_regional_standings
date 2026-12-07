### Roster Details<br />
Team Name: Butterfly<br />
Roster: ayano, Forester, Kurama, nitzie, TRAVIS<br />
Global Rank: [95](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [68]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  1018.2<br />
<br />
Final Rank Value (1018.2) = Starting Rank Value (947.1) + Head To Head Adjustments (71.0)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.392[<sup>1</sup>](#table2)
- Bounty Collected: 0.361[<sup>2</sup>](#table1)
- Opponent Network: 0.357[<sup>2</sup>](#table1)
- LAN Wins: 0.066[<sup>2</sup>](#table1)

The average of these factors is 0.294<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 947.1
- 400 + ( ( 0.294 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 947.1


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent        | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                      |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           69 |       53 | 2026-12-03 | Noir Verse      | L   | 1.000      | -            | -                | -                | -         |   -21.35 | ayano, Forester, NickelBack, nitzie, TRAVIS |
|           68 |       77 | 2026-12-02 | XMETA           | L   | 1.000      | -            | -                | -                | -         |   -19.67 | ayano, Forester, Kurama, nitzie, TRAVIS     |
|           67 |      121 | 2026-11-29 | BAKS            | W   | 1.000      | 0.384        | -                | 0.990 (0.380)    | 0 (0.000) |    14.39 | ayano, Forester, NickelBack, nitzie, TRAVIS |
|           66 |      170 | 2026-11-27 | MAYBE           | W   | 1.000      | 0.384        | -                | 0.906 (0.348)    | 0 (0.000) |     8.65 | ayano, Forester, NickelBack, nitzie, TRAVIS |
|           65 |      209 | 2026-11-25 | Lunacy          | L   | 1.000      | -            | -                | -                | -         |   -21.88 | ayano, Forester, Kurama, nitzie, TRAVIS     |
|           64 |      252 | 2026-11-22 | Black Phoenix   | L   | 1.000      | -            | -                | -                | -         |    -9.41 | ayano, Forester, Kurama, nitzie, TRAVIS     |
|           63 |      260 | 2026-11-22 | ex-RUSTEC       | W   | 1.000      | 0.384        | -                | 0.696 (0.267)    | 0 (0.000) |    11.61 | ayano, Forester, Kurama, nitzie, TRAVIS     |
|           62 |      273 | 2026-11-21 | BAKS            | W   | 1.000      | 0.384        | -                | 0.990 (0.380)    | 0 (0.000) |    15.46 | ayano, Forester, Kurama, nitzie, TRAVIS     |
|           61 |      306 | 2026-11-20 | Rune Eaters     | W   | 1.000      | 0.384        | 0.020 (0.008)    | -                | 0 (0.000) |     8.86 | ayano, Forester, Kurama, nitzie, TRAVIS     |
|           60 |      314 | 2026-11-20 | Iberian Soul    | L   | 1.000      | -            | -                | -                | -         |    -8.42 | ayano, Forester, Krad, Kurama, nitzie       |
|           59 |      319 | 2026-11-20 | PRIVATE         | L   | 1.000      | -            | -                | -                | -         |    -7.02 | ayano, Forester, Krad, Kurama, nitzie       |
|           58 |      325 | 2026-11-19 | Black Phoenix   | L   | 1.000      | -            | -                | -                | -         |   -10.59 | ayano, Forester, Krad, Kurama, nitzie       |
|           57 |      393 | 2026-11-15 | Hype Tech       | W   | 1.000      | 0.384        | 0.048 (0.018)    | 1.000 (0.384)    | 0 (0.000) |    19.42 | ayano, Forester, Krad, Kurama, nitzie       |
|           56 |      405 | 2026-11-15 | BAKS            | L   | 1.000      | -            | -                | -                | -         |   -15.35 | ayano, Forester, Krad, Kurama, nitzie       |
|           55 |      477 | 2026-11-13 | PRIVATE         | L   | 1.000      | -            | -                | -                | -         |    -7.45 | ayano, Forester, Krad, Kurama, nitzie       |
|           54 |      486 | 2026-11-13 | Leo             | W   | 1.000      | 0.384        | 0.017 (0.006)    | 0.974 (0.375)    | 0 (0.000) |    11.16 | ayano, Forester, Krad, Kurama, nitzie       |
|           53 |      490 | 2026-11-12 | 33              | L   | 1.000      | -            | -                | -                | -         |   -17.44 | ayano, Forester, Krad, Kurama, nitzie       |
|           52 |      502 | 2026-11-12 | FORZE Reload    | W   | 1.000      | -            | -                | -                | 0 (0.000) |    18.64 | ayano, Forester, Krad, Kurama, nitzie       |
|           51 |      528 | 2026-11-12 | FORZE Reload    | W   | 1.000      | 0.396        | 0.044 (0.017)    | 1.000 (0.396)    | 0 (0.000) |    20.26 | ayano, Forester, Krad, Kurama, nitzie       |
|           50 |      556 | 2026-11-11 | LUNTIKI         | W   | 1.000      | 0.396        | 0.025 (0.010)    | -                | -         |    19.57 | ayano, Forester, Krad, Kurama, nitzie       |
|           49 |      579 | 2026-11-10 | Honvéd          | W   | 1.000      | -            | -                | -                | -         |     5.33 | ayano, Forester, Krad, Kurama, nitzie       |
|           48 |      599 | 2026-11-09 | Nexus           | W   | 1.000      | 0.384        | 0.021 (0.008)    | 0.851 (0.327)    | -         |    24.53 | ayano, Forester, Krad, Kurama, nitzie       |
|           47 |      674 | 2026-11-07 | MAYBE           | W   | 0.997      | 0.384        | -                | 0.906 (0.347)    | -         |    10.16 | ayano, Forester, Krad, Kurama, nitzie       |
|           46 |      703 | 2026-11-05 | Kappa Bar       | W   | 0.987      | -            | -                | -                | -         |    11.26 | ayano, Forester, Krad, Kurama, nitzie       |
|           45 |      844 | 2026-10-31 | Acend           | L   | 0.953      | -            | -                | -                | -         |   -11.38 | ayano, Forester, Krad, Kurama, nitzie       |
|           44 |      953 | 2026-10-29 | FORZE Reload    | W   | 0.938      | 0.384        | 0.044 (0.016)    | 1.000 (0.360)    | -         |    21.09 | ayano, Forester, Krad, Kurama, nitzie       |
|           43 |     1147 | 2026-10-22 | Lunacy          | L   | 0.891      | -            | -                | -                | -         |   -16.50 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           42 |     1184 | 2026-10-21 | 33              | L   | 0.885      | -            | -                | -                | -         |   -12.33 | ayano, Forester, kinqie, Krad, nitzie       |
|           41 |     1347 | 2026-10-18 | ex-RUSTEC       | W   | 0.864      | -            | -                | -                | -         |    13.32 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           40 |     1381 | 2026-10-17 | GenOne          | L   | 0.858      | -            | -                | -                | -         |   -10.88 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           39 |     1460 | 2026-10-15 | Fire Flux       | L   | 0.845      | -            | -                | -                | -         |   -16.04 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           38 |     1499 | 2026-10-14 | Nuclear TigeRES | L   | 0.839      | -            | -                | -                | -         |    -5.57 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           37 |     1512 | 2026-10-14 | LUNTIKI         | W   | 0.839      | -            | -                | -                | -         |    20.07 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           36 |     1532 | 2026-10-13 | GenOne          | W   | 0.833      | -            | -                | -                | -         |    16.58 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           35 |     1860 | 2026-10-06 | ex-RUSTEC       | L   | 0.786      | -            | -                | -                | -         |   -15.16 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           34 |     1898 | 2026-10-04 | Kappa Bar       | W   | 0.772      | -            | -                | -                | -         |     8.87 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           33 |     1997 | 2026-10-02 | Hype Tech       | L   | 0.758      | -            | -                | -                | -         |   -10.33 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           32 |     2074 | 2026-10-01 | Noir Verse      | L   | 0.752      | -            | -                | -                | -         |   -16.61 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           31 |     2149 | 2026-09-29 | Phantom Academy | W   | 0.740      | -            | -                | -                | -         |     6.56 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           30 |     2291 | 2026-09-26 | Iberian Soul    | L   | 0.719      | -            | -                | -                | -         |    -3.62 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           29 |     2390 | 2026-09-25 | QUAZAR          | W   | 0.711      | -            | -                | -                | -         |    14.15 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           28 |     2903 | 2026-09-14 | 33              | L   | 0.638      | -            | -                | -                | -         |   -10.22 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           27 |     2907 | 2026-09-14 | Nemesis         | L   | 0.637      | -            | -                | -                | -         |    -2.87 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           26 |     2914 | 2026-09-14 | HyperSpace      | W   | 0.636      | -            | -                | -                | 1 (0.636) |     0.72 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           25 |     3301 | 2026-09-06 | K27             | L   | 0.585      | -            | -                | -                | -         |    -2.14 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           24 |     3553 | 2026-08-31 | Envy            | L   | 0.544      | -            | -                | -                | -         |    -1.56 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           23 |     3677 | 2026-08-29 | PRIVATE         | W   | 0.530      | 0.435        | 0.077 (0.018)    | -                | -         |    14.15 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           22 |     3753 | 2026-08-27 | Leo             | W   | 0.519      | -            | -                | -                | -         |     6.97 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           21 |     3847 | 2026-08-25 | Color           | L   | 0.505      | -            | -                | -                | -         |    -9.30 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           20 |     3888 | 2026-08-24 | INOX Division   | L   | 0.498      | -            | -                | -                | -         |    -9.62 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           19 |     3936 | 2026-08-22 | Black Phoenix   | W   | 0.485      | 0.435        | 0.089 (0.019)    | -                | -         |    13.55 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           18 |     4263 | 2026-08-08 | CYBERSHOKE      | L   | 0.393      | -            | -                | -                | -         |    -7.08 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           17 |     4284 | 2026-08-08 | 33              | W   | 0.391      | -            | -                | -                | -         |     5.41 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           16 |     4368 | 2026-08-07 | XMETA           | W   | 0.384      | -            | -                | -                | -         |     4.41 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           15 |     4377 | 2026-08-06 | Nuclear TigeRES | L   | 0.379      | -            | -                | -                | -         |    -2.89 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           14 |     4382 | 2026-08-06 | 1win            | W   | 0.378      | 0.435        | 0.302 (0.050)    | -                | -         |    11.48 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           13 |     4390 | 2026-08-05 | ex-RUSTEC       | W   | 0.373      | -            | -                | -                | -         |     4.52 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           12 |     4403 | 2026-08-05 | Rune Eaters     | W   | 0.371      | -            | -                | -                | -         |     3.40 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           11 |     4443 | 2026-08-03 | Gothic          | W   | 0.359      | -            | -                | -                | -         |     2.20 | ayano, Forester, k1ssly, Kurama, nitzie     |
|           10 |     4527 | 2026-08-01 | Black Phoenix   | L   | 0.344      | -            | -                | -                | -         |    -0.83 | ayano, Forester, k1ssly, Kurama, nitzie     |
|            9 |     4601 | 2026-07-30 | Atreides        | W   | 0.330      | -            | -                | -                | -         |     1.62 | ayano, Forester, k1ssly, Kurama, nitzie     |
|            8 |     4646 | 2026-07-28 | XMETA           | W   | 0.318      | -            | -                | -                | -         |     3.73 | ayano, Forester, k1ssly, Kurama, nitzie     |
|            7 |     4653 | 2026-07-28 | G2 Ares         | W   | 0.318      | -            | -                | -                | -         |     6.81 | ayano, Forester, k1ssly, Kurama, nitzie     |
|            6 |     4701 | 2026-07-26 | Lavked          | L   | 0.306      | -            | -                | -                | -         |    -8.76 | ayano, Forester, k1ssly, Kurama, nitzie     |
|            5 |     4716 | 2026-07-26 | SAW Youngsters  | W   | 0.305      | -            | -                | -                | -         |     3.58 | ayano, Forester, k1ssly, Kurama, nitzie     |
|            4 |     4777 | 2026-07-24 | G2 Ares         | L   | 0.293      | -            | -                | -                | -         |    -3.01 | ayano, Forester, k1ssly, Kurama, nitzie     |
|            3 |     4808 | 2026-07-23 | XMETA           | W   | 0.286      | -            | -                | -                | -         |     3.26 | ayano, Forester, k1ssly, Kurama, nitzie     |
|            2 |     4835 | 2026-07-22 | benched gods    | W   | 0.279      | -            | -                | -                | -         |     1.43 | ayano, Forester, k1ssly, Kurama, nitzie     |
|            1 |     5475 | 2026-06-17 | INOX Division   | L   | 0.045      | -            | -                | -                | -         |    -0.90 | El1an, Forester, Krad, NickelBack, TRAVIS   |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($13,300.40)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.03) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-22 |      1.000 | $5,000.00      | $5,000.00       |
| 2026-11-01 |      0.960 | $1,250.00      | $1,199.68       |
| 2026-09-27 |      0.726 | $1,250.00      | $907.13         |
| 2026-08-08 |      0.393 | $5,000.00      | $1,964.66       |
| 2026-08-06 |      0.379 | $10,000.00     | $3,787.63       |
| 2026-08-02 |      0.353 | $1,250.00      | $441.30         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
