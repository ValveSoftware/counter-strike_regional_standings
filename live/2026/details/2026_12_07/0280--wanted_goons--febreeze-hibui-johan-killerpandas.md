### Roster Details<br />
Team Name: Wanted Goons<br />
Roster: febreeze, hibui, Johan, killerPandas<br />
Global Rank: [280](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [64]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  577.0<br />
<br />
Final Rank Value (577.0) = Starting Rank Value (612.1) + Head To Head Adjustments (-35.1)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.165[<sup>1</sup>](#table2)
- Bounty Collected: 0.221[<sup>2</sup>](#table1)
- Opponent Network: 0.014[<sup>2</sup>](#table1)
- LAN Wins: 0.055[<sup>2</sup>](#table1)

The average of these factors is 0.114<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 612.1
- 400 + ( ( 0.114 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 612.1


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent        | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                       |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           22 |     1613 | 2026-10-10 | DETONATE        | L   | 0.815      | -            | -                | -                | -         |    -9.35 | febreeze, hibui, Johan, killerPandas, LUKE4k |
|           21 |     1668 | 2026-10-09 | FarmVille       | W   | 0.808      | 0.363        | 0.003 (0.001)    | 0.150 (0.044)    | 0 (0.000) |    15.55 | febreeze, hibui, Johan, killerPandas, LUKE4k |
|           20 |     1716 | 2026-10-08 | Feistein        | W   | 0.802      | 0.363        | 0.003 (0.001)    | 0.092 (0.027)    | 0 (0.000) |    13.82 | febreeze, hibui, Johan, killerPandas, LUKE4k |
|           19 |     1772 | 2026-10-07 | Iowa Stormboar  | L   | 0.795      | -            | -                | -                | -         |    -5.86 | febreeze, hibui, Johan, killerPandas, LUKE4k |
|           18 |     2418 | 2026-09-24 | DETONATE        | L   | 0.708      | -            | -                | -                | -         |    -8.28 | febreeze, hibui, Johan, killerPandas, relt   |
|           17 |     2487 | 2026-09-23 | FlyQuest RED    | W   | 0.702      | 0.363        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     6.13 | febreeze, hibui, Johan, killerPandas, relt   |
|           16 |     2558 | 2026-09-22 | Iowa Stormboar  | L   | 0.695      | -            | -                | -                | -         |    -4.99 | febreeze, hibui, Johan, killerPandas, relt   |
|           15 |     2646 | 2026-09-20 | Fathom          | L   | 0.681      | -            | -                | -                | -         |   -14.01 | febreeze, hibui, Johan, killerPandas, relt   |
|           14 |     2824 | 2026-09-16 | Villainous      | L   | 0.655      | -            | -                | -                | -         |   -12.39 | febreeze, hibui, Johan, killerPandas, Magic  |
|           13 |     2887 | 2026-09-14 | Olympus         | L   | 0.642      | -            | -                | -                | -         |   -13.04 | febreeze, hibui, Johan, killerPandas, Magic  |
|           12 |     3320 | 2026-09-05 | Desi Boyz       | L   | 0.581      | -            | -                | -                | -         |    -5.72 | febreeze, hibui, Johan, killerPandas, Magic  |
|           11 |     3359 | 2026-09-04 | Iowa Stormboar  | L   | 0.575      | -            | -                | -                | -         |    -5.58 | febreeze, hibui, Johan, killerPandas, twigs  |
|           10 |     3417 | 2026-09-03 | Villainous      | W   | 0.568      | 0.333        | 0.000 (0.000)    | 0.193 (0.037)    | 0 (0.000) |     6.63 | febreeze, hibui, Johan, killerPandas, Magic  |
|            9 |     3588 | 2026-08-30 | Desi Boyz       | L   | 0.539      | -            | -                | -                | -         |    -5.57 | febreeze, hibui, Johan, killerPandas, Magic  |
|            8 |     3638 | 2026-08-29 | Without a Roof  | L   | 0.535      | -            | -                | -                | -         |    -2.37 | febreeze, hibui, Johan, killerPandas, Magic  |
|            7 |     3641 | 2026-08-29 | NuTorious       | W   | 0.534      | 0.333        | 0.007 (0.001)    | 0.193 (0.034)    | 1 (0.534) |    11.57 | febreeze, hibui, Johan, killerPandas, Magic  |
|            6 |     5259 | 2026-06-30 | Overtake Sector | L   | 0.135      | -            | -                | -                | -         |    -1.49 | febreeze, hibui, Johan, killerPandas, Magic  |
|            5 |     5536 | 2026-06-13 | Olympus         | L   | 0.021      | -            | -                | -                | -         |    -0.44 | hibui, Johan, killerPandas, Magic, relt      |
|            4 |     5541 | 2026-06-13 | DETONATE        | L   | 0.020      | -            | -                | -                | -         |    -0.25 | hibui, Johan, killerPandas, Magic, relt      |
|            3 |     5585 | 2026-06-12 | NuTorious       | W   | 0.015      | 0.303        | 0.007 (0.000)    | 0.193 (0.001)    | 0 (0.000) |     0.35 | hibui, Johan, killerPandas, Magic, relt      |
|            2 |     5592 | 2026-06-12 | NuTorious       | W   | 0.014      | 0.143        | 0.007 (0.000)    | 0.193 (0.000)    | 0 (0.000) |     0.32 | hibui, Johan, killerPandas, Magic, relt      |
|            1 |     5620 | 2026-06-11 | Overtake Sector | L   | 0.009      | -            | -                | -                | -         |    -0.10 | hibui, Johan, killerPandas, Magic, relt      |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($4.10)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-06-14 |      0.027 | $150.00        | $4.10           |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
