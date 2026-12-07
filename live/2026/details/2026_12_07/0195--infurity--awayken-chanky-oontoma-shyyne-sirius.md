### Roster Details<br />
Team Name: INFURITY<br />
Roster: AwaykeN, CHANKY, oontoma, shyyne, sirius<br />
Global Rank: [195](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [140]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  715.9<br />
<br />
Final Rank Value (715.9) = Starting Rank Value (699.5) + Head To Head Adjustments (16.4)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.230[<sup>2</sup>](#table1)
- Opponent Network: 0.039[<sup>2</sup>](#table1)
- LAN Wins: 0.374[<sup>2</sup>](#table1)

The average of these factors is 0.161<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 699.5
- 400 + ( ( 0.161 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 699.5


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent             | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                   |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           15 |      194 | 2026-11-26 | QUAZAR               | L   | 1.000      | -            | -                | -                | -         |    -4.16 | CHANKY, SBT, shyyne, sirius, Summa       |
|           14 |      240 | 2026-11-23 | Lunacy               | L   | 1.000      | -            | -                | -                | -         |    -9.62 | CHANKY, SBT, shyyne, sirius, Summa       |
|           13 |      264 | 2026-11-22 | Banda Chuya          | W   | 1.000      | 0.344        | 0.008 (0.003)    | 0.601 (0.207)    | 0 (0.000) |    17.70 | CHANKY, SBT, shyyne, sirius, Summa       |
|           12 |      284 | 2026-11-21 | MOUZ NXT             | L   | 1.000      | -            | -                | -                | -         |   -10.07 | CHANKY, SBT, shyyne, sirius, Summa       |
|           11 |     2113 | 2026-09-30 | Inner Circle Academy | L   | 0.746      | -            | -                | -                | -         |    -3.86 | AwaykeN, CHANKY, oontoma, shyyne, sirius |
|           10 |     2117 | 2026-09-30 | ex-ENCE              | L   | 0.745      | -            | -                | -                | -         |    -3.92 | AwaykeN, CHANKY, oontoma, shyyne, sirius |
|            9 |     2126 | 2026-09-30 | Balkan Outlaws       | W   | 0.744      | 0.307        | 0.007 (0.002)    | 0.476 (0.109)    | 1 (0.744) |    17.32 | AwaykeN, CHANKY, oontoma, shyyne, sirius |
|            8 |     2159 | 2026-09-29 | KUUSAMO              | W   | 0.739      | 0.307        | 0.000 (0.000)    | 0.284 (0.064)    | 1 (0.739) |    10.32 | AwaykeN, CHANKY, oontoma, shyyne, sirius |
|            7 |     2165 | 2026-09-29 | Inner Circle Academy | L   | 0.738      | -            | -                | -                | -         |    -3.50 | AwaykeN, CHANKY, oontoma, shyyne, sirius |
|            6 |     2172 | 2026-09-29 | HAVENs               | W   | 0.738      | 0.307        | 0.000 (0.000)    | 0.011 (0.003)    | 1 (0.738) |     6.05 | AwaykeN, CHANKY, oontoma, shyyne, sirius |
|            5 |     2315 | 2026-09-26 | Inner Circle Academy | L   | 0.718      | -            | -                | -                | -         |    -4.06 | AwaykeN, CHANKY, oontoma, shyyne, sirius |
|            4 |     2374 | 2026-09-25 | BRUTE                | L   | 0.712      | -            | -                | -                | -         |    -2.86 | AwaykeN, CHANKY, oontoma, shyyne, sirius |
|            3 |     2454 | 2026-09-24 | Diamant              | W   | 0.705      | 0.345        | 0.000 (0.000)    | 0.000 (0.000)    | 1 (0.705) |     3.26 | AwaykeN, CHANKY, oontoma, shyyne, sirius |
|            2 |     2466 | 2026-09-24 | FAFO                 | W   | 0.704      | 0.345        | 0.000 (0.000)    | 0.047 (0.011)    | 1 (0.704) |     6.32 | AwaykeN, CHANKY, oontoma, shyyne, sirius |
|            1 |     2540 | 2026-09-23 | aimclub              | L   | 0.698      | -            | -                | -                | -         |    -2.48 | AwaykeN, CHANKY, oontoma, shyyne, sirius |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
