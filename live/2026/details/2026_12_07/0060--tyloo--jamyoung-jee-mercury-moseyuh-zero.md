### Roster Details<br />
Team Name: TYLOO<br />
Roster: JamYoung, Jee, Mercury, Moseyuh, Zero<br />
Global Rank: [60](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Asia]( ../../standings_asia_2026_12_07.md)<br />
Regional Rank: [6]( ../../standings_asia_2026_12_07.md)<br />
<br />
Final Rank Value:  1204.1<br />
<br />
Final Rank Value (1204.1) = Starting Rank Value (1151.9) + Head To Head Adjustments (52.2)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.552[<sup>1</sup>](#table2)
- Bounty Collected: 0.488[<sup>2</sup>](#table1)
- Opponent Network: 0.176[<sup>2</sup>](#table1)
- LAN Wins: 0.398[<sup>2</sup>](#table1)

The average of these factors is 0.404<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1151.9
- 400 + ( ( 0.404 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1151.9


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent            | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                    |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           33 |      755 | 2026-11-03 | Liquid              | L   | 0.975      | -            | -                | -                | -         |    -3.86 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           32 |      789 | 2026-11-02 | 9z                  | W   | 0.969      | 1.000        | 0.328 (0.318)    | 0.196 (0.190)    | 1 (0.969) |    20.95 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           31 |      799 | 2026-11-02 | MOUZ                | L   | 0.964      | -            | -                | -                | -         |    -0.40 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           30 |      878 | 2026-10-30 | Metizport           | L   | 0.948      | -            | -                | -                | -         |   -12.72 | JamYoung, Mercury, Moseyuh, Zero, zhokiNg |
|           29 |      919 | 2026-10-29 | ZOTIX               | W   | 0.940      | -            | -                | -                | 1 (0.940) |     1.31 | JamYoung, Mercury, Moseyuh, Zero, zhokiNg |
|           28 |      923 | 2026-10-29 | Iberian Soul        | L   | 0.940      | -            | -                | -                | -         |   -12.80 | JamYoung, Mercury, Moseyuh, Zero, zhokiNg |
|           27 |      986 | 2026-10-27 | FURIA               | L   | 0.926      | -            | -                | -                | -         |    -0.64 | JamYoung, Mercury, Moseyuh, Zero, zhokiNg |
|           26 |     1016 | 2026-10-26 | 9z                  | W   | 0.918      | 1.000        | 0.328 (0.301)    | 0.196 (0.180)    | 1 (0.918) |    20.48 | JamYoung, Mercury, Moseyuh, Zero, zhokiNg |
|           25 |     1054 | 2026-10-25 | Spirit              | L   | 0.910      | -            | -                | -                | -         |    -0.78 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           24 |     1086 | 2026-10-24 | FUT                 | L   | 0.903      | -            | -                | -                | -         |    -2.06 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           23 |     1874 | 2026-10-05 | M80                 | L   | 0.779      | -            | -                | -                | -         |    -6.26 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           22 |     1903 | 2026-10-04 | 9z                  | L   | 0.771      | -            | -                | -                | -         |    -8.22 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           21 |     1949 | 2026-10-03 | Falcons             | L   | 0.764      | -            | -                | -                | -         |    -1.03 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           20 |     2956 | 2026-09-13 | DEPO                | W   | 0.630      | 0.769        | -                | 0.214 (0.104)    | 0 (0.000) |     3.64 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           19 |     3109 | 2026-09-10 | NEXVOID             | W   | 0.611      | 0.624        | 0.041 (0.016)    | 0.570 (0.217)    | 0 (0.000) |     9.62 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           18 |     3129 | 2026-09-09 | Alliance            | L   | 0.609      | -            | -                | -                | -         |    -6.90 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           17 |     3165 | 2026-09-09 | NEXVOID             | W   | 0.605      | 0.624        | 0.041 (0.016)    | 0.570 (0.215)    | 0 (0.000) |     9.61 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           16 |     3179 | 2026-09-09 | GamerLegion         | W   | 0.604      | 1.000        | 0.139 (0.084)    | 0.355 (0.214)    | 1 (0.604) |    14.06 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           15 |     3195 | 2026-09-09 | The Huns            | W   | 0.603      | 0.624        | 0.071 (0.027)    | 0.338 (0.127)    | -         |     4.58 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           14 |     3216 | 2026-09-08 | PARIVISION          | L   | 0.598      | -            | -                | -                | -         |    -1.25 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           13 |     3402 | 2026-09-04 | FlyQuest            | W   | 0.571      | 0.769        | 0.067 (0.029)    | 0.550 (0.241)    | -         |    14.07 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           12 |     3453 | 2026-09-03 | Rare Atom           | W   | 0.563      | 0.769        | -                | 0.382 (0.165)    | -         |     4.65 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           11 |     3479 | 2026-09-02 | DEPO                | W   | 0.558      | -            | -                | -                | -         |     3.42 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|           10 |     3494 | 2026-09-02 | Kaleido             | W   | 0.556      | 0.769        | -                | 0.258 (0.110)    | -         |     1.46 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|            9 |     4162 | 2026-08-14 | Lynn Vision         | L   | 0.431      | -            | -                | -                | -         |    -5.10 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|            8 |     4210 | 2026-08-12 | FUT                 | L   | 0.417      | -            | -                | -                | -         |    -0.92 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|            7 |     5087 | 2026-07-12 | Lynn Vision         | L   | 0.210      | -            | -                | -                | -         |    -2.56 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|            6 |     5103 | 2026-07-11 | The Huns            | W   | 0.203      | 0.769        | 0.071 (0.011)    | -                | -         |     2.18 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|            5 |     5119 | 2026-07-10 | The MongolZ Academy | W   | 0.197      | -            | -                | -                | -         |     0.09 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|            4 |     5146 | 2026-07-09 | 9z                  | L   | 0.190      | -            | -                | -                | -         |    -1.74 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|            3 |     5218 | 2026-07-03 | EYEBALLERS          | W   | 0.149      | -            | -                | -                | 1 (0.149) |     1.43 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|            2 |     5233 | 2026-07-02 | PARIVISION          | W   | 0.144      | 1.000        | 0.475 (0.069)    | -                | 1 (0.144) |     4.29 | JamYoung, Jee, Mercury, Moseyuh, Zero     |
|            1 |     5258 | 2026-07-01 | FaZe                | W   | 0.137      | 1.000        | 0.193 (0.026)    | -                | 1 (0.137) |     3.61 | JamYoung, Jee, Mercury, Moseyuh, Zero     |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($72,965.61)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.15) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-08 |      1.000 | $25,000.00     | $25,000.00      |
| 2026-10-31 |      0.952 | $18,750.00     | $17,846.24      |
| 2026-10-11 |      0.819 | $2,500.00      | $2,047.92       |
| 2026-09-13 |      0.631 | $20,000.00     | $12,618.19      |
| 2026-08-23 |      0.492 | $10,000.00     | $4,921.22       |
| 2026-07-12 |      0.211 | $50,000.00     | $10,532.04      |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
