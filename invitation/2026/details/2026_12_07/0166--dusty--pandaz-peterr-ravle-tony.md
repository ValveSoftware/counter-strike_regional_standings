### Roster Details<br />
Team Name: DUSTY<br />
Roster: PANDAZ, peterr, RavlE, Tony<br />
Global Rank: [166](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [120]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  774.7<br />
<br />
Final Rank Value (774.7) = Starting Rank Value (763.6) + Head To Head Adjustments (11.1)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.344[<sup>1</sup>](#table2)
- Bounty Collected: 0.215[<sup>2</sup>](#table1)
- Opponent Network: 0.000[<sup>2</sup>](#table1)
- LAN Wins: 0.222[<sup>2</sup>](#table1)

The average of these factors is 0.195<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 763.6
- 400 + ( ( 0.195 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 763.6


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent     | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            5 |      272 | 2026-11-21 | Þór          | W   | 1.000      | 0.305        | 0.004 (0.001)    | 0.000 (0.000)    | 1 (1.000) |     6.46 | Blick, PANDAZ, peterr, RavlE, Tony    |
|            4 |     1914 | 2026-10-03 | Þór          | W   | 0.767      | 0.289        | 0.004 (0.001)    | 0.000 (0.000)    | 1 (0.767) |     5.24 | Blick, PANDAZ, peterr, RavlE, Tony    |
|            3 |     4272 | 2026-08-08 | Fluxo        | L   | 0.392      | -            | -                | -                | -         |    -1.01 | Dabbehhh, PANDAZ, peterr, RavlE, Tony |
|            2 |     4348 | 2026-08-07 | z to forward | W   | 0.384      | 0.818        | 0.000 (0.000)    | 0.000 (0.000)    | 1 (0.384) |     1.40 | Dabbehhh, PANDAZ, peterr, RavlE, Tony |
|            1 |     4364 | 2026-08-07 | Fluxo        | L   | 0.384      | -            | -                | -                | -         |    -0.99 | Dabbehhh, PANDAZ, peterr, RavlE, Tony |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($5,906.60)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.01) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-21 |      1.000 | $4,020.00      | $4,020.00       |
| 2026-10-03 |      0.767 | $2,460.00      | $1,886.60       |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
