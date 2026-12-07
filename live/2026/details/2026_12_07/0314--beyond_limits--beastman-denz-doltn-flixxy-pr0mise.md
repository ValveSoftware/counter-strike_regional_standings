### Roster Details<br />
Team Name: Beyond Limits<br />
Roster: Beastman, denz, doltn, flixxy, Pr0mise<br />
Global Rank: [314](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [72]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  526.7<br />
<br />
Final Rank Value (526.7) = Starting Rank Value (520.3) + Head To Head Adjustments (6.4)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.246[<sup>2</sup>](#table1)
- Opponent Network: 0.012[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.065<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 520.3
- 400 + ( ( 0.065 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 520.3


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent        | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                 |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            7 |     2674 | 2026-09-19 | my life be like | L   | 0.675      | -            | -                | -                | -         |   -11.05 | Beastman, denz, doltn, flixxy, Pr0mise |
|            6 |     3256 | 2026-09-06 | FarmVille       | L   | 0.588      | -            | -                | -                | -         |    -6.35 | Beastman, denz, doltn, flixxy, Pr0mise |
|            5 |     3268 | 2026-09-06 | Iowa Stormboar  | L   | 0.587      | -            | -                | -                | -         |    -4.20 | Beastman, denz, doltn, flixxy, Pr0mise |
|            4 |     3321 | 2026-09-05 | Without a Roof  | W   | 0.581      | 0.333        | 0.038 (0.007)    | 0.432 (0.084)    | 0 (0.000) |    16.44 | Beastman, denz, doltn, flixxy, Pr0mise |
|            3 |     3360 | 2026-09-04 | NuTorious       | W   | 0.574      | 0.333        | 0.007 (0.001)    | 0.193 (0.037)    | 0 (0.000) |    13.84 | Beastman, denz, doltn, flixxy, Pr0mise |
|            2 |     3416 | 2026-09-03 | LAG             | L   | 0.568      | -            | -                | -                | -         |    -0.82 | Beastman, denz, doltn, flixxy, Pr0mise |
|            1 |     5275 | 2026-06-29 | Club 333        | L   | 0.128      | -            | -                | -                | -         |    -1.42 | Beastman, denz, doltn, flixxy, Pr0mise |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
