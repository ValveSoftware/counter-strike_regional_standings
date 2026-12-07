### Roster Details<br />
Team Name: Drip Too Hard<br />
Roster: aNdu, mASKED, rud, Sapec, tein<br />
Global Rank: [320](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [209]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  514.9<br />
<br />
Final Rank Value (514.9) = Starting Rank Value (493.8) + Head To Head Adjustments (21.2)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.197[<sup>2</sup>](#table1)
- Opponent Network: 0.005[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.050<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 493.8
- 400 + ( ( 0.050 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 493.8


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent       | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                             |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           11 |     3790 | 2026-08-26 | UNiTY          | L   | 0.513      | -            | -                | -                | -         |    -0.74 | aNdu, mASKED, rud, Sapec, tein     |
|           10 |     3840 | 2026-08-25 | XMETA          | L   | 0.506      | -            | -                | -                | -         |    -1.91 | aNdu, mASKED, rud, Sapec, tein     |
|            9 |     3913 | 2026-08-23 | MASONIC        | W   | 0.491      | 0.384        | 0.003 (0.000)    | 0.220 (0.042)    | 0 (0.000) |    11.22 | aNdu, mASKED, rud, Sapec, tein     |
|            8 |     3979 | 2026-08-20 | PCIFIC         | W   | 0.472      | 0.384        | 0.000 (0.000)    | 0.011 (0.002)    | 0 (0.000) |     9.94 | aNdu, mASKED, rud, Sapec, tein     |
|            7 |     3999 | 2026-08-19 | Balkan Outlaws | L   | 0.466      | -            | -                | -                | -         |    -1.20 | aNdu, mASKED, rud, Sapec, tein     |
|            6 |     4416 | 2026-08-04 | UNiTY          | L   | 0.366      | -            | -                | -                | -         |    -0.47 | Dr3nquu, joeski, mASKED, rud, tein |
|            5 |     4445 | 2026-08-03 | SPARTA         | L   | 0.359      | -            | -                | -                | -         |    -1.82 | Dr3nquu, joeski, mASKED, rud, tein |
|            4 |     4617 | 2026-07-29 | ex-RUSTEC      | W   | 0.325      | 0.384        | 0.002 (0.000)    | 0.027 (0.003)    | 0 (0.000) |     7.19 | Dr3nquu, joeski, mASKED, rud, tein |
|            3 |     4693 | 2026-07-27 | XMETA          | L   | 0.310      | -            | -                | -                | -         |    -1.18 | Dr3nquu, joeski, mASKED, rud, tein |
|            2 |     5507 | 2026-06-15 | 1win           | L   | 0.030      | -            | -                | -                | -         |    -0.00 | joeski, mASKED, n0te, rud, tein    |
|            1 |     5618 | 2026-06-12 | aAa            | W   | 0.010      | 0.371        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     0.12 | joeski, mASKED, n0te, rud, tein    |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
