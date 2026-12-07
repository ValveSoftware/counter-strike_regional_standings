### Roster Details<br />
Team Name: VEXA<br />
Roster: neozix, nolkz, rainny, ryuzen, zock9<br />
Global Rank: [336](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [79]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  485.7<br />
<br />
Final Rank Value (485.7) = Starting Rank Value (481.0) + Head To Head Adjustments (4.8)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.172[<sup>2</sup>](#table1)
- Opponent Network: 0.002[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.043<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 481.0
- 400 + ( ( 0.043 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 481.0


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
|            5 |     5166 | 2026-07-06 | Fake do Biru  | L   | 0.174      | -            | -                | -                | -         |    -1.99 | neozix, nolkz, rainny, ryuzen, zock9 |
|            4 |     5190 | 2026-07-04 | Low Cortisol  | W   | 0.159      | 0.354        | 0.001 (0.000)    | 0.102 (0.006)    | 0 (0.000) |     3.65 | neozix, nolkz, rainny, ryuzen, zock9 |
|            3 |     5230 | 2026-07-02 | JOGA DE TERNO | W   | 0.145      | 0.354        | 0.002 (0.000)    | 0.209 (0.011)    | 0 (0.000) |     3.30 | neozix, nolkz, rainny, ryuzen, zock9 |
|            2 |     5295 | 2026-06-28 | ex-KRÜ        | W   | 0.121      | 0.354        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     1.48 | neozix, nolkz, rainny, ryuzen, zock9 |
|            1 |     5328 | 2026-06-27 | MEIA NOITE    | L   | 0.113      | -            | -                | -                | -         |    -1.69 | neozix, nolkz, rainny, ryuzen, zock9 |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
