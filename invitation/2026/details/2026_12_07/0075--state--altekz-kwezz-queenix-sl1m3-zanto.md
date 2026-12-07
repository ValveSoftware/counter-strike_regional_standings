### Roster Details<br />
Team Name: STATE<br />
Roster: Altekz, kwezz, Queenix, sL1m3, Zanto<br />
Global Rank: [75](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [53]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  1081.3<br />
<br />
Final Rank Value (1081.3) = Starting Rank Value (1062.6) + Head To Head Adjustments (18.7)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.405[<sup>1</sup>](#table2)
- Bounty Collected: 0.293[<sup>2</sup>](#table1)
- Opponent Network: 0.130[<sup>2</sup>](#table1)
- LAN Wins: 0.595[<sup>2</sup>](#table1)

The average of these factors is 0.356<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1062.6
- 400 + ( ( 0.356 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1062.6


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent         | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           32 |      274 | 2026-11-21 | EAC              | W   | 1.000      | 0.345        | 0.006 (0.002)    | 0.101 (0.035)    | 1 (1.000) |     4.92 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           31 |      283 | 2026-11-21 | XI               | W   | 1.000      | 0.345        | 0.004 (0.001)    | -                | 1 (1.000) |     3.42 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           30 |      303 | 2026-11-20 | MASONIC          | W   | 1.000      | 0.345        | -                | 0.220 (0.076)    | 1 (1.000) |     4.25 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           29 |      456 | 2026-11-13 | 33               | L   | 1.000      | -            | -                | -                | -         |   -17.27 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           28 |      470 | 2026-11-13 | BBL              | W   | 1.000      | 0.143        | 0.025 (0.004)    | 0.774 (0.111)    | 0 (0.000) |    24.83 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           27 |      494 | 2026-11-12 | SAW              | W   | 1.000      | 0.143        | 0.040 (0.006)    | 0.622 (0.089)    | -         |    22.62 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           26 |      501 | 2026-11-12 | Orda             | W   | 1.000      | -            | -                | -                | -         |     2.51 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           25 |     1033 | 2026-10-25 | The Last Resort  | W   | 0.913      | 0.347        | 0.020 (0.006)    | 0.537 (0.170)    | 1 (0.913) |    12.45 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           24 |     1041 | 2026-10-25 | G2 Ares          | W   | 0.912      | 0.347        | 0.007 (0.002)    | 0.743 (0.235)    | 1 (0.912) |    11.18 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           23 |     1065 | 2026-10-24 | The Last Resort  | L   | 0.906      | -            | -                | -                | -         |   -15.98 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           22 |     1081 | 2026-10-24 | overTIME         | W   | 0.904      | -            | -                | -                | 1 (0.904) |     2.82 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           21 |     1841 | 2026-10-07 | HOTU             | L   | 0.791      | -            | -                | -                | -         |    -2.62 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           20 |     2318 | 2026-09-26 | G2 Ares          | W   | 0.718      | 0.315        | 0.007 (0.002)    | 0.743 (0.168)    | -         |     9.06 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           19 |     2359 | 2026-09-25 | BAKS             | L   | 0.713      | -            | -                | -                | -         |   -10.62 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           18 |     2370 | 2026-09-25 | Famalicão        | W   | 0.712      | 0.315        | 0.006 (0.001)    | 0.216 (0.048)    | -         |     6.91 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           17 |     2501 | 2026-09-23 | Illyrians        | L   | 0.700      | -            | -                | -                | -         |   -15.71 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           16 |     2537 | 2026-09-23 | Hype Tech        | W   | 0.698      | 0.371        | 0.048 (0.012)    | 1.000 (0.259)    | -         |    10.38 | Altekz, kwezz, Queenix, sL1m3, Zanto  |
|           15 |     2590 | 2026-09-22 | KAMUI            | W   | 0.692      | -            | -                | -                | -         |     3.16 | Dengzoe, kwezz, Queenix, sL1m3, Zanto |
|           14 |     2667 | 2026-09-20 | Toobisie         | W   | 0.678      | -            | -                | -                | -         |     2.19 | Dengzoe, kwezz, Queenix, sL1m3, Zanto |
|           13 |     3655 | 2026-08-29 | Hype Tech        | L   | 0.532      | -            | -                | -                | -         |    -9.04 | kwezz, Patti, Queenix, sL1m3, Zanto   |
|           12 |     3666 | 2026-08-29 | 9INE             | L   | 0.531      | -            | -                | -                | -         |   -10.54 | kwezz, Patti, Queenix, sL1m3, Zanto   |
|           11 |     3717 | 2026-08-28 | G2 Ares          | L   | 0.525      | -            | -                | -                | -         |    -8.96 | kwezz, Patti, Queenix, sL1m3, Zanto   |
|           10 |     3739 | 2026-08-27 | ex-ENCE          | W   | 0.520      | 0.371        | 0.011 (0.002)    | 0.571 (0.110)    | -         |     8.07 | kwezz, Patti, Queenix, sL1m3, Zanto   |
|            9 |     3766 | 2026-08-27 | GenOne           | L   | 0.517      | -            | -                | -                | -         |    -6.90 | kwezz, Patti, Queenix, sL1m3, Zanto   |
|            8 |     4544 | 2026-07-31 | CYBERSHOKE       | L   | 0.339      | -            | -                | -                | -         |    -7.59 | kwezz, Patti, Queenix, sL1m3, Zanto   |
|            7 |     4624 | 2026-07-29 | Fortress         | W   | 0.323      | -            | -                | -                | -         |     0.55 | kwezz, Patti, Queenix, sL1m3, Zanto   |
|            6 |     4710 | 2026-07-26 | Lazer Cats       | L   | 0.305      | -            | -                | -                | -         |    -5.41 | kwezz, Patti, Queenix, sL1m3, Zanto   |
|            5 |     4763 | 2026-07-25 | Fortress         | W   | 0.297      | -            | -                | -                | -         |     0.47 | kwezz, Patti, Queenix, sL1m3, Zanto   |
|            4 |     5546 | 2026-06-13 | MASQ             | W   | 0.020      | -            | -                | -                | 1 (0.020) |     0.03 | kwezz, Patti, sL1m3, thamlike, Zanto  |
|            3 |     5559 | 2026-06-13 | MASONIC          | L   | 0.018      | -            | -                | -                | -         |    -0.52 | kwezz, Patti, sL1m3, thamlike, Zanto  |
|            2 |     5595 | 2026-06-12 | Washed           | W   | 0.013      | -            | -                | -                | 1 (0.013) |     0.03 | kwezz, Patti, sL1m3, thamlike, Zanto  |
|            1 |     5604 | 2026-06-12 | ex-Sashi Academy | W   | 0.012      | -            | -                | -                | 1 (0.012) |     0.03 | kwezz, Patti, sL1m3, thamlike, Zanto  |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($16,054.99)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.03) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-21 |      1.000 | $6,776.00      | $6,776.00       |
| 2026-10-25 |      0.913 | $6,621.00      | $6,042.87       |
| 2026-09-23 |      0.700 | $4,000.00      | $2,800.20       |
| 2026-08-30 |      0.540 | $750.00        | $405.04         |
| 2026-06-13 |      0.020 | $1,578.00      | $30.89          |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
