### Roster Details<br />
Team Name: Four Magic<br />
Roster: GeGo, LkS, sensey, st1xsy, statikS<br />
Global Rank: [214](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [152]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  683.8<br />
<br />
Final Rank Value (683.8) = Starting Rank Value (673.5) + Head To Head Adjustments (10.3)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.251[<sup>2</sup>](#table1)
- Opponent Network: 0.045[<sup>2</sup>](#table1)
- LAN Wins: 0.291[<sup>2</sup>](#table1)

The average of these factors is 0.147<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 673.5
- 400 + ( ( 0.147 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 673.5


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent        | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                             |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           15 |      472 | 2026-11-13 | Alliance        | L   | 1.000      | -            | -                | -                | -         |    -1.25 | bekker, GeGo, LkS, sensey, statikS |
|           14 |      512 | 2026-11-12 | benched gods    | W   | 1.000      | 0.317        | 0.000 (0.000)    | 0.559 (0.177)    | 0 (0.000) |    17.40 | bekker, GeGo, LkS, sensey, statikS |
|           13 |      523 | 2026-11-12 | Alliance        | L   | 1.000      | -            | -                | -                | -         |    -0.98 | bekker, GeGo, LkS, sensey, statikS |
|           12 |      675 | 2026-11-07 | MASONIC         | L   | 0.997      | -            | -                | -                | -         |   -15.18 | GeGo, LkS, sensey, st1xsy, statikS |
|           11 |      699 | 2026-11-06 | SAW Youngsters  | L   | 0.991      | -            | -                | -                | -         |    -9.27 | GeGo, LkS, sensey, st1xsy, statikS |
|           10 |      736 | 2026-11-04 | benched gods    | L   | 0.979      | -            | -                | -                | -         |   -13.76 | GeGo, LkS, sensey, st1xsy, statikS |
|            9 |      759 | 2026-11-03 | LFO 10          | W   | 0.973      | 0.317        | 0.029 (0.009)    | 0.647 (0.200)    | 0 (0.000) |    22.03 | GeGo, LkS, sensey, st1xsy, statikS |
|            8 |      773 | 2026-11-03 | Acend           | L   | 0.972      | -            | -                | -                | -         |    -3.52 | GeGo, LkS, sensey, st1xsy, statikS |
|            7 |     1130 | 2026-10-22 | LPH             | L   | 0.893      | -            | -                | -                | -         |   -11.25 | GeGo, LkS, sensey, st1xsy, statikS |
|            6 |     2292 | 2026-09-26 | BRUTE           | L   | 0.719      | -            | -                | -                | -         |    -2.93 | GeGo, REL, sensey, statikS, XADE   |
|            5 |     2304 | 2026-09-26 | LVLT            | W   | 0.718      | 0.345        | 0.003 (0.001)    | 0.134 (0.033)    | 1 (0.718) |    12.41 | GeGo, REL, sensey, statikS, XADE   |
|            4 |     2399 | 2026-09-25 | HAVU            | L   | 0.711      | -            | -                | -                | -         |    -4.02 | GeGo, REL, sensey, statikS, XADE   |
|            3 |     2446 | 2026-09-24 | 95 Vikings      | W   | 0.705      | 0.345        | 0.000 (0.000)    | 0.000 (0.000)    | 1 (0.705) |     3.40 | GeGo, REL, sensey, statikS, XADE   |
|            2 |     2465 | 2026-09-24 | INFINITE Talent | W   | 0.704      | 0.345        | 0.000 (0.000)    | 0.026 (0.006)    | 1 (0.704) |     4.46 | GeGo, REL, sensey, statikS, XADE   |
|            1 |     2541 | 2026-09-23 | LVLT            | W   | 0.698      | 0.345        | 0.003 (0.001)    | 0.134 (0.032)    | 1 (0.698) |    12.79 | GeGo, REL, sensey, statikS, XADE   |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
