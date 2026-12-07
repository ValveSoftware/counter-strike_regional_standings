### Roster Details<br />
Team Name: Olympus<br />
Roster: awayy, Bizarre666, k6rdon, relan, Sanzh1k33<br />
Global Rank: [312](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [71]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  530.9<br />
<br />
Final Rank Value (530.9) = Starting Rank Value (495.9) + Head To Head Adjustments (35.0)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.198[<sup>2</sup>](#table1)
- Opponent Network: 0.008[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.051<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 495.9
- 400 + ( ( 0.051 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 495.9


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent        | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                           |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           11 |     2047 | 2026-10-01 | Without a Roof  | L   | 0.754      | -            | -                | -                | -         |    -1.90 | awayy, Bizarre666, k6rdon, relan, Sanzh1k33      |
|           10 |     2268 | 2026-09-26 | Overtake Sector | L   | 0.721      | -            | -                | -                | -         |    -4.95 | awayy, Bizarre666, k6rdon, relan, Sanzh1k33      |
|            9 |     2679 | 2026-09-19 | DETONATE        | W   | 0.675      | 0.333        | 0.004 (0.001)    | 0.201 (0.045)    | 0 (0.000) |    14.50 | awayy, Bizarre666, k6rdon, relan, Sanzh1k33      |
|            8 |     2711 | 2026-09-18 | LAG             | L   | 0.668      | -            | -                | -                | -         |    -1.18 | awayy, Bizarre666, k6rdon, relan, Sanzh1k33      |
|            7 |     2826 | 2026-09-16 | Omen            | W   | 0.655      | 0.355        | 0.000 (0.000)    | 0.025 (0.006)    | 0 (0.000) |    10.01 | awayy, Bizarre666, k6rdon, relan, Sanzh1k33      |
|            6 |     2855 | 2026-09-15 | BucketJonsBoys  | W   | 0.648      | 0.333        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     7.11 | awayy, Bizarre666, k6rdon, relan, Sanzh1k33      |
|            5 |     2887 | 2026-09-14 | Wanted Goons    | W   | 0.642      | 0.355        | 0.000 (0.000)    | 0.125 (0.029)    | 0 (0.000) |    13.04 | awayy, Bizarre666, k6rdon, relan, Sanzh1k33      |
|            4 |     3077 | 2026-09-10 | Marsborne       | L   | 0.615      | -            | -                | -                | -         |    -2.23 | awayy, Bizarre666, k6rdon, relan, Sanzh1k33      |
|            3 |     5508 | 2026-06-14 | Club 333        | L   | 0.028      | -            | -                | -                | -         |    -0.29 | Bizarre666, botanix666, k6rdon, relan, tarturb0b |
|            2 |     5536 | 2026-06-13 | Wanted Goons    | W   | 0.021      | 0.143        | 0.000 (0.000)    | 0.125 (0.000)    | 0 (0.000) |     0.44 | Bizarre666, k6rdon, relan, tarturb0b, tw1nkl3    |
|            1 |     5588 | 2026-06-12 | LAG             | W   | 0.015      | 0.143        | 0.041 (0.000)    | 0.531 (0.001)    | 0 (0.000) |     0.45 | Bizarre666, botanix666, k6rdon, relan, tarturb0b |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
