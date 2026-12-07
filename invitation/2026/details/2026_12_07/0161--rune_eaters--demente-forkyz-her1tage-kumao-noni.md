### Roster Details<br />
Team Name: Rune Eaters<br />
Roster: demente, forkyz, her1tage, kumao, noni<br />
Global Rank: [161](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [117]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  797.3<br />
<br />
Final Rank Value (797.3) = Starting Rank Value (762.0) + Head To Head Adjustments (35.2)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.318[<sup>1</sup>](#table2)
- Bounty Collected: 0.263[<sup>2</sup>](#table1)
- Opponent Network: 0.039[<sup>2</sup>](#table1)
- LAN Wins: 0.158[<sup>2</sup>](#table1)

The average of these factors is 0.194<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 762.0
- 400 + ( ( 0.194 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 762.0


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent       | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                 |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           20 |     1128 | 2026-10-22 | FORZE Reload   | L   | 0.893      | -            | -                | -                | -         |    -3.62 | forkyz, her1tage, noni, raiNyyy, shoxs |
|           19 |     4081 | 2026-08-16 | DNK            | W   | 0.445      | 0.301        | 0.006 (0.001)    | 0.064 (0.009)    | 1 (0.445) |     6.00 | demente, forkyz, her1tage, kumao, noni |
|           18 |     4403 | 2026-08-05 | Butterfly      | L   | 0.371      | -            | -                | -                | -         |    -3.40 | demente, forkyz, her1tage, kumao, noni |
|           17 |     4512 | 2026-08-01 | SPARTA         | W   | 0.345      | 0.384        | 0.002 (0.000)    | 0.378 (0.050)    | 0 (0.000) |     5.42 | demente, forkyz, her1tage, kumao, noni |
|           16 |     4557 | 2026-07-31 | SINNERS        | L   | 0.338      | -            | -                | -                | -         |    -0.34 | demente, forkyz, her1tage, kumao, noni |
|           15 |     4591 | 2026-07-30 | UNiTY          | W   | 0.331      | 0.384        | 0.043 (0.006)    | 0.689 (0.088)    | 0 (0.000) |     8.71 | demente, forkyz, her1tage, kumao, noni |
|           14 |     4615 | 2026-07-29 | Atreides       | W   | 0.325      | 0.384        | 0.000 (0.000)    | 0.062 (0.008)    | 0 (0.000) |     3.39 | demente, forkyz, her1tage, kumao, noni |
|           13 |     4652 | 2026-07-28 | Illyrians      | W   | 0.318      | 0.384        | 0.016 (0.002)    | 0.976 (0.119)    | 0 (0.000) |     5.73 | demente, forkyz, her1tage, kumao, noni |
|           12 |     4679 | 2026-07-27 | SAW Youngsters | W   | 0.312      | 0.384        | 0.002 (0.000)    | 0.404 (0.048)    | -         |     6.02 | demente, forkyz, her1tage, kumao, noni |
|           11 |     4713 | 2026-07-26 | 6yuBoJlbl      | L   | 0.305      | -            | -                | -                | -         |    -4.98 | demente, forkyz, her1tage, kumao, noni |
|           10 |     4733 | 2026-07-25 | ex-RUSTEC      | L   | 0.300      | -            | -                | -                | -         |    -3.73 | demente, forkyz, her1tage, kumao, noni |
|            9 |     4755 | 2026-07-25 | Omega          | W   | 0.298      | 0.396        | 0.043 (0.005)    | 0.361 (0.043)    | 1 (0.298) |     7.98 | demente, forkyz, her1tage, kumao, noni |
|            8 |     4764 | 2026-07-25 | DEPO           | W   | 0.297      | 0.396        | 0.010 (0.001)    | 0.214 (0.025)    | 1 (0.297) |     6.35 | demente, forkyz, her1tage, kumao, noni |
|            7 |     4770 | 2026-07-24 | ALTAY          | W   | 0.296      | 0.396        | 0.001 (0.000)    | 0.011 (0.001)    | 1 (0.296) |     2.88 | demente, forkyz, her1tage, kumao, noni |
|            6 |     4826 | 2026-07-23 | Entropy        | W   | 0.283      | -            | -                | -                | -         |     1.05 | demente, forkyz, her1tage, kumao, noni |
|            5 |     4850 | 2026-07-22 | Black Phoenix  | L   | 0.277      | -            | -                | -                | -         |    -0.20 | demente, forkyz, her1tage, kumao, noni |
|            4 |     5354 | 2026-06-26 | PCIFIC         | L   | 0.104      | -            | -                | -                | -         |    -2.25 | demente, forkyz, her1tage, kumao, noni |
|            3 |     5364 | 2026-06-25 | 6yuBoJlbl      | W   | 0.099      | 0.324        | 0.010 (0.000)    | 0.077 (0.002)    | 1 (0.099) |     1.48 | demente, forkyz, her1tage, kumao, noni |
|            2 |     5374 | 2026-06-25 | Game Point     | W   | 0.097      | -            | -                | -                | 1 (0.097) |     0.36 | demente, forkyz, her1tage, kumao, noni |
|            1 |     5378 | 2026-06-25 | 6yuBoJlbl      | L   | 0.097      | -            | -                | -                | -         |    -1.60 | demente, forkyz, her1tage, kumao, noni |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($3,381.33)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.01) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-08-16 |      0.445 | $3,240.00      | $1,442.58       |
| 2026-07-26 |      0.305 | $6,000.00      | $1,831.50       |
| 2026-06-26 |      0.105 | $1,023.00      | $107.26         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
