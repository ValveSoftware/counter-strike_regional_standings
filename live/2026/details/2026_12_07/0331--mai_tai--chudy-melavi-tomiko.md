### Roster Details<br />
Team Name: Mai Tai<br />
Roster: chudy, Melavi, tomiko<br />
Global Rank: [331](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [215]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  499.7<br />
<br />
Final Rank Value (499.7) = Starting Rank Value (493.4) + Head To Head Adjustments (6.3)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.194[<sup>2</sup>](#table1)
- Opponent Network: 0.007[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.050<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 493.4
- 400 + ( ( 0.050 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 493.4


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
|            6 |     3242 | 2026-09-07 | Spirit Academy | L   | 0.591      | -            | -                | -                | -         |    -1.63 | chudy, Melavi, sEIS, tomiko, wazak |
|            5 |     3310 | 2026-09-06 | NAVI Junior    | L   | 0.584      | -            | -                | -                | -         |    -0.56 | chudy, Melavi, sEIS, tomiko, wazak |
|            4 |     4721 | 2026-07-26 | Misa           | W   | 0.304      | 0.344        | 0.004 (0.000)    | 0.469 (0.049)    | 0 (0.000) |     7.70 | chudy, Melavi, Nami, Pelle, wazak  |
|            3 |     5254 | 2026-07-01 | DONSTU         | L   | 0.137      | -            | -                | -                | -         |    -0.84 | chudy, Maze, Melavi, Nami, tomiko  |
|            2 |     5283 | 2026-06-29 | Entropy        | L   | 0.125      | -            | -                | -                | -         |    -1.53 | chudy, Maze, Melavi, Nami, tomiko  |
|            1 |     5335 | 2026-06-27 | Kappa Bar      | W   | 0.111      | 0.303        | 0.008 (0.000)    | 0.610 (0.021)    | 0 (0.000) |     3.20 | aimy, chudy, Melavi, Nami, tomiko  |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
