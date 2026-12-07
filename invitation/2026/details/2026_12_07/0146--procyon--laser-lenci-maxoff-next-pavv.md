### Roster Details<br />
Team Name: Procyon<br />
Roster: laser, lenci, MaxOff, next, pavv<br />
Global Rank: [146](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [25]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  861.2<br />
<br />
Final Rank Value (861.2) = Starting Rank Value (874.6) + Head To Head Adjustments (-13.4)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.351[<sup>1</sup>](#table2)
- Bounty Collected: 0.326[<sup>2</sup>](#table1)
- Opponent Network: 0.147[<sup>2</sup>](#table1)
- LAN Wins: 0.195[<sup>2</sup>](#table1)

The average of these factors is 0.255<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 874.6
- 400 + ( ( 0.255 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 874.6


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent        | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                           |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           44 |      495 | 2026-11-12 | tao toma        | L   | 1.000      | -            | -                | -                | -         |   -25.51 | laser, lenci, MaxOff, next, pavv |
|           43 |      841 | 2026-10-31 | BESTIA          | L   | 0.954      | -            | -                | -                | -         |    -3.57 | laser, lenci, MaxOff, next, pavv |
|           42 |      861 | 2026-10-31 | Galorys         | W   | 0.952      | 0.471        | 0.054 (0.024)    | 0.679 (0.304)    | 1 (0.952) |    21.57 | laser, lenci, MaxOff, next, pavv |
|           41 |      915 | 2026-10-29 | NRG             | L   | 0.941      | -            | -                | -                | -         |    -3.53 | laser, lenci, MaxOff, next, pavv |
|           40 |      918 | 2026-10-29 | Galorys         | W   | 0.941      | 0.471        | 0.054 (0.024)    | 0.679 (0.300)    | 1 (0.941) |    22.60 | laser, lenci, MaxOff, next, pavv |
|           39 |     1131 | 2026-10-22 | MEIA NOITE      | L   | 0.893      | -            | -                | -                | -         |   -19.87 | laser, lenci, MaxOff, next, pavv |
|           38 |     1320 | 2026-10-18 | your end        | W   | 0.867      | -            | -                | -                | 0 (0.000) |     5.27 | laser, lenci, MaxOff, next, pavv |
|           37 |     1409 | 2026-10-16 | LOS NINOS       | W   | 0.853      | -            | -                | -                | 0 (0.000) |     3.60 | laser, lenci, MaxOff, next, pavv |
|           36 |     1542 | 2026-10-13 | Hacha           | W   | 0.832      | -            | -                | -                | 0 (0.000) |     2.38 | laser, lenci, MaxOff, next, pavv |
|           35 |     1622 | 2026-10-10 | BORRACHEIROS    | L   | 0.814      | -            | -                | -                | -         |   -18.06 | laser, lenci, MaxOff, next, pavv |
|           34 |     1677 | 2026-10-09 | Isurus          | W   | 0.807      | 0.363        | 0.012 (0.003)    | 0.431 (0.126)    | 0 (0.000) |     8.85 | laser, lenci, MaxOff, next, pavv |
|           33 |     1726 | 2026-10-08 | BESTIA Academy  | W   | 0.800      | -            | -                | -                | 0 (0.000) |     4.35 | laser, lenci, MaxOff, next, pavv |
|           32 |     1778 | 2026-10-07 | Bounty Hunters  | L   | 0.794      | -            | -                | -                | -         |    -8.10 | laser, lenci, MaxOff, next, pavv |
|           31 |     1896 | 2026-10-04 | Galorys         | L   | 0.772      | -            | -                | -                | -         |    -5.68 | laser, lenci, MaxOff, next, pavv |
|           30 |     1913 | 2026-10-03 | AXORFY          | W   | 0.768      | 0.354        | 0.024 (0.007)    | 0.285 (0.077)    | 0 (0.000) |     9.08 | laser, lenci, MaxOff, next, pavv |
|           29 |     1957 | 2026-10-02 | Isurus          | W   | 0.760      | 0.354        | 0.012 (0.003)    | 0.431 (0.116)    | 0 (0.000) |     8.97 | laser, lenci, MaxOff, next, pavv |
|           28 |     2142 | 2026-09-29 | Turma do Pagode | L   | 0.741      | -            | -                | -                | -         |    -9.79 | laser, lenci, MaxOff, next, pavv |
|           27 |     2146 | 2026-09-29 | Grêmio          | W   | 0.740      | 0.354        | -                | 0.417 (0.109)    | 0 (0.000) |     4.37 | laser, lenci, MaxOff, next, pavv |
|           26 |     2215 | 2026-09-27 | Galorys         | W   | 0.727      | 0.363        | 0.054 (0.014)    | 0.679 (0.179)    | -         |    18.55 | laser, lenci, MaxOff, next, pavv |
|           25 |     2222 | 2026-09-27 | BESTIA Academy  | L   | 0.727      | -            | -                | -                | -         |   -18.84 | laser, lenci, MaxOff, next, pavv |
|           24 |     2346 | 2026-09-25 | Turma do Pagode | W   | 0.714      | 0.363        | 0.027 (0.007)    | 0.309 (0.080)    | -         |    12.45 | laser, lenci, MaxOff, next, pavv |
|           23 |     2381 | 2026-09-25 | QUINTESSÊNCIA   | W   | 0.712      | 0.354        | 0.003 (0.001)    | 0.415 (0.105)    | -         |     7.40 | laser, lenci, MaxOff, next, pavv |
|           22 |     2498 | 2026-09-23 | NAOCOPULAS      | W   | 0.700      | 0.363        | 0.006 (0.001)    | -                | -         |    11.08 | laser, lenci, MaxOff, next, pavv |
|           21 |     2512 | 2026-09-23 | JOGA DE TERNO   | W   | 0.699      | -            | -                | -                | -         |     5.17 | laser, lenci, MaxOff, next, pavv |
|           20 |     2564 | 2026-09-22 | ALKA            | W   | 0.694      | 0.363        | 0.007 (0.002)    | 0.288 (0.072)    | -         |     8.32 | laser, lenci, MaxOff, next, pavv |
|           19 |     3332 | 2026-09-05 | ALKA            | L   | 0.579      | -            | -                | -                | -         |   -11.20 | laser, lenci, MaxOff, next, pavv |
|           18 |     3411 | 2026-09-03 | Keyd Stars      | W   | 0.568      | -            | -                | -                | -         |     6.24 | laser, lenci, MaxOff, next, pavv |
|           17 |     3501 | 2026-09-01 | MEIA NOITE      | W   | 0.553      | -            | -                | -                | -         |     5.40 | laser, lenci, MaxOff, next, pavv |
|           16 |     3649 | 2026-08-29 | Zetta           | W   | 0.533      | -            | -                | -                | -         |     2.30 | laser, lenci, MaxOff, next, pavv |
|           15 |     3693 | 2026-08-28 | EHISTO BASE     | L   | 0.527      | -            | -                | -                | -         |   -13.49 | laser, lenci, MaxOff, next, pavv |
|           14 |     3839 | 2026-08-25 | Mansão Maromba  | W   | 0.507      | -            | -                | -                | -         |     1.32 | laser, lenci, MaxOff, next, pavv |
|           13 |     4226 | 2026-08-09 | Grêmio          | L   | 0.400      | -            | -                | -                | -         |   -10.34 | laser, lenci, MaxOff, next, pavv |
|           12 |     4274 | 2026-08-08 | ODDIK Academy   | W   | 0.392      | -            | -                | -                | -         |     1.43 | laser, lenci, MaxOff, next, pavv |
|           11 |     4372 | 2026-08-06 | JOGA DE TERNO   | L   | 0.380      | -            | -                | -                | -         |    -9.21 | laser, lenci, MaxOff, next, pavv |
|           10 |     4433 | 2026-08-03 | Imperial        | L   | 0.360      | -            | -                | -                | -         |    -0.66 | laser, lenci, MaxOff, next, pavv |
|            9 |     4830 | 2026-07-22 | MAGICOS         | L   | 0.280      | -            | -                | -                | -         |    -7.79 | laser, lenci, MaxOff, next, pavv |
|            8 |     4853 | 2026-07-21 | ALKA            | L   | 0.273      | -            | -                | -                | -         |    -6.06 | laser, lenci, MaxOff, next, pavv |
|            7 |     4922 | 2026-07-18 | paiN Academy    | W   | 0.253      | -            | -                | -                | -         |     1.47 | laser, lenci, MaxOff, next, pavv |
|            6 |     4953 | 2026-07-17 | NAOCOPULAS      | L   | 0.247      | -            | -                | -                | -         |    -4.43 | laser, lenci, MaxOff, next, pavv |
|            5 |     5018 | 2026-07-15 | Sementes do Mal | W   | 0.232      | -            | -                | -                | -         |     0.80 | laser, lenci, MaxOff, next, pavv |
|            4 |     5206 | 2026-07-03 | GUARA           | L   | 0.153      | -            | -                | -                | -         |    -4.29 | AGL, lenci, MaxOff, next, pavv   |
|            3 |     5261 | 2026-06-30 | ex-KRÜ          | W   | 0.134      | -            | -                | -                | -         |     0.28 | AGL, lenci, MaxOff, next, pavv   |
|            2 |     5277 | 2026-06-29 | Low Cortisol    | L   | 0.128      | -            | -                | -                | -         |    -3.10 | AGL, lenci, MaxOff, next, pavv   |
|            1 |     5323 | 2026-06-27 | BESTIA Academy  | L   | 0.114      | -            | -                | -                | -         |    -3.10 | AGL, lenci, MaxOff, next, pavv   |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($6,717.79)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.01) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-01 |      0.960 | $2,500.00      | $2,401.06       |
| 2026-10-04 |      0.774 | $1,750.00      | $1,354.58       |
| 2026-09-29 |      0.741 | $4,000.00      | $2,962.16       |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
