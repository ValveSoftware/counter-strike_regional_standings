### Roster Details<br />
Team Name: DETONATE<br />
Roster: chante, CoolComs, CrePoW, Pose1doNN, tatm<br />
Global Rank: [211](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [39]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  691.0<br />
<br />
Final Rank Value (691.0) = Starting Rank Value (697.6) + Head To Head Adjustments (-6.5)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.317[<sup>1</sup>](#table2)
- Bounty Collected: 0.213[<sup>2</sup>](#table1)
- Opponent Network: 0.006[<sup>2</sup>](#table1)
- LAN Wins: 0.103[<sup>2</sup>](#table1)

The average of these factors is 0.160<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 697.6
- 400 + ( ( 0.160 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 697.6


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent     | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                    |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            8 |      399 | 2026-11-15 | LAG          | L   | 1.000      | -            | -                | -                | -         |    -4.02 | CoolComs, CrePoW, Pose1doNN, spud, tatm   |
|            7 |      430 | 2026-11-14 | Celestial    | W   | 1.000      | 0.396        | 0.003 (0.001)    | 0.037 (0.015)    | 1 (1.000) |    14.67 | CoolComs, CrePoW, Pose1doNN, spud, tatm   |
|            6 |      610 | 2026-11-08 | Elusive      | L   | 1.000      | -            | -                | -                | -         |   -17.73 | chante, CoolComs, CrePoW, Pose1doNN, tatm |
|            5 |      611 | 2026-11-08 | Feistein     | L   | 1.000      | -            | -                | -                | -         |   -19.93 | chante, CoolComs, CrePoW, Pose1doNN, tatm |
|            4 |      640 | 2026-11-07 | Keep Talking | W   | 1.000      | 0.303        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     4.54 | chante, CoolComs, CrePoW, Pose1doNN, tatm |
|            3 |     1315 | 2026-10-18 | KODEX        | W   | 0.868      | 0.278        | 0.000 (0.000)    | 0.057 (0.014)    | 0 (0.000) |     8.55 | chante, CoolComs, CrePoW, Pose1doNN, tatm |
|            2 |     1317 | 2026-10-18 | LAG          | L   | 0.868      | -            | -                | -                | -         |    -4.01 | chante, CoolComs, CrePoW, Pose1doNN, tatm |
|            1 |     1329 | 2026-10-18 | FarmVille    | W   | 0.866      | 0.278        | 0.003 (0.001)    | 0.150 (0.036)    | 0 (0.000) |    11.40 | chante, CoolComs, CrePoW, Pose1doNN, tatm |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($3,325.60)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.01) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-15 |      1.000 | $3,000.00      | $3,000.00       |
| 2026-10-18 |      0.868 | $375.00        | $325.60         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
