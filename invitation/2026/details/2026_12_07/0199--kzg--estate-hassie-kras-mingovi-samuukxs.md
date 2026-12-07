### Roster Details<br />
Team Name: KZG<br />
Roster: Estate, Hassie, Kras, Mingovi, Samuukxs<br />
Global Rank: [199](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Asia]( ../../standings_asia_2026_12_07.md)<br />
Regional Rank: [21]( ../../standings_asia_2026_12_07.md)<br />
<br />
Final Rank Value:  709.6<br />
<br />
Final Rank Value (709.6) = Starting Rank Value (697.0) + Head To Head Adjustments (12.5)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.256[<sup>1</sup>](#table2)
- Bounty Collected: 0.211[<sup>2</sup>](#table1)
- Opponent Network: 0.004[<sup>2</sup>](#table1)
- LAN Wins: 0.167[<sup>2</sup>](#table1)

The average of these factors is 0.159<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 697.0
- 400 + ( ( 0.159 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 697.0


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent    | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                  |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            5 |     1611 | 2026-10-10 | Abyssal     | L   | 0.815      | -            | -                | -                | -         |    -5.51 | Estate, Hassie, Kras, Mingovi, Samuukxs |
|            4 |     1615 | 2026-10-10 | FlyQuest    | L   | 0.814      | -            | -                | -                | -         |    -0.63 | Estate, Hassie, Kras, Mingovi, Samuukxs |
|            3 |     1651 | 2026-10-10 | BGNS Orange | W   | 0.811      | 0.318        | 0.000 (0.000)    | 0.030 (0.008)    | 1 (0.811) |     6.99 | Estate, Hassie, Kras, Mingovi, Samuukxs |
|            2 |     1671 | 2026-10-09 | Off Chops   | W   | 0.808      | 0.318        | 0.007 (0.002)    | 0.141 (0.036)    | 1 (0.808) |    18.47 | Estate, Hassie, Kras, Mingovi, Samuukxs |
|            1 |     1672 | 2026-10-09 | Ground Zero | L   | 0.808      | -            | -                | -                | -         |    -6.80 | Estate, Hassie, Kras, Mingovi, Samuukxs |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($580.66)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-10-11 |      0.817 | $711.00        | $580.66         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
