### Roster Details<br />
Team Name: Underworld<br />
Roster: extazzy, neskk, paqueta, tgS<br />
Global Rank: [326](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [76]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  503.4<br />
<br />
Final Rank Value (503.4) = Starting Rank Value (501.4) + Head To Head Adjustments (2.1)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.208[<sup>2</sup>](#table1)
- Opponent Network: 0.010[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.054<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 501.4
- 400 + ( ( 0.054 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 501.4


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent       | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                       |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            7 |      545 | 2026-11-11 | QUINTESSÊNCIA  | L   | 1.000      | -            | -                | -                | -         |    -9.42 | extazzy, KLR, neskk, paqueta, tgS            |
|            6 |      591 | 2026-11-09 | BESTIA Academy | W   | 1.000      | 0.354        | 0.000 (0.000)    | 0.189 (0.067)    | 0 (0.000) |    17.92 | extazzy, KLR, neskk, paqueta, tgS            |
|            5 |      679 | 2026-11-06 | MIBR fe        | W   | 0.994      | 0.354        | 0.004 (0.002)    | 0.088 (0.031)    | 0 (0.000) |    20.80 | extazzy, hug1, neskk, paqueta, tgS           |
|            4 |      702 | 2026-11-05 | Grêmio         | L   | 0.987      | -            | -                | -                | -         |    -9.58 | extazzy, hug1, neskk, paqueta, tgS           |
|            3 |      724 | 2026-11-04 | Isurus         | L   | 0.981      | -            | -                | -                | -         |    -5.29 | extazzy, hug1, neskk, paqueta, tgS           |
|            2 |     2718 | 2026-09-18 | MEIA NOITE     | L   | 0.667      | -            | -                | -                | -         |    -5.45 | extazzy, Jhones Macarones, neskk, space, tgS |
|            1 |     2766 | 2026-09-17 | your end       | L   | 0.662      | -            | -                | -                | -         |    -6.89 | extazzy, Jhones Macarones, neskk, space, tgS |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
