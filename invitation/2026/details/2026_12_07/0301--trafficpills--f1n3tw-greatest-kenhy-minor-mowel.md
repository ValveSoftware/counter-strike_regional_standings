### Roster Details<br />
Team Name: TrafficPills<br />
Roster: F1n3tw, GREATEST, KENHY, Minor, MoWeL<br />
Global Rank: [301](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [199]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  545.4<br />
<br />
Final Rank Value (545.4) = Starting Rank Value (540.8) + Head To Head Adjustments (4.6)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.198[<sup>2</sup>](#table1)
- Opponent Network: 0.014[<sup>2</sup>](#table1)
- LAN Wins: 0.090[<sup>2</sup>](#table1)

The average of these factors is 0.076<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 540.8
- 400 + ( ( 0.076 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 540.8


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent        | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            8 |     1244 | 2026-10-20 | Y23             | L   | 0.878      | -            | -                | -                | -         |    -9.44 | F1n3tw, GREATEST, KENHY, Minor, MoWeL |
|            7 |     1257 | 2026-10-20 | Nemesis         | L   | 0.877      | -            | -                | -                | -         |    -0.32 | F1n3tw, GREATEST, KENHY, Minor, MoWeL |
|            6 |     1262 | 2026-10-20 | Y23             | W   | 0.876      | 0.435        | 0.001 (0.001)    | 0.110 (0.042)    | 1 (0.876) |    18.43 | F1n3tw, GREATEST, KENHY, Minor, MoWeL |
|            5 |     2747 | 2026-09-18 | Hype Tech       | L   | 0.665      | -            | -                | -                | -         |    -1.63 | F1n3tw, GREATEST, KENHY, Minor, MoWeL |
|            4 |     2840 | 2026-09-16 | KAMUI           | L   | 0.652      | -            | -                | -                | -         |    -6.77 | F1n3tw, GREATEST, KENHY, Minor, MoWeL |
|            3 |     2958 | 2026-09-13 | Phantom Academy | L   | 0.630      | -            | -                | -                | -         |    -7.08 | F1n3tw, GREATEST, KENHY, Minor, MoWeL |
|            2 |     3049 | 2026-09-11 | Falcons Force   | W   | 0.618      | 0.371        | 0.002 (0.000)    | 0.419 (0.096)    | 0 (0.000) |    17.19 | F1n3tw, GREATEST, KENHY, Minor, MoWeL |
|            1 |     3954 | 2026-08-21 | Younglings      | L   | 0.479      | -            | -                | -                | -         |    -5.79 | F1n3tw, GREATEST, KENHY, LECY, MoWeL  |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
