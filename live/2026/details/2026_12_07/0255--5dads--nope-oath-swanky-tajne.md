### Roster Details<br />
Team Name: 5dads<br />
Roster: nope, Oath, SWANKY, tajne<br />
Global Rank: [255](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Asia]( ../../standings_asia_2026_12_07.md)<br />
Regional Rank: [28]( ../../standings_asia_2026_12_07.md)<br />
<br />
Final Rank Value:  621.6<br />
<br />
Final Rank Value (621.6) = Starting Rank Value (595.2) + Head To Head Adjustments (26.3)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.243[<sup>1</sup>](#table2)
- Bounty Collected: 0.171[<sup>2</sup>](#table1)
- Opponent Network: 0.005[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.105<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 595.2
- 400 + ( ( 0.105 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 595.2


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent         | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                               |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            6 |     2255 | 2026-09-27 | Abyssal          | L   | 0.724      | -            | -                | -                | -         |    -3.18 | nope, Oath, sunshinez, SWANKY, tajne |
|            5 |     2322 | 2026-09-26 | Mikey McSnuggles | W   | 0.717      | 0.270        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     5.03 | ftsrellik, nope, Oath, SWANKY, tajne |
|            4 |     2814 | 2026-09-17 | madlikewizards   | W   | 0.657      | 0.250        | 0.000 (0.000)    | 0.046 (0.008)    | 0 (0.000) |     7.23 | nope, Oath, pufnstuf, SWANKY, tajne  |
|            3 |     3069 | 2026-09-10 | Abyssal          | L   | 0.616      | -            | -                | -                | -         |    -2.31 | nope, Oath, pufnstuf, SWANKY, tajne  |
|            2 |     3251 | 2026-09-06 | Mindfreak        | W   | 0.589      | 0.250        | 0.001 (0.000)    | 0.152 (0.022)    | 0 (0.000) |    12.11 | nope, Oath, pufnstuf, SWANKY, tajne  |
|            1 |     3409 | 2026-09-04 | ex-Arcade        | W   | 0.570      | 0.250        | 0.000 (0.000)    | 0.135 (0.019)    | 0 (0.000) |     7.44 | nope, Oath, pufnstuf, SWANKY, tajne  |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($361.96)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-09-27 |      0.724 | $500.00        | $361.96         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
