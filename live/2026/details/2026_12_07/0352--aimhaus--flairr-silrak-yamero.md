### Roster Details<br />
Team Name: Aimhaus<br />
Roster: flairr, silrak, Yamero<br />
Global Rank: [352](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [225]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  402.0<br />
<br />
Final Rank Value (402.0) = Starting Rank Value (405.6) + Head To Head Adjustments (-3.6)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.000[<sup>2</sup>](#table1)
- Opponent Network: 0.000[<sup>2</sup>](#table1)
- LAN Wins: 0.012[<sup>2</sup>](#table1)

The average of these factors is 0.003<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 405.6
- 400 + ( ( 0.003 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 405.6


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent       | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                     |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            7 |     2144 | 2026-09-29 | ex-ENCE        | L   | 0.740      | -            | -                | -                | -         |    -0.74 | BRK, Ed1m, flairr, silrak, Yamero          |
|            6 |     2150 | 2026-09-29 | Sangal         | L   | 0.740      | -            | -                | -                | -         |    -0.13 | BRK, Ed1m, flairr, silrak, Yamero          |
|            5 |     2154 | 2026-09-29 | Balkan Outlaws | L   | 0.739      | -            | -                | -                | -         |    -1.22 | BRK, Ed1m, flairr, silrak, Yamero          |
|            4 |     5291 | 2026-06-29 | BERG           | L   | 0.124      | -            | -                | -                | -         |    -1.34 | blazekiNho, flairr, nisker, silrak, Yamero |
|            3 |     5313 | 2026-06-28 | Coalesce       | L   | 0.118      | -            | -                | -                | -         |    -1.83 | blazekiNho, flairr, nisker, silrak, Yamero |
|            2 |     5317 | 2026-06-28 | GAMEHARMONY    | W   | 0.118      | 0.303        | 0.000 (0.000)    | 0.000 (0.000)    | 1 (0.118) |     1.81 | blazekiNho, flairr, nisker, silrak, Yamero |
|            1 |     5318 | 2026-06-28 | Leo            | L   | 0.117      | -            | -                | -                | -         |    -0.20 | blazekiNho, flairr, nisker, silrak, Yamero |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
