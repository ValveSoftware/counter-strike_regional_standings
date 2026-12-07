### Roster Details<br />
Team Name: LFO 10<br />
Roster: BRK, dan1, dottie, flaw, Toshas<br />
Global Rank: [142](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [103]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  877.5<br />
<br />
Final Rank Value (877.5) = Starting Rank Value (1004.2) + Head To Head Adjustments (-126.7)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.395[<sup>1</sup>](#table2)
- Bounty Collected: 0.302[<sup>2</sup>](#table1)
- Opponent Network: 0.189[<sup>2</sup>](#table1)
- LAN Wins: 0.412[<sup>2</sup>](#table1)

The average of these factors is 0.324<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1004.2
- 400 + ( ( 0.324 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1004.2


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent             | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                 |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           53 |        7 | 2026-12-05 | Kappa Bar            | W   | 1.000      | 0.362        | 0.008 (0.003)    | 0.610 (0.221)    | 1 (1.000) |    13.76 | dan1, dottie, flaw, Mann3n, Toshas     |
|           52 |       16 | 2026-12-05 | Kappa Bar            | W   | 1.000      | 0.362        | 0.008 (0.003)    | 0.610 (0.221)    | 1 (1.000) |    14.41 | dan1, dottie, flaw, Mann3n, Toshas     |
|           51 |       28 | 2026-12-04 | Coinstep             | W   | 1.000      | -            | -                | -                | 1 (1.000) |    11.50 | dan1, dottie, flaw, Mann3n, Toshas     |
|           50 |       41 | 2026-12-04 | XEPT                 | W   | 1.000      | -            | -                | -                | 1 (1.000) |    12.19 | dan1, dottie, flaw, Mann3n, Toshas     |
|           49 |       92 | 2026-11-30 | MOUZ NXT             | L   | 1.000      | -            | -                | -                | -         |   -13.50 | BRK, dan1, dottie, flaw, Toshas        |
|           48 |      122 | 2026-11-29 | Drama                | W   | 1.000      | -            | -                | -                | 0 (0.000) |    14.35 | BRK, dan1, dottie, flaw, Toshas        |
|           47 |      184 | 2026-11-26 | DONSTU               | L   | 1.000      | -            | -                | -                | -         |   -16.92 | BRK, dan1, dottie, flaw, Toshas        |
|           46 |      204 | 2026-11-25 | Drama                | W   | 1.000      | -            | -                | -                | 0 (0.000) |    14.85 | BRK, dan1, dottie, flaw, Toshas        |
|           45 |      222 | 2026-11-24 | Lunacy               | L   | 1.000      | -            | -                | -                | -         |   -13.58 | BRK, dan1, dottie, flaw, Toshas        |
|           44 |      310 | 2026-11-20 | KUUSAMO              | W   | 1.000      | -            | -                | -                | 0 (0.000) |     9.83 | BRK, dan1, dottie, flaw, Toshas        |
|           43 |      335 | 2026-11-19 | Noir Verse           | W   | 1.000      | 0.344        | 0.011 (0.004)    | 0.864 (0.297)    | 0 (0.000) |    16.91 | BRK, dan1, dottie, flaw, Toshas        |
|           42 |      460 | 2026-11-13 | Azuolas              | L   | 1.000      | -            | -                | -                | -         |   -19.51 | BRK, dan1, dottie, flaw, Sapec         |
|           41 |      536 | 2026-11-12 | MOUZ NXT             | L   | 1.000      | -            | -                | -                | -         |   -16.76 | BRK, dan1, dottie, flaw, Sapec         |
|           40 |      558 | 2026-11-11 | ex-RUSTEC            | L   | 1.000      | -            | -                | -                | -         |   -12.47 | BRK, dan1, dottie, flaw, Sapec         |
|           39 |      589 | 2026-11-10 | NAVI Junior          | L   | 1.000      | -            | -                | -                | -         |    -7.33 | BRK, dan1, dottie, flaw, Sapec         |
|           38 |      598 | 2026-11-09 | MOUZ NXT             | L   | 1.000      | -            | -                | -                | -         |   -18.83 | BRK, dan1, dottie, flaw, Sapec         |
|           37 |      606 | 2026-11-09 | Prestige             | W   | 1.000      | 0.344        | 0.006 (0.002)    | -                | 0 (0.000) |    14.40 | BRK, dottie, flaw, Mann3n, Sapec       |
|           36 |      661 | 2026-11-07 | SAW Youngsters       | W   | 0.999      | 0.344        | -                | 0.404 (0.139)    | 0 (0.000) |    14.53 | BRK, dan1, dottie, flaw, Sapec         |
|           35 |      690 | 2026-11-06 | MASONIC              | W   | 0.992      | -            | -                | -                | -         |     8.69 | BRK, dan1, dottie, flaw, Sapec         |
|           34 |      759 | 2026-11-03 | Four Magic           | L   | 0.973      | -            | -                | -                | -         |   -22.03 | BRK, dan1, dottie, flaw, Toshas        |
|           33 |      778 | 2026-11-03 | benched gods         | L   | 0.971      | -            | -                | -                | -         |   -22.31 | dottie, flaw, Mann3n, Realyummy, Sapec |
|           32 |      793 | 2026-11-02 | Illyrians            | L   | 0.966      | -            | -                | -                | -         |   -14.61 | dottie, flaw, Mann3n, Realyummy, Sapec |
|           31 |      814 | 2026-11-01 | Azuolas              | L   | 0.960      | -            | -                | -                | -         |   -21.84 | dottie, flaw, Mann3n, Realyummy, Sapec |
|           30 |      908 | 2026-10-30 | FOKUS                | L   | 0.945      | -            | -                | -                | -         |    -4.93 | dan1, dottie, flaw, L00m1, Sapec       |
|           29 |      968 | 2026-10-28 | 6yuBoJlbl            | W   | 0.932      | 0.384        | 0.010 (0.004)    | -                | -         |     8.56 | dan1, dottie, flaw, L00m1, Sapec       |
|           28 |     1017 | 2026-10-26 | ex-6666              | W   | 0.918      | 0.384        | -                | 0.524 (0.185)    | -         |    13.42 | dan1, dottie, flaw, Realyummy, Sapec   |
|           27 |     1048 | 2026-10-25 | Spirit Academy       | L   | 0.911      | -            | -                | -                | -         |   -11.01 | dottie, flaw, L00m1, Mann3n, Sapec     |
|           26 |     1098 | 2026-10-23 | WBT Academy          | L   | 0.899      | -            | -                | -                | -         |   -13.46 | dottie, L00m1, Mann3n, Sapec, Toshas   |
|           25 |     1112 | 2026-10-23 | FORZE Reload         | L   | 0.897      | -            | -                | -                | -         |    -6.87 | dan1, dottie, L00m1, Mann3n, Sapec     |
|           24 |     1207 | 2026-10-21 | BAKS                 | W   | 0.884      | 0.384        | 0.013 (0.004)    | 0.990 (0.336)    | -         |    18.14 | dan1, dottie, L00m1, Mann3n, Sapec     |
|           23 |     1382 | 2026-10-17 | Lunacy               | L   | 0.858      | -            | -                | -                | -         |   -17.23 | dottie, flaw, Mann3n, redzy, Sapec     |
|           22 |     1459 | 2026-10-15 | Gothic               | W   | 0.845      | -            | -                | -                | -         |     5.45 | dottie, flaw, L00m1, Mann3n, Sapec     |
|           21 |     1500 | 2026-10-14 | FORZE Reload         | L   | 0.839      | -            | -                | -                | -         |    -6.92 | dottie, flaw, L00m1, Mann3n, Sapec     |
|           20 |     2416 | 2026-09-25 | Phantom Academy      | L   | 0.710      | -            | -                | -                | -         |   -16.09 | dottie, flaw, Sapec, tevsii, Toshas    |
|           19 |     2705 | 2026-09-19 | Nexus                | L   | 0.671      | -            | -                | -                | -         |    -4.38 | dottie, flaw, Sapec, tevsii, Toshas    |
|           18 |     2874 | 2026-09-15 | Vexar                | W   | 0.644      | -            | -                | -                | -         |     4.11 | dottie, flaw, Sapec, tevsii, Toshas    |
|           17 |     2927 | 2026-09-13 | NAVI Junior          | L   | 0.633      | -            | -                | -                | -         |    -7.26 | dottie, flaw, L00m1, Sapec, Toshas     |
|           16 |     2993 | 2026-09-12 | Privateer            | W   | 0.625      | -            | -                | -                | -         |     2.72 | dottie, flaw, L00m1, Sapec, Toshas     |
|           15 |     3022 | 2026-09-11 | Bushido Wildcats     | L   | 0.620      | -            | -                | -                | -         |   -10.59 | dottie, flaw, L00m1, Sapec, Toshas     |
|           14 |     3191 | 2026-09-09 | ex-ENCE              | L   | 0.603      | -            | -                | -                | -         |    -8.37 | dottie, flaw, L00m1, Sapec, Toshas     |
|           13 |     3209 | 2026-09-08 | ex-RUSTEC            | L   | 0.599      | -            | -                | -                | -         |   -12.39 | dottie, flaw, L00m1, Sapec, Toshas     |
|           12 |     3214 | 2026-09-08 | SAW Youngsters       | L   | 0.598      | -            | -                | -                | -         |   -14.34 | dottie, flaw, L00m1, Sapec, Toshas     |
|           11 |     3235 | 2026-09-07 | ex-ENCE              | W   | 0.592      | 0.354        | 0.011 (0.002)    | 0.571 (0.120)    | -         |     9.94 | dottie, flaw, L00m1, Sapec, Toshas     |
|           10 |     3347 | 2026-09-05 | Phantom Academy      | L   | 0.577      | -            | -                | -                | -         |   -16.05 | dottie, flaw, L00m1, Sapec, Toshas     |
|            9 |     3505 | 2026-09-01 | Virtus.pro           | W   | 0.553      | 0.317        | 0.105 (0.018)    | 0.644 (0.113)    | -         |    14.49 | dottie, flaw, L00m1, Sapec, Toshas     |
|            8 |     3515 | 2026-09-01 | Inner Circle Academy | W   | 0.552      | 0.317        | 0.011 (0.002)    | 0.778 (0.136)    | -         |     8.54 | dottie, flaw, L00m1, Sapec, Toshas     |
|            7 |     3536 | 2026-08-31 | Azuolas              | W   | 0.546      | -            | -                | -                | -         |     4.31 | dottie, flaw, L00m1, Sapec, Toshas     |
|            6 |     3577 | 2026-08-30 | Misa                 | W   | 0.540      | -            | -                | -                | -         |     3.64 | dottie, flaw, L00m1, Sapec, Toshas     |
|            5 |     3601 | 2026-08-30 | MOUZ NXT             | W   | 0.538      | 0.317        | -                | 0.692 (0.118)    | -         |     5.57 | dottie, flaw, L00m1, Sapec, Toshas     |
|            4 |     4007 | 2026-08-19 | Fire Flux            | L   | 0.465      | -            | -                | -                | -         |   -10.83 | dottie, flaw, L00m1, Sapec, Toshas     |
|            3 |     4023 | 2026-08-18 | Omega                | W   | 0.460      | 0.317        | 0.043 (0.006)    | -                | -         |     8.87 | dottie, flaw, Mikanix, Sapec, Toshas   |
|            2 |     4038 | 2026-08-18 | PCIFIC               | L   | 0.458      | -            | -                | -                | -         |    -7.82 | dottie, flaw, Mikanix, Sapec, Toshas   |
|            1 |     4043 | 2026-08-18 | Honvéd               | L   | 0.458      | -            | -                | -                | -         |   -11.61 | dottie, flaw, GeGo, L00m1, Toshas      |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($13,934.81)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.03) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-12-05 |      1.000 | $9,923.00      | $9,923.00       |
| 2026-10-23 |      0.900 | $2,000.00      | $1,799.06       |
| 2026-09-01 |      0.553 | $4,000.00      | $2,212.76       |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
