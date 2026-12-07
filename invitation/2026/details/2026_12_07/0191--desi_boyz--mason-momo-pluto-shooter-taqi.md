### Roster Details<br />
Team Name: Desi Boyz<br />
Roster: mason, Momo, Pluto, Shooter, Taqi<br />
Global Rank: [191](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [34]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  725.5<br />
<br />
Final Rank Value (725.5) = Starting Rank Value (734.1) + Head To Head Adjustments (-8.6)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.275[<sup>1</sup>](#table2)
- Bounty Collected: 0.249[<sup>2</sup>](#table1)
- Opponent Network: 0.027[<sup>2</sup>](#table1)
- LAN Wins: 0.166[<sup>2</sup>](#table1)

The average of these factors is 0.179<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 734.1
- 400 + ( ( 0.179 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 734.1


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
|           17 |     1667 | 2026-10-09 | EMPIRE          | L   | 0.808      | -            | -                | -                | -         |   -15.67 | jsfeltner, mason, Momo, Shooter, Taqi  |
|           16 |     1719 | 2026-10-08 | Zomblers        | L   | 0.801      | -            | -                | -                | -         |   -16.18 | jsfeltner, mason, Momo, Shooter, Taqi  |
|           15 |     1770 | 2026-10-07 | OverKnight      | W   | 0.795      | 0.363        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     2.90 | jsfeltner, mason, Momo, Shooter, Taqi  |
|           14 |     2337 | 2026-09-25 | Without a Roof  | L   | 0.715      | -            | -                | -                | -         |    -6.08 | mason, Momo, Pluto, Shooter, Taqi      |
|           13 |     2712 | 2026-09-18 | Overtake Sector | W   | 0.668      | 0.355        | 0.021 (0.005)    | 0.379 (0.090)    | 0 (0.000) |    10.71 | mason, Momo, Pluto, Shooter, Taqi      |
|           12 |     2965 | 2026-09-12 | Marsborne       | L   | 0.629      | -            | -                | -                | -         |    -7.33 | mason, Momo, Pluto, Shooter, Taqi      |
|           11 |     3073 | 2026-09-10 | Zomblers        | W   | 0.615      | 0.355        | 0.005 (0.001)    | 0.196 (0.043)    | 0 (0.000) |     7.21 | mason, Momo, Pluto, Shooter, Taqi      |
|           10 |     3260 | 2026-09-06 | Without a Roof  | L   | 0.588      | -            | -                | -                | -         |    -5.28 | mason, Momo, Pluto, Shooter, Taqi      |
|            9 |     3265 | 2026-09-06 | LAG             | L   | 0.587      | -            | -                | -                | -         |    -3.00 | mason, Momo, Pluto, Shooter, Taqi      |
|            8 |     3320 | 2026-09-05 | Wanted Goons    | W   | 0.581      | 0.333        | 0.000 (0.000)    | 0.125 (0.024)    | 0 (0.000) |     5.72 | mason, Momo, Pluto, Shooter, Taqi      |
|            7 |     3368 | 2026-09-04 | SportsBetExpert | L   | 0.574      | -            | -                | -                | -         |    -2.77 | mason, Momo, Pluto, Shooter, Taqi      |
|            6 |     3410 | 2026-09-03 | Chicken Coop    | W   | 0.568      | 0.333        | 0.013 (0.002)    | 0.132 (0.025)    | 0 (0.000) |     7.63 | mason, Momo, Pluto, Shooter, Taqi      |
|            5 |     3572 | 2026-08-30 | SportsBetExpert | L   | 0.540      | -            | -                | -                | -         |    -2.55 | jsfeltner, mason, Momo, Shooter, Wilky |
|            4 |     3588 | 2026-08-30 | Wanted Goons    | W   | 0.539      | 0.333        | 0.000 (0.000)    | 0.125 (0.023)    | 1 (0.539) |     5.57 | jsfeltner, mason, Momo, Shooter, Wilky |
|            3 |     3629 | 2026-08-30 | regain          | W   | 0.536      | 0.333        | 0.007 (0.001)    | 0.329 (0.059)    | 1 (0.536) |     8.19 | jsfeltner, mason, Momo, Shooter, Wilky |
|            2 |     3633 | 2026-08-29 | KODEX           | W   | 0.535      | 0.333        | 0.000 (0.000)    | 0.057 (0.010)    | 1 (0.535) |     4.84 | jsfeltner, mason, Momo, Shooter, Wilky |
|            1 |     3639 | 2026-08-29 | LAG             | L   | 0.534      | -            | -                | -                | -         |    -2.54 | jsfeltner, mason, Momo, Shooter, Wilky |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($1,107.83)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-09-27 |      0.728 | $1,000.00      | $728.42         |
| 2026-08-30 |      0.542 | $700.00        | $379.41         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
