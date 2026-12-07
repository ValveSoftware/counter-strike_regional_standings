### Roster Details<br />
Team Name: NAVI Junior<br />
Roster: FAZERY, kodak, MahaR, skizzyee, yoki<br />
Global Rank: [82](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [57]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  1058.0<br />
<br />
Final Rank Value (1058.0) = Starting Rank Value (1162.2) + Head To Head Adjustments (-104.2)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.333[<sup>1</sup>](#table2)
- Bounty Collected: 0.327[<sup>2</sup>](#table1)
- Opponent Network: 0.207[<sup>2</sup>](#table1)
- LAN Wins: 0.770[<sup>2</sup>](#table1)

The average of these factors is 0.409<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1162.2
- 400 + ( ( 0.409 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1162.2


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent         | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                    |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           53 |      531 | 2026-11-12 | MOUZ NXT         | L   | 1.000      | -            | -                | -                | -         |   -24.75 | kodak, MahaR, r3kv1em, skizzyee, snatchie |
|           52 |      589 | 2026-11-10 | LFO 10           | W   | 1.000      | 0.371        | 0.029 (0.011)    | 0.647 (0.240)    | -         |     7.33 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           51 |      697 | 2026-11-06 | FORZE Reload     | L   | 0.991      | -            | -                | -                | -         |   -13.77 | FAZERY, kodak, MahaR, r3kv1em, skizzyee   |
|           50 |     1629 | 2026-10-10 | FaZe             | L   | 0.813      | -            | -                | -                | -         |    -3.02 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           49 |     1635 | 2026-10-10 | Sangal           | W   | 0.812      | 0.349        | 0.067 (0.019)    | 0.855 (0.242)    | 1 (0.812) |    20.49 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           48 |     1649 | 2026-10-10 | FaZe             | L   | 0.811      | -            | -                | -                | -         |    -2.80 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           47 |     1693 | 2026-10-09 | G2 Ares          | W   | 0.805      | 0.349        | -                | 0.743 (0.209)    | 1 (0.805) |     9.45 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           46 |     1741 | 2026-10-08 | WBT              | W   | 0.799      | 0.349        | 0.032 (0.009)    | -                | 1 (0.799) |    16.33 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           45 |     1783 | 2026-10-07 | Sangal           | W   | 0.793      | 0.349        | 0.067 (0.019)    | 0.855 (0.237)    | 1 (0.793) |    21.25 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           44 |     1791 | 2026-10-07 | Lazer Cats       | W   | 0.793      | -            | -                | -                | 1 (0.793) |    13.34 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           43 |     1802 | 2026-10-07 | Famalicão        | W   | 0.793      | -            | -                | -                | 1 (0.793) |     7.72 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           42 |     1807 | 2026-10-07 | RBLS             | L   | 0.792      | -            | -                | -                | -         |    -8.63 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           41 |     1812 | 2026-10-07 | SAW              | W   | 0.792      | 0.349        | 0.040 (0.011)    | 0.622 (0.172)    | 1 (0.792) |    20.10 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           40 |     2041 | 2026-10-02 | SAW              | L   | 0.757      | -            | -                | -                | -         |    -4.14 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           39 |     2082 | 2026-10-01 | aimclub          | L   | 0.751      | -            | -                | -                | -         |    -9.64 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           38 |     2086 | 2026-10-01 | Falcons Force    | W   | 0.751      | -            | -                | -                | 1 (0.751) |     7.36 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           37 |     2091 | 2026-10-01 | PURE             | L   | 0.751      | -            | -                | -                | -         |    -9.20 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           36 |     2095 | 2026-10-01 | ABT              | W   | 0.750      | -            | -                | -                | 1 (0.750) |     4.43 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           35 |     2099 | 2026-10-01 | Next Up          | L   | 0.750      | -            | -                | -                | -         |   -22.03 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           34 |     2148 | 2026-09-29 | Fire Flux        | L   | 0.740      | -            | -                | -                | -         |   -17.37 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           33 |     2200 | 2026-09-28 | Chaos Enforcers  | W   | 0.731      | -            | -                | -                | -         |     1.17 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           32 |     2464 | 2026-09-24 | Iberian Soul     | L   | 0.704      | -            | -                | -                | -         |    -4.92 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           31 |     2539 | 2026-09-23 | G2 Ares          | W   | 0.698      | 0.384        | -                | 0.743 (0.199)    | -         |     8.02 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           30 |     2628 | 2026-09-21 | Lunacy           | W   | 0.686      | 0.384        | 0.008 (0.002)    | 0.785 (0.207)    | -         |     5.05 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           29 |     2673 | 2026-09-20 | Bushido Wildcats | L   | 0.676      | -            | -                | -                | -         |   -13.82 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           28 |     2694 | 2026-09-19 | Leo              | L   | 0.672      | -            | -                | -                | -         |   -14.76 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           27 |     2724 | 2026-09-18 | Banger Gang      | W   | 0.666      | -            | -                | -                | -         |     1.24 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           26 |     2741 | 2026-09-18 | QUAZAR           | L   | 0.665      | -            | -                | -                | -         |   -10.53 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           25 |     2749 | 2026-09-18 | ex-RUSTEC        | L   | 0.664      | -            | -                | -                | -         |   -15.06 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           24 |     2843 | 2026-09-16 | XMETA            | W   | 0.651      | 0.384        | 0.016 (0.004)    | 0.861 (0.215)    | -         |     5.00 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           23 |     2899 | 2026-09-14 | Falcons Force    | W   | 0.639      | -            | -                | -                | -         |     5.27 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           22 |     2904 | 2026-09-14 | Bushido Wildcats | W   | 0.638      | 0.371        | 0.016 (0.004)    | 0.863 (0.204)    | -         |     6.74 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           21 |     2927 | 2026-09-13 | LFO 10           | W   | 0.633      | 0.344        | 0.029 (0.006)    | 0.647 (0.141)    | -         |     7.26 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           20 |     2945 | 2026-09-13 | Falcons Force    | L   | 0.631      | -            | -                | -                | -         |   -14.58 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           19 |     2976 | 2026-09-12 | Bushido Wildcats | L   | 0.626      | -            | -                | -                | -         |   -13.71 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           18 |     3046 | 2026-09-11 | Privateer        | W   | 0.618      | -            | -                | -                | -         |     1.46 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           17 |     3085 | 2026-09-10 | OLDBOYS PL       | W   | 0.613      | -            | -                | -                | -         |     0.84 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           16 |     3159 | 2026-09-09 | Fire Flux        | L   | 0.605      | -            | -                | -                | -         |   -15.91 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           15 |     3211 | 2026-09-08 | Bushido Wildcats | L   | 0.598      | -            | -                | -                | -         |   -13.73 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           14 |     3310 | 2026-09-06 | Mai Tai          | W   | 0.584      | -            | -                | -                | -         |     0.56 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           13 |     3333 | 2026-09-05 | Banger Gang      | W   | 0.579      | -            | -                | -                | -         |     0.62 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           12 |     4275 | 2026-08-08 | LPH              | L   | 0.392      | -            | -                | -                | -         |   -11.11 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           11 |     4309 | 2026-08-07 | UNiTY            | L   | 0.386      | -            | -                | -                | -         |    -7.45 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|           10 |     4330 | 2026-08-07 | BRUTE            | W   | 0.385      | 0.345        | 0.019 (0.002)    | -                | 1 (0.385) |     4.67 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|            9 |     4376 | 2026-08-06 | WBT              | L   | 0.379      | -            | -                | -                | -         |    -5.64 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|            8 |     4383 | 2026-08-06 | eSuba            | L   | 0.378      | -            | -                | -                | -         |   -11.52 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|            7 |     4396 | 2026-08-05 | GamersLab        | W   | 0.372      | -            | -                | -                | -         |     0.31 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|            6 |     4405 | 2026-08-05 | MAYBE            | W   | 0.371      | -            | -                | -                | -         |     1.78 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|            5 |     4654 | 2026-07-28 | ASTRAL           | L   | 0.318      | -            | -                | -                | -         |    -7.78 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|            4 |     4668 | 2026-07-27 | MOUZ NXT         | W   | 0.313      | -            | -                | -                | -         |     1.68 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|            3 |     4673 | 2026-07-27 | LEO SE           | W   | 0.312      | -            | -                | -                | -         |     0.26 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|            2 |     4678 | 2026-07-27 | BRUTE            | L   | 0.312      | -            | -                | -                | -         |    -6.41 | FAZERY, kodak, MahaR, skizzyee, yoki      |
|            1 |     5448 | 2026-06-19 | Fire Flux        | L   | 0.060      | -            | -                | -                | -         |    -1.64 | FAZERY, kodak, MahaR, skizzyee, yoki      |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($4,709.22)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.01) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-10-10 |      0.813 | $3,407.00      | $2,769.53       |
| 2026-09-30 |      0.747 | $2,500.00      | $1,866.53       |
| 2026-06-21 |      0.073 | $1,000.00      | $73.16          |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
