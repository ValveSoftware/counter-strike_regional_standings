### Roster Details<br />
Team Name: Next Up<br />
Roster: DaciaBlue3, kickdown, Levi 3R, Lumanare, Zaha<br />
Global Rank: [294](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [194]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  553.8<br />
<br />
Final Rank Value (553.8) = Starting Rank Value (543.9) + Head To Head Adjustments (9.9)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.218[<sup>2</sup>](#table1)
- Opponent Network: 0.014[<sup>2</sup>](#table1)
- LAN Wins: 0.077[<sup>2</sup>](#table1)

The average of these factors is 0.077<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 543.9
- 400 + ( ( 0.077 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 543.9


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent      | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                        |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            5 |     2080 | 2026-10-01 | Falcons Force | L   | 0.751      | -            | -                | -                | -         |    -3.67 | DaciaBlue3, kickdown, Levi 3R, Lumanare, Zaha |
|            4 |     2083 | 2026-10-01 | ABT           | L   | 0.751      | -            | -                | -                | -         |    -5.81 | DaciaBlue3, kickdown, Levi 3R, Lumanare, Zaha |
|            3 |     2092 | 2026-10-01 | aimclub       | L   | 0.751      | -            | -                | -                | -         |    -1.42 | DaciaBlue3, kickdown, Levi 3R, Lumanare, Zaha |
|            2 |     2096 | 2026-10-01 | PURE          | L   | 0.750      | -            | -                | -                | -         |    -1.23 | DaciaBlue3, kickdown, Levi 3R, Lumanare, Zaha |
|            1 |     2099 | 2026-10-01 | NAVI Junior   | W   | 0.750      | 0.349        | 0.010 (0.003)    | 0.523 (0.137)    | 1 (0.750) |    22.03 | DaciaBlue3, kickdown, Levi 3R, Lumanare, Zaha |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
