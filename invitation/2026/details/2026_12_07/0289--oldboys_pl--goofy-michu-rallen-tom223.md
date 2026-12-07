### Roster Details<br />
Team Name: OLDBOYS PL<br />
Roster: Goofy, MICHU, rallen, ToM223<br />
Global Rank: [289](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [190]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  558.8<br />
<br />
Final Rank Value (558.8) = Starting Rank Value (523.4) + Head To Head Adjustments (35.5)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.243[<sup>2</sup>](#table1)
- Opponent Network: 0.022[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.066<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 523.4
- 400 + ( ( 0.066 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 523.4


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent             | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                 |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            7 |     2729 | 2026-09-18 | Spirit Academy Green | L   | 0.666      | -            | -                | -                | -         |    -7.54 | Goofy, hades, MICHU, rallen, ToM223    |
|            6 |     2782 | 2026-09-17 | BERG                 | W   | 0.659      | 0.357        | 0.000 (0.000)    | 0.135 (0.032)    | 0 (0.000) |    11.71 | Goofy, hades, MICHU, rallen, ToM223    |
|            5 |     2892 | 2026-09-14 | LPH                  | W   | 0.640      | 0.357        | 0.004 (0.001)    | 0.311 (0.071)    | 0 (0.000) |    15.28 | Goofy, hades, MICHU, rallen, ToM223    |
|            4 |     3085 | 2026-09-10 | NAVI Junior          | L   | 0.613      | -            | -                | -                | -         |    -0.84 | Goofy, gwizdakk, MICHU, rallen, ToM223 |
|            3 |     3324 | 2026-09-05 | WBT Academy          | W   | 0.580      | 0.357        | 0.032 (0.007)    | 0.585 (0.121)    | 0 (0.000) |    16.98 | Goofy, hades, MICHU, rallen, ToM223    |
|            2 |     5513 | 2026-06-14 | TTG                  | L   | 0.027      | -            | -                | -                | -         |    -0.45 | Goofy, MICHU, rallen, ToM223, tudsoN   |
|            1 |     5594 | 2026-06-12 | DONSTU               | W   | 0.013      | 0.143        | 0.005 (0.000)    | 0.396 (0.001)    | 0 (0.000) |     0.33 | Goofy, gwizdakk, MICHU, rallen, tudsoN |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
