### Roster Details<br />
Team Name: Toobisie<br />
Roster: byali, dycha, hades, mASKED, Sobol<br />
Global Rank: [232](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [164]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  655.9<br />
<br />
Final Rank Value (655.9) = Starting Rank Value (600.0) + Head To Head Adjustments (55.9)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.262[<sup>2</sup>](#table1)
- Opponent Network: 0.070[<sup>2</sup>](#table1)
- LAN Wins: 0.097[<sup>2</sup>](#table1)

The average of these factors is 0.107<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 600.0
- 400 + ( ( 0.107 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 600.0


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
|           11 |      902 | 2026-10-30 | BASEMENT BOYS | L   | 0.945      | -            | -                | -                | -         |    -2.83 | byali, dycha, hades, mASKED, Sobol   |
|           10 |      910 | 2026-10-30 | Natus Vincere | L   | 0.944      | -            | -                | -                | -         |    -0.06 | byali, dycha, hades, mASKED, Sobol   |
|            9 |      911 | 2026-10-30 | BASEMENT BOYS | W   | 0.943      | 0.349        | 0.008 (0.003)    | 0.624 (0.205)    | 1 (0.943) |    27.26 | byali, dycha, hades, mASKED, Sobol   |
|            8 |     1540 | 2026-10-13 | XMETA         | L   | 0.832      | -            | -                | -                | -         |    -3.52 | dycha, hades, kRaSnaL, mASKED, Sobol |
|            7 |     2667 | 2026-09-20 | STATE         | L   | 0.678      | -            | -                | -                | -         |    -2.19 | byali, dycha, hades, mASKED, Sobol   |
|            6 |     2691 | 2026-09-19 | Falcons Force | W   | 0.673      | 0.371        | 0.002 (0.000)    | 0.419 (0.104)    | 0 (0.000) |    17.36 | byali, dycha, hades, mASKED, Sobol   |
|            5 |     2810 | 2026-09-17 | Vexar         | L   | 0.658      | -            | -                | -                | -         |    -7.35 | byali, dycha, hades, mASKED, Sobol   |
|            4 |     2852 | 2026-09-16 | Hype Tech     | W   | 0.650      | 0.371        | 0.048 (0.012)    | 1.000 (0.241)    | 0 (0.000) |    18.27 | byali, dycha, hades, mASKED, Sobol   |
|            3 |     2906 | 2026-09-14 | VELQOR        | W   | 0.638      | 0.371        | 0.003 (0.001)    | 0.637 (0.150)    | 0 (0.000) |    14.19 | byali, dycha, mASKED, POLO, Sobol    |
|            2 |     3056 | 2026-09-11 | Honvéd        | L   | 0.617      | -            | -                | -                | -         |    -5.02 | byali, dycha, mASKED, POLO, Sobol    |
|            1 |     3578 | 2026-08-30 | fnatic        | L   | 0.540      | -            | -                | -                | -         |    -0.17 | dycha, gwizdakk, mASKED, POLO, Sobol |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
