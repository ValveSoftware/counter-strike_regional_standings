### Roster Details<br />
Team Name: Honvéd<br />
Roster: 1NSERT2, fleav, iBALLY, noleN<br />
Global Rank: [324](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [211]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  504.8<br />
<br />
Final Rank Value (504.8) = Starting Rank Value (491.4) + Head To Head Adjustments (13.4)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.179[<sup>2</sup>](#table1)
- Opponent Network: 0.018[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.049<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 491.4
- 400 + ( ( 0.049 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 491.4


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent       | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                   |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            9 |     2636 | 2026-09-21 | Misa           | L   | 0.685      | -            | -                | -                | -         |    -3.51 | 1NSERT2, excien, fleav, iBALLY, noleN    |
|            8 |     3618 | 2026-08-30 | Drama          | W   | 0.538      | 0.344        | 0.000 (0.000)    | 0.643 (0.119)    | 0 (0.000) |    11.85 | 1NSERT2, esor, excien, fleav, iBALLY     |
|            7 |     3660 | 2026-08-29 | SPARTA         | L   | 0.532      | -            | -                | -                | -         |    -2.21 | 1NSERT2, esor, excien, fleav, iBALLY     |
|            6 |     3985 | 2026-08-20 | SAW Youngsters | W   | 0.471      | 0.303        | 0.002 (0.000)    | 0.404 (0.058)    | 0 (0.000) |    12.94 | 1NSERT2, fleav, iBALLY, marTineZ, noleN  |
|            5 |     4657 | 2026-07-28 | 33             | L   | 0.317      | -            | -                | -                | -         |    -0.74 | 1NSERT2, fleav, iBALLY, marTineZ, noleN  |
|            4 |     4687 | 2026-07-27 | SPARTA         | L   | 0.311      | -            | -                | -                | -         |    -1.58 | 1NSERT2, fleav, iBALLY, marTineZ, noleN  |
|            3 |     5017 | 2026-07-15 | Entropy        | L   | 0.232      | -            | -                | -                | -         |    -2.80 | 1NSERT2, Aaron, fleav, iBALLY, noleN     |
|            2 |     5039 | 2026-07-14 | GenOne         | L   | 0.224      | -            | -                | -                | -         |    -0.24 | 1NSERT2, excien, fleav, iBALLY, noleN    |
|            1 |     5395 | 2026-06-24 | Illyrians      | L   | 0.090      | -            | -                | -                | -         |    -0.34 | 1NSERT2, iBALLY, Kamion, marTineZ, noleN |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
