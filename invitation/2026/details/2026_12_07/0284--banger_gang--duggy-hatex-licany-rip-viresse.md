### Roster Details<br />
Team Name: Banger Gang<br />
Roster: duggy, hatex, licaNy, Rip, Viresse<br />
Global Rank: [284](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [186]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  569.2<br />
<br />
Final Rank Value (569.2) = Starting Rank Value (522.0) + Head To Head Adjustments (47.2)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.243[<sup>2</sup>](#table1)
- Opponent Network: 0.019[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.065<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 522.0
- 400 + ( ( 0.065 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 522.0


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent    | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                             |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            6 |     2724 | 2026-09-18 | NAVI Junior | L   | 0.666      | -            | -                | -                | -         |    -1.24 | duggy, hatex, licaNy, Rip, Viresse |
|            5 |     2833 | 2026-09-16 | ZOTIX       | W   | 0.653      | 0.357        | 0.003 (0.001)    | 0.142 (0.033)    | 0 (0.000) |    13.09 | duggy, hatex, licaNy, Rip, Viresse |
|            4 |     2893 | 2026-09-14 | Dark Moon   | W   | 0.640      | 0.357        | 0.000 (0.000)    | 0.021 (0.005)    | 0 (0.000) |     6.08 | duggy, hatex, licaNy, Rip, Viresse |
|            3 |     3021 | 2026-09-11 | WBT Academy | W   | 0.620      | 0.357        | 0.032 (0.007)    | 0.585 (0.129)    | 0 (0.000) |    17.80 | duggy, hatex, licaNy, Rip, Viresse |
|            2 |     3199 | 2026-09-08 | Younglings  | W   | 0.599      | 0.357        | 0.001 (0.000)    | 0.097 (0.021)    | 0 (0.000) |    12.07 | duggy, hatex, licaNy, Rip, Viresse |
|            1 |     3333 | 2026-09-05 | NAVI Junior | L   | 0.579      | -            | -                | -                | -         |    -0.62 | duggy, hatex, licaNy, qw1, Viresse |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
