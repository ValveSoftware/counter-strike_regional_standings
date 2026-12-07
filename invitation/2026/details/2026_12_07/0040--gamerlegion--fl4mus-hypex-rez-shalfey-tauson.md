### Roster Details<br />
Team Name: GamerLegion<br />
Roster: FL4MUS, hypex, REZ, shalfey, Tauson<br />
Global Rank: [40](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [31]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  1324.5<br />
<br />
Final Rank Value (1324.5) = Starting Rank Value (1395.6) + Head To Head Adjustments (-71.1)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.538[<sup>1</sup>](#table2)
- Bounty Collected: 0.456[<sup>2</sup>](#table1)
- Opponent Network: 0.248[<sup>2</sup>](#table1)
- LAN Wins: 0.896[<sup>2</sup>](#table1)

The average of these factors is 0.535<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1395.6
- 400 + ( ( 0.535 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1395.6


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent          | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                               |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           38 |       56 | 2026-12-03 | SAW               | L   | 1.000      | -            | -                | -                | -         |   -21.80 | FL4MUS, hypex, REZ, shalfey, Tauson  |
|           37 |       61 | 2026-12-03 | BIG               | L   | 1.000      | -            | -                | -                | -         |   -10.70 | FL4MUS, hypex, REZ, shalfey, Tauson  |
|           36 |       71 | 2026-12-03 | SAW               | W   | 1.000      | 0.396        | -                | 0.622 (0.247)    | 1 (1.000) |     8.44 | FL4MUS, hypex, REZ, shalfey, Tauson  |
|           35 |      326 | 2026-11-19 | BIG               | L   | 1.000      | -            | -                | -                | -         |   -10.55 | FL4MUS, hypex, REZ, shalfey, Tauson  |
|           34 |      334 | 2026-11-19 | Inner Circle      | W   | 1.000      | 0.500        | 0.117 (0.058)    | 0.330 (0.165)    | 1 (1.000) |    14.57 | FL4MUS, hypex, REZ, shalfey, Tauson  |
|           33 |      347 | 2026-11-18 | UNiTY             | W   | 1.000      | 0.500        | -                | 0.689 (0.345)    | 1 (1.000) |     8.25 | FL4MUS, hypex, REZ, shalfey, Tauson  |
|           32 |      358 | 2026-11-17 | Luminosity        | L   | 1.000      | -            | -                | -                | -         |   -15.46 | FL4MUS, hypex, REZ, shalfey, Tauson  |
|           31 |      925 | 2026-10-29 | HOTU              | L   | 0.940      | -            | -                | -                | -         |   -11.43 | FL4MUS, hypex, REZ, shalfey, Tauson  |
|           30 |      946 | 2026-10-29 | FaZe              | W   | 0.938      | 0.435        | 0.193 (0.079)    | -                | 1 (0.938) |    18.88 | FL4MUS, hypex, REZ, shalfey, Tauson  |
|           29 |      961 | 2026-10-28 | Envy              | W   | 0.934      | 0.435        | 0.193 (0.078)    | -                | 1 (0.934) |    15.05 | FL4MUS, hypex, REZ, shalfey, Tauson  |
|           28 |      969 | 2026-10-28 | HOTU              | L   | 0.932      | -            | -                | -                | -         |   -11.58 | FL4MUS, hypex, REZ, shalfey, Tauson  |
|           27 |      982 | 2026-10-27 | Envy              | W   | 0.926      | 0.435        | 0.193 (0.078)    | -                | 1 (0.926) |    15.08 | Grashog, hypex, REZ, shalfey, Tauson |
|           26 |     1376 | 2026-10-17 | EYEBALLERS        | L   | 0.858      | -            | -                | -                | -         |   -22.10 | FL4MUS, hypex, REZ, Snax, Tauson     |
|           25 |     1404 | 2026-10-16 | ex-RUSTEC         | L   | 0.853      | -            | -                | -                | -         |   -24.52 | FL4MUS, hypex, REZ, Snax, Tauson     |
|           24 |     1640 | 2026-10-10 | PRIVATE           | L   | 0.812      | -            | -                | -                | -         |   -16.81 | FL4MUS, hypex, REZ, Snax, Tauson     |
|           23 |     1700 | 2026-10-09 | SINNERS           | W   | 0.805      | 0.435        | -                | 0.714 (0.250)    | -         |    11.06 | FL4MUS, hypex, REZ, Snax, Tauson     |
|           22 |     1762 | 2026-10-08 | 33                | W   | 0.797      | 0.435        | -                | 0.799 (0.277)    | -         |     3.09 | FL4MUS, hypex, REZ, Snax, Tauson     |
|           21 |     2193 | 2026-09-28 | Ninjas in Pyjamas | L   | 0.733      | -            | -                | -                | -         |    -9.27 | FL4MUS, hypex, REZ, Snax, Tauson     |
|           20 |     2205 | 2026-09-28 | magic             | W   | 0.731      | 0.500        | 0.173 (0.063)    | 0.647 (0.236)    | 1 (0.731) |     8.46 | FL4MUS, hypex, REZ, Snax, Tauson     |
|           19 |     2220 | 2026-09-27 | SINNERS           | W   | 0.727      | 0.500        | 0.111 (0.040)    | 0.714 (0.259)    | 1 (0.727) |    11.61 | FL4MUS, hypex, REZ, Snax, Tauson     |
|           18 |     2245 | 2026-09-27 | Envy              | W   | 0.725      | 0.500        | 0.193 (0.070)    | -                | 1 (0.725) |    13.03 | FL4MUS, hypex, REZ, Snax, Tauson     |
|           17 |     2272 | 2026-09-26 | magic             | L   | 0.720      | -            | -                | -                | -         |   -13.75 | FL4MUS, hypex, REZ, Snax, Tauson     |
|           16 |     2348 | 2026-09-25 | K27               | W   | 0.714      | 0.500        | -                | 0.616 (0.220)    | 1 (0.714) |    11.06 | FL4MUS, hypex, REZ, Snax, Tauson     |
|           15 |     2790 | 2026-09-17 | Metizport         | L   | 0.659      | -            | -                | -                | -         |   -13.68 | FL4MUS, hypex, kRaSnaL, Snax, Tauson |
|           14 |     2795 | 2026-09-17 | Ninjas in Pyjamas | W   | 0.659      | 0.500        | 0.227 (0.075)    | 0.762 (0.251)    | -         |    12.76 | FL4MUS, hypex, kRaSnaL, Snax, Tauson |
|           13 |     2804 | 2026-09-17 | M80               | L   | 0.658      | -            | -                | -                | -         |    -9.24 | FL4MUS, hypex, kRaSnaL, Snax, Tauson |
|           12 |     2811 | 2026-09-17 | B8                | L   | 0.658      | -            | -                | -                | -         |    -6.38 | FL4MUS, hypex, kRaSnaL, Snax, Tauson |
|           11 |     2817 | 2026-09-17 | Luminosity        | W   | 0.657      | 0.500        | 0.135 (0.044)    | -                | -         |    10.38 | FL4MUS, hypex, kRaSnaL, Snax, Tauson |
|           10 |     3179 | 2026-09-09 | TYLOO             | L   | 0.604      | -            | -                | -                | -         |   -14.06 | FL4MUS, Grashog, hypex, REZ, Tauson  |
|            9 |     3212 | 2026-09-08 | FURIA             | L   | 0.598      | -            | -                | -                | -         |    -0.73 | FL4MUS, Grashog, hypex, REZ, Tauson  |
|            8 |     3469 | 2026-09-02 | K27               | L   | 0.559      | -            | -                | -                | -         |   -10.23 | FL4MUS, hypex, Maden, REZ, Snax      |
|            7 |     3490 | 2026-09-02 | Nuclear TigeRES   | L   | 0.557      | -            | -                | -                | -         |   -12.95 | FL4MUS, hypex, Maden, REZ, Snax      |
|            6 |     3993 | 2026-08-19 | MOUZ              | L   | 0.467      | -            | -                | -                | -         |    -0.57 | FL4MUS, hypex, REZ, Snax, Tauson     |
|            5 |     4183 | 2026-08-13 | JiJieHao          | W   | 0.424      | 1.000        | -                | 0.549 (0.233)    | -         |     6.10 | FL4MUS, hypex, REZ, Snax, Tauson     |
|            4 |     4214 | 2026-08-12 | Luminosity        | W   | 0.417      | 1.000        | 0.135 (0.056)    | -                | -         |     6.11 | FL4MUS, hypex, REZ, Snax, Tauson     |
|            3 |     4837 | 2026-07-22 | HOTU              | L   | 0.279      | -            | -                | -                | -         |    -4.05 | FL4MUS, hypex, REZ, Snax, Tauson     |
|            2 |     5386 | 2026-06-24 | 9INE              | L   | 0.093      | -            | -                | -                | -         |    -2.72 | hypex, PR, REZ, Snax, Tauson         |
|            1 |     5397 | 2026-06-23 | Acend             | L   | 0.087      | -            | -                | -                | -         |    -2.49 | hypex, PR, REZ, Snax, Tauson         |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($65,547.37)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.14) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-20 |      1.000 | $11,000.00     | $11,000.00      |
| 2026-10-29 |      0.940 | $12,000.00     | $11,274.13      |
| 2026-09-28 |      0.733 | $17,500.00     | $12,822.30      |
| 2026-09-23 |      0.701 | $1,750.00      | $1,226.09       |
| 2026-09-13 |      0.631 | $15,000.00     | $9,463.64       |
| 2026-08-23 |      0.492 | $35,000.00     | $17,224.28      |
| 2026-07-26 |      0.306 | $7,500.00      | $2,296.23       |
| 2026-06-28 |      0.120 | $2,000.00      | $240.70         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
