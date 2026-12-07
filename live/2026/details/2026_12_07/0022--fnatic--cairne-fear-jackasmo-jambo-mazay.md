### Roster Details<br />
Team Name: fnatic<br />
Roster: cairne, fEAR, jackasmo, jambo, mazay<br />
Global Rank: [22](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [17]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  1477.5<br />
<br />
Final Rank Value (1477.5) = Starting Rank Value (1415.1) + Head To Head Adjustments (62.4)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.505[<sup>1</sup>](#table2)
- Bounty Collected: 0.483[<sup>2</sup>](#table1)
- Opponent Network: 0.253[<sup>2</sup>](#table1)
- LAN Wins: 0.939[<sup>2</sup>](#table1)

The average of these factors is 0.545<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1415.1
- 400 + ( ( 0.545 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1415.1


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent          | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                    |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           58 |       20 | 2026-12-05 | BIG               | L   | 1.000      | -            | -                | -                | -         |   -15.59 | cairne, fEAR, jackasmo, jambo, mazay      |
|           57 |       45 | 2026-12-04 | Sangal            | W   | 1.000      | 0.396        | -                | 0.855 (0.339)    | 1 (1.000) |    10.42 | cairne, fEAR, jackasmo, jambo, mazay      |
|           56 |       95 | 2026-11-30 | Alliance          | W   | 1.000      | 0.396        | 0.183 (0.073)    | -                | 1 (1.000) |     7.38 | cairne, fEAR, jackasmo, jambo, mazay      |
|           55 |      109 | 2026-11-29 | BRUTE             | W   | 1.000      | -            | -                | -                | 1 (1.000) |     2.70 | cairne, fEAR, jackasmo, jambo, mazay      |
|           54 |      363 | 2026-11-17 | magic             | W   | 1.000      | -            | -                | -                | -         |    11.38 | cairne, fEAR, jackasmo, jambo, mazay      |
|           53 |      369 | 2026-11-17 | 100 Thieves       | L   | 1.000      | -            | -                | -                | -         |   -13.19 | cairne, fEAR, jackasmo, jambo, mazay      |
|           52 |      404 | 2026-11-15 | magic             | W   | 1.000      | -            | -                | -                | -         |    10.00 | cairne, fEAR, jackasmo, jambo, mazay      |
|           51 |      418 | 2026-11-15 | FaZe              | W   | 1.000      | -            | -                | -                | -         |    15.25 | cairne, fEAR, jackasmo, jambo, mazay      |
|           50 |      888 | 2026-10-30 | Eternal Fire      | L   | 0.947      | -            | -                | -                | -         |   -13.97 | cairne, fEAR, jackasmo, jambo, mazay      |
|           49 |      931 | 2026-10-29 | MIBR              | W   | 0.939      | 0.500        | 0.284 (0.134)    | 0.479 (0.225)    | 1 (0.939) |    17.63 | cairne, fEAR, jackasmo, jambo, mazay      |
|           48 |      965 | 2026-10-28 | BIG               | W   | 0.933      | 0.500        | 0.175 (0.082)    | 0.475 (0.221)    | 1 (0.933) |    16.99 | cairne, fEAR, jackasmo, jambo, mazay      |
|           47 |      985 | 2026-10-27 | Astralis          | W   | 0.926      | 0.500        | 0.189 (0.088)    | 0.534 (0.247)    | 1 (0.926) |    18.52 | cairne, fEAR, jackasmo, jambo, mazay      |
|           46 |     1193 | 2026-10-21 | PRIVATE           | L   | 0.885      | -            | -                | -                | -         |   -18.91 | cairne, fEAR, jackasmo, jambo, mazay      |
|           45 |     1219 | 2026-10-20 | PARIVISION        | L   | 0.880      | -            | -                | -                | -         |    -6.54 | cairne, fEAR, jackasmo, jambo, mazay      |
|           44 |     1283 | 2026-10-19 | Liquid            | W   | 0.872      | 0.500        | 0.309 (0.135)    | 0.645 (0.281)    | 1 (0.872) |    18.13 | cairne, fEAR, jackasmo, jambo, mazay      |
|           43 |     1426 | 2026-10-16 | HEROIC            | L   | 0.851      | -            | -                | -                | -         |    -9.36 | cairne, fEAR, jackasmo, jambo, mazay      |
|           42 |     1503 | 2026-10-14 | HOTU              | W   | 0.839      | 0.477        | 0.210 (0.084)    | 0.689 (0.276)    | 1 (0.839) |    12.52 | cairne, fEAR, jackasmo, jambo, mazay      |
|           41 |     1516 | 2026-10-14 | Sashi             | W   | 0.838      | -            | -                | -                | 1 (0.838) |     2.08 | cairne, fEAR, jackasmo, jambo, mazay      |
|           40 |     1522 | 2026-10-14 | HOTU              | L   | 0.837      | -            | -                | -                | -         |   -13.68 | cairne, fEAR, jackasmo, jambo, mazay      |
|           39 |     1654 | 2026-10-10 | HOTU              | W   | 0.811      | 0.435        | 0.210 (0.074)    | 0.689 (0.243)    | -         |    12.41 | cairne, fEAR, jackasmo, jambo, mazay      |
|           38 |     1686 | 2026-10-09 | K27               | W   | 0.806      | 0.435        | -                | 0.616 (0.216)    | -         |    11.53 | cairne, fEAR, jackasmo, jambo, mazay      |
|           37 |     1806 | 2026-10-07 | Phantom           | W   | 0.792      | -            | -                | -                | -         |     5.51 | cairne, fEAR, jackasmo, jambo, mazay      |
|           36 |     1922 | 2026-10-03 | Astralis          | L   | 0.766      | -            | -                | -                | -         |    -8.79 | cairne, fEAR, jackasmo, jambo, mazay      |
|           35 |     1936 | 2026-10-03 | Alliance          | W   | 0.765      | 0.500        | 0.183 (0.070)    | -                | 1 (0.765) |     8.95 | cairne, fEAR, jackasmo, jambo, mazay      |
|           34 |     2042 | 2026-10-02 | B8                | W   | 0.757      | 0.500        | 0.144 (0.054)    | -                | -         |    15.65 | cairne, fEAR, jackasmo, jambo, mazay      |
|           33 |     2077 | 2026-10-01 | BIG               | L   | 0.752      | -            | -                | -                | -         |    -8.10 | cairne, fEAR, jackasmo, jambo, mazay      |
|           32 |     2246 | 2026-09-27 | Nemesis           | L   | 0.725      | -            | -                | -                | -         |   -13.64 | cairne, fEAR, jackasmo, jambo, mazay      |
|           31 |     2323 | 2026-09-26 | Iberian Soul      | W   | 0.717      | -            | -                | -                | -         |     7.96 | cairne, fEAR, jackasmo, jambo, mazay      |
|           30 |     2405 | 2026-09-25 | HEROIC            | L   | 0.710      | -            | -                | -                | -         |    -8.33 | cairne, fEAR, jackasmo, jambo, mazay      |
|           29 |     2461 | 2026-09-24 | XMETA             | W   | 0.705      | 0.435        | -                | 0.861 (0.264)    | -         |     1.21 | cairne, fEAR, jackasmo, jambo, mazay      |
|           28 |     2511 | 2026-09-23 | Phantom           | W   | 0.699      | -            | -                | -                | -         |     5.17 | cairne, fEAR, jackasmo, jambo, mazay      |
|           27 |     2519 | 2026-09-23 | Spectre           | W   | 0.699      | -            | -                | -                | -         |     1.48 | cairne, fEAR, jackasmo, jambo, mazay      |
|           26 |     2547 | 2026-09-23 | Phantom           | L   | 0.698      | -            | -                | -                | -         |   -17.11 | cairne, fEAR, jackasmo, jambo, mazay      |
|           25 |     3296 | 2026-09-06 | Drama             | L   | 0.585      | -            | -                | -                | -         |   -18.15 | cairne, fEAR, jackasmo, jambo, mazay      |
|           24 |     3312 | 2026-09-06 | Ninjas in Pyjamas | W   | 0.584      | 0.435        | 0.227 (0.057)    | -                | -         |    11.63 | cairne, fEAR, jackasmo, jambo, mazay      |
|           23 |     3346 | 2026-09-05 | BBL               | W   | 0.577      | -            | -                | -                | -         |     5.18 | cairne, fEAR, jackasmo, jambo, mazay      |
|           22 |     3395 | 2026-09-04 | ASTRAL            | L   | 0.572      | -            | -                | -                | -         |   -16.77 | cairne, fEAR, jackasmo, jambo, mazay      |
|           21 |     3421 | 2026-09-03 | Virtus.pro        | W   | 0.567      | -            | -                | -                | -         |     5.53 | cairne, fEAR, jackasmo, jambo, mazay      |
|           20 |     3578 | 2026-08-30 | Toobisie          | W   | 0.540      | -            | -                | -                | -         |     0.17 | cairne, fEAR, jackasmo, jambo, mazay      |
|           19 |     4228 | 2026-08-09 | K27               | L   | 0.399      | -            | -                | -                | -         |    -7.54 | cairne, fEAR, jackasmo, jambo, mazay      |
|           18 |     4243 | 2026-08-09 | HEROIC            | W   | 0.398      | 0.818        | -                | 0.684 (0.223)    | -         |     7.00 | cairne, fEAR, jackasmo, jambo, mazay      |
|           17 |     4257 | 2026-08-09 | Fluxo             | W   | 0.397      | -            | -                | -                | -         |     2.74 | cairne, fEAR, jackasmo, jambo, mazay      |
|           16 |     4334 | 2026-08-07 | ex-6666           | W   | 0.385      | -            | -                | -                | -         |     0.48 | cairne, fEAR, jackasmo, jambo, mazay      |
|           15 |     4360 | 2026-08-07 | FKOMAR            | W   | 0.384      | -            | -                | -                | -         |     0.04 | cairne, fEAR, jackasmo, jambo, mazay      |
|           14 |     4401 | 2026-08-05 | Liquid            | L   | 0.371      | -            | -                | -                | -         |    -2.75 | cairne, fEAR, jackasmo, jambo, mazay      |
|           13 |     4418 | 2026-08-04 | Spectre           | W   | 0.366      | -            | -                | -                | -         |     0.61 | cairne, fEAR, jackasmo, jambo, mazay      |
|           12 |     4448 | 2026-08-03 | Metizport         | W   | 0.358      | -            | -                | -                | -         |     3.76 | cairne, fEAR, jackasmo, jambo, mazay      |
|           11 |     4455 | 2026-08-03 | Lilmix            | W   | 0.357      | -            | -                | -                | -         |     0.10 | cairne, fEAR, jackasmo, jambo, mazay      |
|           10 |     5033 | 2026-07-14 | HOTU              | W   | 0.225      | -            | -                | -                | -         |     3.49 | cairne, fEAR, jackasmo, jambo, mazay      |
|            9 |     5036 | 2026-07-14 | BRUTE             | W   | 0.225      | -            | -                | -                | -         |     0.81 | cairne, fEAR, jackasmo, jambo, mazay      |
|            8 |     5046 | 2026-07-13 | SPARTA            | W   | 0.220      | -            | -                | -                | -         |     0.19 | cairne, fEAR, jackasmo, jambo, mazay      |
|            7 |     5066 | 2026-07-12 | The Last Resort   | W   | 0.213      | -            | -                | -                | -         |     0.99 | cairne, fEAR, jackasmo, jambo, mazay      |
|            6 |     5073 | 2026-07-12 | Misa              | W   | 0.212      | -            | -                | -                | -         |     0.15 | cairne, fEAR, jackasmo, jambo, mazay      |
|            5 |     5520 | 2026-06-14 | Alliance          | L   | 0.025      | -            | -                | -                | -         |    -0.54 | Br4tkO, fEAR, jackasmo, jambo, Polbandana |
|            4 |     5530 | 2026-06-14 | Metizport         | L   | 0.024      | -            | -                | -                | -         |    -0.51 | Br4tkO, fEAR, jackasmo, jambo, Polbandana |
|            3 |     5556 | 2026-06-13 | BASEMENT BOYS     | W   | 0.019      | -            | -                | -                | -         |     0.10 | Br4tkO, fEAR, jackasmo, jambo, Polbandana |
|            2 |     5568 | 2026-06-13 | aimclub           | W   | 0.018      | -            | -                | -                | -         |     0.00 | Br4tkO, fEAR, jackasmo, jambo, Polbandana |
|            1 |     5583 | 2026-06-13 | Minkens finest    | W   | 0.017      | -            | -                | -                | -         |     0.00 | Br4tkO, fEAR, jackasmo, jambo, Polbandana |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($49,404.79)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.10) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-12-05 |      1.000 | $3,000.00      | $3,000.00       |
| 2026-10-30 |      0.947 | $17,500.00     | $16,564.13      |
| 2026-10-22 |      0.892 | $9,000.00      | $8,031.46       |
| 2026-10-17 |      0.860 | $4,000.00      | $3,439.02       |
| 2026-10-04 |      0.773 | $11,000.00     | $8,503.70       |
| 2026-09-26 |      0.720 | $4,000.00      | $2,879.29       |
| 2026-08-09 |      0.399 | $9,500.00      | $3,794.55       |
| 2026-08-05 |      0.373 | $6,000.00      | $2,237.71       |
| 2026-07-14 |      0.225 | $4,000.00      | $901.94         |
| 2026-06-14 |      0.026 | $2,000.00      | $52.99          |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
