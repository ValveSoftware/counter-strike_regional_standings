### Roster Details<br />
Team Name: HAVENs<br />
Roster: Brens, FABEN, Pleb0rs, whitezins<br />
Global Rank: [325](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [212]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  503.6<br />
<br />
Final Rank Value (503.6) = Starting Rank Value (512.3) + Head To Head Adjustments (-8.6)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.201[<sup>2</sup>](#table1)
- Opponent Network: 0.008[<sup>2</sup>](#table1)
- LAN Wins: 0.032[<sup>2</sup>](#table1)

The average of these factors is 0.060<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 512.3
- 400 + ( ( 0.060 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 512.3


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent             | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                     |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            8 |     2161 | 2026-09-29 | Inner Circle Academy | L   | 0.739      | -            | -                | -                | -         |    -1.25 | FABEN, ledzh1t, Loodi, Pleb0rs, whitezins  |
|            7 |     2166 | 2026-09-29 | KUUSAMO              | L   | 0.738      | -            | -                | -                | -         |    -6.85 | FABEN, ledzh1t, Loodi, Pleb0rs, whitezins  |
|            6 |     2172 | 2026-09-29 | INFURITY             | L   | 0.738      | -            | -                | -                | -         |    -6.05 | FABEN, ledzh1t, Loodi, Pleb0rs, whitezins  |
|            5 |     4522 | 2026-08-01 | The Last Resort      | L   | 0.344      | -            | -                | -                | -         |    -0.42 | Atoks1l, Brens, FABEN, Pleb0rs, whitezins  |
|            4 |     4529 | 2026-08-01 | Liquid               | L   | 0.344      | -            | -                | -                | -         |    -0.02 | Atoks1l, Brens, FABEN, Pleb0rs, whitezins  |
|            3 |     4683 | 2026-07-27 | ASTRAL               | L   | 0.311      | -            | -                | -                | -         |    -0.90 | Brens, FABEN, m1kketye, Pleb0rs, whitezins |
|            2 |     4685 | 2026-07-27 | Noir Verse           | W   | 0.311      | 0.303        | 0.011 (0.001)    | 0.864 (0.081)    | 1 (0.311) |     8.66 | Brens, FABEN, m1kketye, Pleb0rs, whitezins |
|            1 |     4691 | 2026-07-27 | Azuolas              | L   | 0.311      | -            | -                | -                | -         |    -1.80 | Brens, FABEN, m1kketye, Pleb0rs, whitezins |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
