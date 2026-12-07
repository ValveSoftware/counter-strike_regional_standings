### Roster Details<br />
Team Name: The Golden Horde<br />
Roster: aRTYSAN, dijarom, forzaN, lyoli, regoshka<br />
Global Rank: [226](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [158]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  674.8<br />
<br />
Final Rank Value (674.8) = Starting Rank Value (629.4) + Head To Head Adjustments (45.5)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.240[<sup>1</sup>](#table2)
- Bounty Collected: 0.235[<sup>2</sup>](#table1)
- Opponent Network: 0.018[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.123<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 629.4
- 400 + ( ( 0.123 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 629.4


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent             | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                    |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            6 |     1558 | 2026-10-12 | ex-RUSTEC            | L   | 0.827      | -            | -                | -                | -         |    -5.62 | aRTYSAN, dijarom, forzaN, lyoli, regoshka |
|            5 |     1561 | 2026-10-12 | GenOne               | W   | 0.826      | 0.143        | 0.031 (0.004)    | 0.619 (0.073)    | 0 (0.000) |    23.73 | aRTYSAN, dijarom, forzaN, lyoli, regoshka |
|            4 |     1567 | 2026-10-12 | Inner Circle Academy | W   | 0.825      | 0.143        | 0.011 (0.001)    | 0.778 (0.092)    | 0 (0.000) |    23.01 | aRTYSAN, dijarom, forzaN, lyoli, regoshka |
|            3 |     2928 | 2026-09-13 | TitanFlow            | L   | 0.632      | -            | -                | -                | -         |    -9.00 | aRTYSAN, dijarom, forzaN, lyoli, regoshka |
|            2 |     2979 | 2026-09-12 | BOJONG               | W   | 0.626      | 0.278        | 0.003 (0.001)    | 0.096 (0.017)    | 0 (0.000) |     9.23 | aRTYSAN, dijarom, forzaN, lyoli, regoshka |
|            1 |     3036 | 2026-09-11 | gothboiclique        | W   | 0.619      | 0.278        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     4.12 | aRTYSAN, dijarom, forzaN, lyoli, regoshka |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($316.48)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-09-13 |      0.633 | $500.00        | $316.48         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
