### Roster Details<br />
Team Name: Banda Chuya<br />
Roster: ezox, manio, pendzelek, Showk, wazak<br />
Global Rank: [357](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [229]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  394.6<br />
<br />
Final Rank Value (394.6) = Starting Rank Value (400.3) + Head To Head Adjustments (-5.7)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.000[<sup>2</sup>](#table1)
- Opponent Network: 0.001[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.000<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 400.3
- 400 + ( ( 0.000 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 400.3


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent      | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                               |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            6 |     3030 | 2026-09-11 | LPH           | L   | 0.620      | -            | -                | -                | -         |    -2.35 | ezox, manio, pendzelek, Showk, wazak |
|            5 |     3151 | 2026-09-09 | JUMBO         | W   | 0.606      | 0.357        | 0.000 (0.000)    | 0.031 (0.007)    | 0 (0.000) |    10.82 | ezox, manio, pendzelek, run1c, wazak |
|            4 |     3338 | 2026-09-05 | Dark Moon     | L   | 0.579      | -            | -                | -                | -         |    -8.86 | ezox, manio, pendzelek, run1c, Showk |
|            3 |     4546 | 2026-07-31 | mellren       | L   | 0.339      | -            | -                | -                | -         |    -0.84 | ezox, manio, pendzelek, Showk, wazak |
|            2 |     4575 | 2026-07-30 | Young TigeRES | L   | 0.333      | -            | -                | -                | -         |    -1.29 | ezox, manio, pendzelek, Showk, wazak |
|            1 |     5109 | 2026-07-10 | The Boys      | L   | 0.200      | -            | -                | -                | -         |    -3.15 | ezox, maaryy, manio, Showk, wazak    |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
