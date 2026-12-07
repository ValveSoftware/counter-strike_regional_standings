### Roster Details<br />
Team Name: illwill<br />
Roster: 7Kick, hAdji, Maden, shalfey, VLDN<br />
Global Rank: [335](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [217]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  486.9<br />
<br />
Final Rank Value (486.9) = Starting Rank Value (493.1) + Head To Head Adjustments (-6.2)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.199[<sup>2</sup>](#table1)
- Opponent Network: 0.001[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.050<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 493.1
- 400 + ( ( 0.050 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 493.1


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent        | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                             |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           10 |     3859 | 2026-08-25 | Honvéd          | L   | 0.504      | -            | -                | -                | -         |    -2.78 | 7Kick, hAdji, Maden, shalfey, VLDN |
|            9 |     3920 | 2026-08-23 | PRIVATE         | L   | 0.490      | -            | -                | -                | -         |    -0.17 | 7Kick, hAdji, Maden, shalfey, VLDN |
|            8 |     3937 | 2026-08-22 | LUNTIKI         | L   | 0.485      | -            | -                | -                | -         |    -0.21 | 7Kick, hAdji, Maden, shalfey, VLDN |
|            7 |     5141 | 2026-07-09 | Lavked          | L   | 0.192      | -            | -                | -                | -         |    -2.68 | 7Kick, hAdji, Maden, shalfey, VLDN |
|            6 |     5170 | 2026-07-06 | WBT Academy     | L   | 0.170      | -            | -                | -                | -         |    -0.26 | 7Kick, hAdji, Maden, shalfey, VLDN |
|            5 |     5473 | 2026-06-17 | KOLESIE         | L   | 0.046      | -            | -                | -                | -         |    -0.49 | 7Kick, hAdji, Maden, shalfey, VLDN |
|            4 |     5486 | 2026-06-16 | ex-RUBY         | L   | 0.038      | -            | -                | -                | -         |    -0.40 | 7Kick, hAdji, Maden, shalfey, VLDN |
|            3 |     5516 | 2026-06-14 | Nuclear TigeRES | L   | 0.026      | -            | -                | -                | -         |    -0.02 | 7Kick, hAdji, Maden, shalfey, VLDN |
|            2 |     5531 | 2026-06-14 | Virtus.pro      | W   | 0.024      | 0.384        | 0.105 (0.001)    | 0.644 (0.006)    | 0 (0.000) |     0.74 | 7Kick, CRUC1AL, hAdji, Maden, VLDN |
|            1 |     5634 | 2026-06-11 | ex-RUSTEC       | W   | 0.004      | 0.384        | 0.002 (0.000)    | 0.027 (0.000)    | 0 (0.000) |     0.10 | 7Kick, hAdji, Maden, shalfey, VLDN |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
