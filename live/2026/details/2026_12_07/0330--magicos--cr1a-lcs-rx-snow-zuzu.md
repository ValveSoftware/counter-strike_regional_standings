### Roster Details<br />
Team Name: MAGICOS<br />
Roster: Cr1a, Lcs, rx, snow, zuzu<br />
Global Rank: [330](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [77]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  501.1<br />
<br />
Final Rank Value (501.1) = Starting Rank Value (498.4) + Head To Head Adjustments (2.7)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.206[<sup>2</sup>](#table1)
- Opponent Network: 0.005[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.053<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 498.4
- 400 + ( ( 0.053 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 498.4


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent        | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                    |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           10 |     4773 | 2026-07-24 | BARCA           | L   | 0.294      | -            | -                | -                | -         |    -0.31 | Cr1a, Lcs, rx, snow, zuzu |
|            9 |     4830 | 2026-07-22 | Procyon         | W   | 0.280      | 0.354        | 0.014 (0.001)    | 0.489 (0.049)    | 0 (0.000) |     7.79 | Cr1a, Lcs, rx, snow, zuzu |
|            8 |     4878 | 2026-07-20 | EXODIA          | W   | 0.266      | 0.354        | 0.000 (0.000)    | 0.028 (0.003)    | 0 (0.000) |     3.13 | Cr1a, Lcs, rx, snow, zuzu |
|            7 |     4919 | 2026-07-18 | Sementes do Mal | L   | 0.254      | -            | -                | -                | -         |    -4.02 | Cr1a, Lcs, rx, snow, zuzu |
|            6 |     4949 | 2026-07-17 | BESTIA Academy  | L   | 0.248      | -            | -                | -                | -         |    -3.36 | Cr1a, Lcs, rx, snow, zuzu |
|            5 |     5030 | 2026-07-14 | Vasco           | W   | 0.226      | 0.354        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     2.58 | Cr1a, Lcs, rx, snow, zuzu |
|            4 |     5171 | 2026-07-05 | ALKA            | L   | 0.167      | -            | -                | -                | -         |    -1.25 | Cr1a, Lcs, rx, snow, zuzu |
|            3 |     5241 | 2026-07-01 | Low Cortisol    | L   | 0.139      | -            | -                | -                | -         |    -1.27 | Cr1a, Lcs, rx, snow, zuzu |
|            2 |     5263 | 2026-06-30 | BESTIA Academy  | L   | 0.133      | -            | -                | -                | -         |    -1.85 | Cr1a, Lcs, rx, snow, zuzu |
|            1 |     5332 | 2026-06-27 | ex-KRÜ          | W   | 0.112      | 0.354        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     1.29 | Cr1a, Lcs, rx, snow, zuzu |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
