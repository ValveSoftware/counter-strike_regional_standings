### Roster Details<br />
Team Name: Omen<br />
Roster: cbass, fArt, z0mb1e<br />
Global Rank: [334](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [78]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  488.5<br />
<br />
Final Rank Value (488.5) = Starting Rank Value (495.8) + Head To Head Adjustments (-7.3)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.201[<sup>2</sup>](#table1)
- Opponent Network: 0.004[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.051<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 495.8
- 400 + ( ( 0.051 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 495.8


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
|            5 |     2644 | 2026-09-20 | F5             | L   | 0.682      | -            | -                | -                | -         |   -11.81 | cbass, fArt, seffuh, serv0, z0mb1e |
|            4 |     2826 | 2026-09-16 | Olympus        | L   | 0.655      | -            | -                | -                | -         |   -10.01 | cbass, fArt, seffuh, serv0, z0mb1e |
|            3 |     2885 | 2026-09-14 | Zomblers       | W   | 0.642      | 0.355        | 0.005 (0.001)    | 0.196 (0.045)    | 0 (0.000) |    14.08 | cbass, fArt, seffuh, serv0, z0mb1e |
|            2 |     5535 | 2026-06-13 | Xiaoma         | W   | 0.021      | 0.143        | 0.000 (0.000)    | 0.001 (0.000)    | 0 (0.000) |     0.25 | cbass, fArt, Roo, yuush1, z0mb1e   |
|            1 |     5590 | 2026-06-12 | raisedbypixels | W   | 0.014      | 0.143        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     0.17 | cbass, fArt, Roo, yuush1, z0mb1e   |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
