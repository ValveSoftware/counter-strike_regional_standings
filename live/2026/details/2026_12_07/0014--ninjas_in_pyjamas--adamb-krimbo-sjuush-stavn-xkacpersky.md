### Roster Details<br />
Team Name: Ninjas in Pyjamas<br />
Roster: adamb, Krimbo, sjuush, stavn, xKacpersky<br />
Global Rank: [14](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [12]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  1574.4<br />
<br />
Final Rank Value (1574.4) = Starting Rank Value (1536.6) + Head To Head Adjustments (37.7)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.608[<sup>1</sup>](#table2)
- Bounty Collected: 0.560[<sup>2</sup>](#table1)
- Opponent Network: 0.288[<sup>2</sup>](#table1)
- LAN Wins: 0.986[<sup>2</sup>](#table1)

The average of these factors is 0.610<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1536.6
- 400 + ( ( 0.610 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1536.6


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent        | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                   |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           61 |       98 | 2026-11-30 | Natus Vincere   | W   | 1.000      | 0.477        | 0.578 (0.276)    | -                | 1 (1.000) |    23.69 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           60 |      132 | 2026-11-28 | MIBR            | W   | 1.000      | 0.477        | 0.284 (0.136)    | -                | 1 (1.000) |    13.25 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           59 |      154 | 2026-11-28 | G2              | L   | 1.000      | -            | -                | -                | -         |   -12.27 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           58 |      162 | 2026-11-27 | Nemiga          | W   | 1.000      | 0.477        | 0.499 (0.238)    | 0.970 (0.462)    | 1 (1.000) |    19.52 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           57 |      211 | 2026-11-25 | Liquid          | W   | 1.000      | 0.417        | 0.309 (0.129)    | 0.645 (0.269)    | 1 (1.000) |    17.16 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           56 |      230 | 2026-11-24 | Lynn Vision     | W   | 1.000      | -            | -                | -                | 1 (1.000) |     7.26 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           55 |      237 | 2026-11-23 | M80             | W   | 1.000      | -            | -                | -                | 1 (1.000) |    11.69 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           54 |      331 | 2026-11-19 | BIG             | L   | 1.000      | -            | -                | -                | -         |   -17.54 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           53 |      341 | 2026-11-18 | Luminosity      | L   | 1.000      | -            | -                | -                | -         |   -22.14 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           52 |      364 | 2026-11-17 | UNiTY           | W   | 1.000      | 0.500        | -                | 0.689 (0.345)    | 1 (1.000) |     3.51 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           51 |     1352 | 2026-10-17 | MIBR            | W   | 0.860      | 0.477        | 0.284 (0.117)    | -                | 1 (0.860) |    13.46 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           50 |     1386 | 2026-10-17 | HEROIC          | W   | 0.857      | 0.477        | 0.126 (0.052)    | 0.684 (0.280)    | 1 (0.857) |    14.42 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           49 |     1432 | 2026-10-16 | Liquid          | W   | 0.851      | 0.477        | 0.309 (0.125)    | 0.645 (0.261)    | 1 (0.851) |    15.89 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           48 |     1478 | 2026-10-15 | Aurora          | L   | 0.844      | -            | -                | -                | -         |    -3.52 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           47 |     1514 | 2026-10-14 | Falcons         | L   | 0.838      | -            | -                | -                | -         |    -4.50 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           46 |     1568 | 2026-10-12 | Inner Circle    | W   | 0.825      | -            | -                | -                | -         |     8.39 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           45 |     1573 | 2026-10-12 | Betclic         | W   | 0.824      | -            | -                | -                | -         |     5.03 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           44 |     1917 | 2026-10-03 | Eternal Fire    | W   | 0.766      | 0.371        | -                | 1.000 (0.284)    | -         |    10.85 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           43 |     1938 | 2026-10-03 | BBL             | W   | 0.765      | -            | -                | -                | -         |     6.71 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           42 |     1945 | 2026-10-03 | SINNERS         | W   | 0.764      | -            | -                | -                | -         |     8.55 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           41 |     1964 | 2026-10-02 | Johnny Speeds   | W   | 0.760      | -            | -                | -                | -         |     1.31 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           40 |     1969 | 2026-10-02 | BBL             | W   | 0.759      | -            | -                | -                | -         |     6.72 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           39 |     1991 | 2026-10-02 | SportsBetExpert | W   | 0.759      | -            | -                | -                | -         |     2.79 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           38 |     1999 | 2026-10-02 | HAVU            | W   | 0.758      | -            | -                | -                | -         |     1.39 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           37 |     2013 | 2026-10-02 | Sangal          | L   | 0.758      | -            | -                | -                | -         |   -15.26 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           36 |     2035 | 2026-10-02 | XEPT            | W   | 0.758      | -            | -                | -                | -         |     0.06 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           35 |     2193 | 2026-09-28 | GamerLegion     | W   | 0.733      | -            | -                | -                | -         |     9.27 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           34 |     2229 | 2026-09-27 | magic           | W   | 0.726      | 0.500        | 0.173 (0.063)    | -                | -         |     6.76 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           33 |     2290 | 2026-09-26 | SINNERS         | W   | 0.719      | 0.500        | -                | 0.714 (0.257)    | -         |     8.93 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           32 |     2377 | 2026-09-25 | Envy            | W   | 0.712      | 0.500        | 0.193 (0.069)    | -                | -         |    10.72 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           31 |     2784 | 2026-09-17 | Luminosity      | L   | 0.659      | -            | -                | -                | -         |   -11.98 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           30 |     2795 | 2026-09-17 | GamerLegion     | L   | 0.659      | -            | -                | -                | -         |   -12.76 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           29 |     2798 | 2026-09-17 | Metizport       | W   | 0.658      | 0.500        | -                | 0.722 (0.238)    | -         |     5.25 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           28 |     2803 | 2026-09-17 | B8              | L   | 0.658      | -            | -                | -                | -         |    -8.29 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           27 |     2818 | 2026-09-17 | M80             | L   | 0.657      | -            | -                | -                | -         |   -12.35 | adamb, Krimbo, sjuush, stavn, xKacpersky |
|           26 |     3029 | 2026-09-11 | 1win            | L   | 0.620      | -            | -                | -                | -         |    -8.49 | Krimbo, n0te, sjuush, stavn, xKacpersky  |
|           25 |     3091 | 2026-09-10 | INFINITE        | W   | 0.613      | 0.769        | -                | 0.500 (0.235)    | -         |     2.93 | Krimbo, n0te, sjuush, stavn, xKacpersky  |
|           24 |     3107 | 2026-09-10 | Inner Circle    | L   | 0.611      | -            | -                | -                | -         |   -13.34 | Krimbo, n0te, sjuush, stavn, xKacpersky  |
|           23 |     3145 | 2026-09-09 | FOKUS           | L   | 0.606      | -            | -                | -                | -         |   -16.08 | Krimbo, n0te, sjuush, stavn, xKacpersky  |
|           22 |     3154 | 2026-09-09 | SINNERS         | L   | 0.606      | -            | -                | -                | -         |   -12.95 | Krimbo, n0te, sjuush, stavn, xKacpersky  |
|           21 |     3312 | 2026-09-06 | fnatic          | L   | 0.584      | -            | -                | -                | -         |   -11.63 | Krimbo, n0te, sjuush, stavn, xKacpersky  |
|           20 |     3336 | 2026-09-05 | Nuclear TigeRES | W   | 0.579      | 0.435        | -                | 0.975 (0.245)    | -         |     3.15 | Krimbo, n0te, sjuush, stavn, xKacpersky  |
|           19 |     3426 | 2026-09-03 | Sangal          | W   | 0.566      | -            | -                | -                | -         |     4.87 | Krimbo, n0te, sjuush, stavn, xKacpersky  |
|           18 |     4074 | 2026-08-16 | Astralis        | L   | 0.446      | -            | -                | -                | -         |    -7.53 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|           17 |     4163 | 2026-08-14 | BETBOOM         | W   | 0.431      | 1.000        | 1.000 (0.431)    | -                | -         |    12.13 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|           16 |     4204 | 2026-08-12 | Legacy          | L   | 0.418      | -            | -                | -                | -         |    -4.61 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|           15 |     4706 | 2026-07-26 | magic           | L   | 0.306      | -            | -                | -                | -         |    -8.11 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|           14 |     4722 | 2026-07-26 | paiN            | L   | 0.304      | -            | -                | -                | -         |    -7.91 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|           13 |     4735 | 2026-07-25 | HEROIC          | W   | 0.299      | -            | -                | -                | -         |     4.00 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|           12 |     4812 | 2026-07-23 | BBL             | W   | 0.285      | -            | -                | -                | -         |     1.82 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|           11 |     4839 | 2026-07-22 | 100 Thieves     | W   | 0.279      | -            | -                | -                | -         |     3.89 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|           10 |     4870 | 2026-07-21 | M80             | W   | 0.271      | -            | -                | -                | -         |     2.50 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|            9 |     4932 | 2026-07-18 | K27             | L   | 0.252      | -            | -                | -                | -         |    -5.67 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|            8 |     4963 | 2026-07-17 | HEROIC          | L   | 0.246      | -            | -                | -                | -         |    -4.53 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|            7 |     4997 | 2026-07-16 | Iberian Soul    | W   | 0.239      | -            | -                | -                | -         |     1.86 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|            6 |     5023 | 2026-07-15 | K27             | W   | 0.231      | -            | -                | -                | -         |     1.98 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|            5 |     5140 | 2026-07-09 | Virtus.pro      | L   | 0.192      | -            | -                | -                | -         |    -4.80 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|            4 |     5197 | 2026-07-04 | BIG             | L   | 0.158      | -            | -                | -                | -         |    -2.64 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|            3 |     5216 | 2026-07-03 | Luminosity      | W   | 0.150      | -            | -                | -                | -         |     1.34 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|            2 |     5238 | 2026-07-02 | Alliance        | L   | 0.143      | -            | -                | -                | -         |    -3.62 | n0te, sjuush, Snappi, stavn, xKacpersky  |
|            1 |     5256 | 2026-07-01 | Envy            | L   | 0.137      | -            | -                | -                | -         |    -2.80 | n0te, sjuush, Snappi, stavn, xKacpersky  |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($107,184.14)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.23) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-20 |      1.000 | $9,000.00      | $9,000.00       |
| 2026-10-18 |      0.867 | $20,000.00     | $17,335.41      |
| 2026-10-17 |      0.860 | $30,000.00     | $25,792.65      |
| 2026-10-03 |      0.766 | $10,000.00     | $7,662.85       |
| 2026-09-28 |      0.733 | $25,000.00     | $18,317.58      |
| 2026-09-23 |      0.701 | $1,750.00      | $1,226.09       |
| 2026-08-23 |      0.492 | $20,000.00     | $9,842.44       |
| 2026-07-26 |      0.306 | $28,750.00     | $8,802.21       |
| 2026-07-18 |      0.253 | $13,500.00     | $3,412.29       |
| 2026-07-12 |      0.211 | $27,500.00     | $5,792.62       |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
