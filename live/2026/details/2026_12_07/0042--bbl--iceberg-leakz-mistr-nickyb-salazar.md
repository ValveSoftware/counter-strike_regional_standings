### Roster Details<br />
Team Name: BBL<br />
Roster: IceBerg, leakz, MistR, NickyB, salazar<br />
Global Rank: [42](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [32]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  1310.1<br />
<br />
Final Rank Value (1310.1) = Starting Rank Value (1274.5) + Head To Head Adjustments (35.6)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.385[<sup>1</sup>](#table2)
- Bounty Collected: 0.438[<sup>2</sup>](#table1)
- Opponent Network: 0.224[<sup>2</sup>](#table1)
- LAN Wins: 0.831[<sup>2</sup>](#table1)

The average of these factors is 0.470<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1274.5
- 400 + ( ( 0.470 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1274.5


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent          | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                 |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           64 |      268 | 2026-11-21 | SINNERS           | L   | 1.000      | -            | -                | -                | -         |   -12.95 | IceBerg, leakz, MistR, NickyB, salazar |
|           63 |      340 | 2026-11-18 | Envy              | W   | 1.000      | 0.404        | 0.193 (0.078)    | -                | 1 (1.000) |    16.84 | IceBerg, leakz, MistR, NickyB, salazar |
|           62 |      360 | 2026-11-17 | Phantom           | W   | 1.000      | 0.404        | 0.043 (0.017)    | 0.587 (0.237)    | 1 (1.000) |    11.18 | IceBerg, leakz, MistR, NickyB, salazar |
|           61 |      470 | 2026-11-13 | STATE             | L   | 1.000      | -            | -                | -                | -         |   -24.83 | IceBerg, leakz, MistR, NickyB, salazar |
|           60 |      493 | 2026-11-12 | PRIVATE           | W   | 1.000      | -            | -                | -                | -         |    13.84 | IceBerg, leakz, MistR, NickyB, salazar |
|           59 |      500 | 2026-11-12 | RBLS              | W   | 1.000      | -            | -                | -                | -         |     9.51 | IceBerg, leakz, MistR, NickyB, salazar |
|           58 |      542 | 2026-11-11 | magic             | L   | 1.000      | -            | -                | -                | -         |   -15.62 | IceBerg, leakz, MistR, NickyB, salazar |
|           57 |      546 | 2026-11-11 | 33                | W   | 1.000      | -            | -                | -                | -         |     4.76 | IceBerg, leakz, MistR, NickyB, salazar |
|           56 |      564 | 2026-11-10 | WW                | W   | 1.000      | -            | -                | -                | -         |     3.52 | IceBerg, leakz, MistR, NickyB, salazar |
|           55 |      571 | 2026-11-10 | INFINITE          | W   | 1.000      | -            | -                | -                | -         |     7.83 | IceBerg, leakz, MistR, NickyB, salazar |
|           54 |     1179 | 2026-10-21 | HEROIC            | L   | 0.886      | -            | -                | -                | -         |    -6.31 | IceBerg, leakz, MistR, NickyB, salazar |
|           53 |     1220 | 2026-10-20 | Luminosity        | W   | 0.880      | 0.407        | 0.135 (0.048)    | -                | 1 (0.880) |    17.21 | IceBerg, leakz, MistR, NickyB, salazar |
|           52 |     1253 | 2026-10-20 | BC.Game           | L   | 0.878      | -            | -                | -                | -         |   -13.91 | IceBerg, leakz, MistR, NickyB, salazar |
|           51 |     1282 | 2026-10-19 | Betclic           | W   | 0.872      | -            | -                | -                | -         |    12.20 | IceBerg, leakz, MistR, NickyB, salazar |
|           50 |     1355 | 2026-10-17 | ex-RUSTEC         | W   | 0.860      | -            | -                | -                | -         |     3.72 | IceBerg, leakz, MistR, NickyB, salazar |
|           49 |     1411 | 2026-10-16 | EYEBALLERS        | W   | 0.852      | -            | -                | -                | -         |     6.21 | IceBerg, leakz, MistR, NickyB, salazar |
|           48 |     1543 | 2026-10-13 | JiJieHao          | L   | 0.832      | -            | -                | -                | -         |   -10.68 | IceBerg, leakz, MistR, NickyB, salazar |
|           47 |     1549 | 2026-10-13 | Liquid            | L   | 0.831      | -            | -                | -                | -         |    -4.41 | IceBerg, leakz, MistR, NickyB, salazar |
|           46 |     1938 | 2026-10-03 | Ninjas in Pyjamas | L   | 0.765      | -            | -                | -                | -         |    -6.71 | Boye, IceBerg, leakz, NickyB, salazar  |
|           45 |     1946 | 2026-10-03 | BC.Game           | W   | 0.764      | -            | -                | -                | 1 (0.764) |    11.37 | Boye, IceBerg, leakz, NickyB, salazar  |
|           44 |     1956 | 2026-10-02 | FOKUS             | W   | 0.760      | 0.371        | 0.075 (0.021)    | 0.786 (0.221)    | 1 (0.760) |     9.69 | Boye, IceBerg, leakz, NickyB, salazar  |
|           43 |     1969 | 2026-10-02 | Ninjas in Pyjamas | L   | 0.759      | -            | -                | -                | -         |    -6.72 | Boye, IceBerg, leakz, NickyB, salazar  |
|           42 |     1989 | 2026-10-02 | HAVU              | W   | 0.759      | -            | -                | -                | 1 (0.759) |     3.12 | Boye, IceBerg, leakz, NickyB, salazar  |
|           41 |     2010 | 2026-10-02 | XEPT              | W   | 0.758      | -            | -                | -                | 1 (0.758) |     0.17 | Boye, IceBerg, leakz, NickyB, salazar  |
|           40 |     2015 | 2026-10-02 | SportsBetExpert   | W   | 0.758      | -            | -                | -                | 1 (0.758) |     6.27 | Boye, IceBerg, leakz, NickyB, salazar  |
|           39 |     2024 | 2026-10-02 | Sangal            | L   | 0.758      | -            | -                | -                | -         |   -10.04 | Boye, IceBerg, leakz, NickyB, salazar  |
|           38 |     2237 | 2026-09-27 | SINNERS           | L   | 0.725      | -            | -                | -                | -         |    -8.86 | Boye, IceBerg, leakz, NickyB, salazar  |
|           37 |     2375 | 2026-09-25 | BRUTE             | W   | 0.712      | -            | -                | -                | -         |     4.64 | Boye, IceBerg, leakz, NickyB, salazar  |
|           36 |     2398 | 2026-09-25 | 100 Thieves       | L   | 0.711      | -            | -                | -                | -         |    -6.19 | Boye, IceBerg, leakz, NickyB, salazar  |
|           35 |     2587 | 2026-09-22 | Johnny Speeds     | W   | 0.692      | -            | -                | -                | 1 (0.692) |     2.90 | Boye, IceBerg, leakz, NickyB, salazar  |
|           34 |     2607 | 2026-09-22 | HEROIC            | L   | 0.692      | -            | -                | -                | -         |    -5.58 | Boye, IceBerg, leakz, NickyB, salazar  |
|           33 |     2618 | 2026-09-22 | Virtus.pro        | W   | 0.691      | 0.450        | 0.105 (0.033)    | 0.644 (0.200)    | 1 (0.691) |    11.88 | Boye, IceBerg, leakz, NickyB, salazar  |
|           32 |     2703 | 2026-09-19 | Luminosity        | L   | 0.671      | -            | -                | -                | -         |    -7.84 | Boye, IceBerg, leakz, NickyB, salazar  |
|           31 |     2731 | 2026-09-18 | Liquid            | W   | 0.666      | 0.500        | 0.309 (0.103)    | 0.645 (0.215)    | -         |    17.50 | Boye, IceBerg, leakz, NickyB, salazar  |
|           30 |     2735 | 2026-09-18 | EYEBALLERS        | W   | 0.665      | -            | -                | -                | -         |     4.65 | Boye, IceBerg, leakz, NickyB, salazar  |
|           29 |     2740 | 2026-09-18 | Envy              | L   | 0.665      | -            | -                | -                | -         |    -7.56 | Boye, IceBerg, leakz, NickyB, salazar  |
|           28 |     2755 | 2026-09-18 | INFINITE          | W   | 0.664      | -            | -                | -                | -         |     7.09 | Boye, IceBerg, leakz, NickyB, salazar  |
|           27 |     2760 | 2026-09-18 | Inner Circle      | L   | 0.663      | -            | -                | -                | -         |    -8.69 | Boye, IceBerg, leakz, NickyB, salazar  |
|           26 |     2953 | 2026-09-13 | HOTU              | L   | 0.631      | -            | -                | -                | -         |    -5.75 | Boye, IceBerg, leakz, NickyB, salazar  |
|           25 |     2994 | 2026-09-12 | Wildcard          | W   | 0.625      | 0.769        | 0.098 (0.047)    | 0.348 (0.167)    | -         |    11.01 | Boye, IceBerg, leakz, NickyB, salazar  |
|           24 |     3095 | 2026-09-10 | Envy              | W   | 0.612      | 0.769        | 0.193 (0.091)    | 0.404 (0.190)    | -         |    13.13 | Boye, IceBerg, leakz, NickyB, salazar  |
|           23 |     3155 | 2026-09-09 | 100 Thieves       | W   | 0.605      | 0.769        | 0.153 (0.071)    | 0.928 (0.432)    | -         |    14.71 | Boye, IceBerg, leakz, NickyB, salazar  |
|           22 |     3284 | 2026-09-06 | SINNERS           | L   | 0.586      | -            | -                | -                | -         |    -6.98 | Boye, IceBerg, leakz, NickyB, salazar  |
|           21 |     3299 | 2026-09-06 | LUNTIKI           | W   | 0.585      | 0.624        | -                | 0.626 (0.229)    | -         |     8.12 | Boye, IceBerg, leakz, NickyB, salazar  |
|           20 |     3346 | 2026-09-05 | fnatic            | L   | 0.577      | -            | -                | -                | -         |    -5.18 | Boye, IceBerg, leakz, NickyB, salazar  |
|           19 |     3399 | 2026-09-04 | Walczaki          | W   | 0.571      | -            | -                | -                | -         |     0.85 | Boye, IceBerg, leakz, NickyB, salazar  |
|           18 |     3561 | 2026-08-31 | Black Phoenix     | L   | 0.544      | -            | -                | -                | -         |    -7.77 | Boye, IceBerg, leakz, NickyB, salazar  |
|           17 |     3873 | 2026-08-24 | CYBERSHOKE        | L   | 0.499      | -            | -                | -                | -         |   -13.58 | Boye, IceBerg, leakz, NickyB, salazar  |
|           16 |     4249 | 2026-08-09 | GenOne            | L   | 0.398      | -            | -                | -                | -         |    -9.16 | Boye, IceBerg, leakz, NickyB, salazar  |
|           15 |     4291 | 2026-08-08 | OG                | W   | 0.391      | -            | -                | -                | -         |     0.64 | Boye, IceBerg, leakz, NickyB, salazar  |
|           14 |     4324 | 2026-08-07 | Passion Chicha    | W   | 0.386      | -            | -                | -                | -         |     0.09 | Boye, IceBerg, leakz, NickyB, salazar  |
|           13 |     4748 | 2026-07-25 | Aurora            | L   | 0.298      | -            | -                | -                | -         |    -0.38 | Boye, IceBerg, leakz, NickyB, salazar  |
|           12 |     4789 | 2026-07-24 | Nuclear TigeRES   | W   | 0.292      | 0.624        | 0.075 (0.014)    | 0.975 (0.177)    | -         |     3.22 | Boye, IceBerg, leakz, NickyB, salazar  |
|           11 |     4812 | 2026-07-23 | Ninjas in Pyjamas | L   | 0.285      | -            | -                | -                | -         |    -1.82 | Altekz, Boye, IceBerg, leakz, salazar  |
|           10 |     4836 | 2026-07-22 | Nuclear TigeRES   | W   | 0.279      | 0.624        | -                | 0.975 (0.170)    | -         |     3.05 | Altekz, Boye, IceBerg, leakz, salazar  |
|            9 |     4894 | 2026-07-19 | Belgium           | W   | 0.259      | -            | -                | -                | -         |     0.06 | IceBerg, leakz, Lucky, salazar, Vster  |
|            8 |     5311 | 2026-06-28 | DENDELE           | W   | 0.119      | -            | -                | -                | -         |     2.52 | Boye, IceBerg, leakz, NickyB, salazar  |
|            7 |     5324 | 2026-06-27 | Acend             | L   | 0.114      | -            | -                | -                | -         |    -3.00 | Boye, IceBerg, leakz, NickyB, salazar  |
|            6 |     5362 | 2026-06-25 | Walczaki          | W   | 0.099      | -            | -                | -                | -         |     0.12 | Boye, IceBerg, leakz, NickyB, salazar  |
|            5 |     5389 | 2026-06-24 | FOKUS             | W   | 0.092      | -            | -                | -                | -         |     1.12 | Boye, IceBerg, leakz, NickyB, salazar  |
|            4 |     5406 | 2026-06-23 | Betclic           | W   | 0.085      | -            | -                | -                | -         |     1.16 | Boye, IceBerg, leakz, NickyB, salazar  |
|            3 |     5421 | 2026-06-21 | K27               | L   | 0.071      | -            | -                | -                | -         |    -0.88 | Boye, IceBerg, leakz, NickyB, salazar  |
|            2 |     5434 | 2026-06-20 | Inner Circle      | W   | 0.065      | -            | -                | -                | -         |     1.12 | Boye, IceBerg, leakz, NickyB, salazar  |
|            1 |     5463 | 2026-06-18 | KOLESIE           | W   | 0.052      | -            | -                | -                | -         |     0.04 | Boye, IceBerg, leakz, NickyB, salazar  |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($11,991.50)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.03) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-22 |      1.000 | $1,951.00      | $1,951.00       |
| 2026-10-03 |      0.766 | $1,500.00      | $1,149.43       |
| 2026-09-28 |      0.732 | $1,200.00      | $878.55         |
| 2026-09-26 |      0.720 | $4,000.00      | $2,879.29       |
| 2026-09-23 |      0.701 | $4,750.00      | $3,327.97       |
| 2026-06-28 |      0.120 | $15,000.00     | $1,805.26       |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
