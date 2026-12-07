### Roster Details<br />
Team Name: OG<br />
Roster: bodyy, Chucky, Ex3rcice, nut nut, spooke<br />
Global Rank: [144](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [105]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  863.8<br />
<br />
Final Rank Value (863.8) = Starting Rank Value (782.3) + Head To Head Adjustments (81.5)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.291[<sup>2</sup>](#table1)
- Opponent Network: 0.090[<sup>2</sup>](#table1)
- LAN Wins: 0.440[<sup>2</sup>](#table1)

The average of these factors is 0.205<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 782.3
- 400 + ( ( 0.205 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 782.3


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
|           14 |      614 | 2026-11-08 | 9INE            | L   | 1.000      | -            | -                | -                | -         |   -10.54 | bodyy, Chucky, Ex3rcice, nut nut, spooke |
|           13 |      646 | 2026-11-07 | PRIVATE         | W   | 1.000      | 0.317        | 0.077 (0.024)    | 0.842 (0.267)    | 0 (0.000) |    29.08 | bodyy, Chucky, Ex3rcice, nut nut, spooke |
|           12 |      664 | 2026-11-07 | G2 Ares         | W   | 0.998      | 0.317        | 0.007 (0.002)    | 0.743 (0.235)    | 0 (0.000) |    20.18 | bodyy, Chucky, Ex3rcice, nut nut, spooke |
|           11 |      846 | 2026-10-31 | Iberian Soul    | L   | 0.953      | -            | -                | -                | -         |    -2.40 | bodyy, Chucky, Ex3rcice, nut nut, spooke |
|           10 |      882 | 2026-10-30 | BC.Game         | W   | 0.947      | 0.349        | 0.023 (0.008)    | 0.451 (0.149)    | 1 (0.947) |    27.80 | bodyy, Chucky, Ex3rcice, nut nut, spooke |
|            9 |      890 | 2026-10-30 | SNITKO          | W   | 0.946      | 0.349        | 0.000 (0.000)    | 0.050 (0.017)    | 1 (0.946) |     6.24 | bodyy, Chucky, Ex3rcice, nut nut, spooke |
|            8 |      898 | 2026-10-30 | BC.Game         | L   | 0.946      | -            | -                | -                | -         |    -1.59 | bodyy, Chucky, Ex3rcice, nut nut, spooke |
|            7 |     1541 | 2026-10-13 | Nuclear TigeRES | L   | 0.832      | -            | -                | -                | -         |    -2.32 | bodyy, Chucky, Ex3rcice, nut nut, spooke |
|            6 |     1760 | 2026-10-08 | Sangal          | L   | 0.798      | -            | -                | -                | -         |    -1.19 | bodyy, Chucky, Ex3rcice, nut nut, spooke |
|            5 |     1832 | 2026-10-07 | G2 Ares         | W   | 0.791      | 0.349        | 0.007 (0.002)    | 0.743 (0.205)    | 1 (0.791) |    17.87 | bodyy, Chucky, Ex3rcice, nut nut, spooke |
|            4 |     1836 | 2026-10-07 | SINQU           | W   | 0.791      | 0.349        | 0.003 (0.001)    | 0.097 (0.027)    | 1 (0.791) |     9.37 | bodyy, Chucky, Ex3rcice, nut nut, spooke |
|            3 |     1842 | 2026-10-07 | Falcons Force   | L   | 0.791      | -            | -                | -                | -         |    -9.51 | bodyy, Chucky, Ex3rcice, nut nut, spooke |
|            2 |     1848 | 2026-10-07 | Orion Wanderers | W   | 0.790      | 0.349        | 0.000 (0.000)    | 0.000 (0.000)    | 1 (0.790) |     2.55 | bodyy, Chucky, Ex3rcice, nut nut, spooke |
|            1 |     1850 | 2026-10-07 | PURE            | L   | 0.790      | -            | -                | -                | -         |    -4.06 | bodyy, Chucky, Ex3rcice, nut nut, spooke |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
