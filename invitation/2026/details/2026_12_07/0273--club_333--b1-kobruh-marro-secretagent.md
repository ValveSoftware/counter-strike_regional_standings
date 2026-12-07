### Roster Details<br />
Team Name: Club 333<br />
Roster: b1, kobruh, Marro, SecretAgent<br />
Global Rank: [273](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [61]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  588.9<br />
<br />
Final Rank Value (588.9) = Starting Rank Value (627.6) + Head To Head Adjustments (-38.7)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.267[<sup>1</sup>](#table2)
- Bounty Collected: 0.215[<sup>2</sup>](#table1)
- Opponent Network: 0.007[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.122<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 627.6
- 400 + ( ( 0.122 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 627.6


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent        | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                      |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           15 |     1670 | 2026-10-09 | DETONATE        | L   | 0.808      | -            | -                | -                | -         |   -10.01 | AMC, b1, kobruh, Marro, SecretAgent         |
|           14 |     1718 | 2026-10-08 | OverKnight      | W   | 0.802      | 0.363        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     6.03 | AMC, b1, kobruh, Marro, SecretAgent         |
|           13 |     1771 | 2026-10-07 | Zomblers        | L   | 0.795      | -            | -                | -                | -         |   -11.32 | AMC, b1, kobruh, Marro, SecretAgent         |
|           12 |     2420 | 2026-09-24 | Iowa Stormboar  | L   | 0.708      | -            | -                | -                | -         |   -11.10 | kobruh, Marro, Pol0, Pose1doNN, SecretAgent |
|           11 |     2485 | 2026-09-23 | Zomblers        | W   | 0.702      | 0.363        | 0.005 (0.001)    | 0.196 (0.050)    | 0 (0.000) |    12.43 | kobruh, Marro, Pol0, Pose1doNN, SecretAgent |
|           10 |     2557 | 2026-09-22 | DETONATE        | L   | 0.695      | -            | -                | -                | -         |    -9.45 | kobruh, Marro, Pol0, Pose1doNN, SecretAgent |
|            9 |     3772 | 2026-08-26 | Feistein        | L   | 0.515      | -            | -                | -                | -         |    -7.60 | b1, calamity, kobruh, Marro, SecretAgent    |
|            8 |     3821 | 2026-08-25 | FarmVille       | L   | 0.509      | -            | -                | -                | -         |   -10.99 | b1, calamity, kobruh, Marro, SecretAgent    |
|            7 |     5122 | 2026-07-09 | regain          | L   | 0.195      | -            | -                | -                | -         |    -2.20 | kobruh, MarKE, Marro, mason, SecretAgent    |
|            6 |     5201 | 2026-07-03 | Overtake Sector | W   | 0.155      | 0.303        | 0.021 (0.001)    | 0.379 (0.018)    | 0 (0.000) |     3.06 | kobruh, MarKE, Marro, mason, SecretAgent    |
|            5 |     5275 | 2026-06-29 | Beyond Limits   | W   | 0.128      | 0.303        | 0.000 (0.000)    | 0.042 (0.002)    | 0 (0.000) |     1.42 | kobruh, MarKE, Marro, mason, SecretAgent    |
|            4 |     5412 | 2026-06-21 | Chicken Coop    | L   | 0.075      | -            | -                | -                | -         |    -0.97 | 4TAYLOR, kobruh, laxiee, Marro, SecretAgent |
|            3 |     5425 | 2026-06-20 | Villainous      | W   | 0.068      | 0.398        | 0.001 (0.000)    | 0.018 (0.000)    | 0 (0.000) |     1.05 | 4TAYLOR, kobruh, laxiee, Marro, SecretAgent |
|            2 |     5440 | 2026-06-19 | Playing for fun | W   | 0.062      | 0.398        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     0.63 | 4TAYLOR, kobruh, laxiee, Marro, SecretAgent |
|            1 |     5508 | 2026-06-14 | Olympus         | W   | 0.028      | 0.143        | 0.000 (0.000)    | 0.097 (0.000)    | 0 (0.000) |     0.29 | 4TAYLOR, kobruh, laxiee, Marro, SecretAgent |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($853.80)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-07-09 |      0.195 | $1,500.00      | $292.46         |
| 2026-06-21 |      0.075 | $7,500.00      | $561.35         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
