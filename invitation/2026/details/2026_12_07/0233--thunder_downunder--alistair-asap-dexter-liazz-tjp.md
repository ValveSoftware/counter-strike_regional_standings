### Roster Details<br />
Team Name: THUNDER dOWNUNDER<br />
Roster: aliStair, asap, dexter, Liazz, TjP<br />
Global Rank: [233](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Asia]( ../../standings_asia_2026_12_07.md)<br />
Regional Rank: [24]( ../../standings_asia_2026_12_07.md)<br />
<br />
Final Rank Value:  653.3<br />
<br />
Final Rank Value (653.3) = Starting Rank Value (639.3) + Head To Head Adjustments (14.1)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.235[<sup>1</sup>](#table2)
- Bounty Collected: 0.199[<sup>2</sup>](#table1)
- Opponent Network: 0.004[<sup>2</sup>](#table1)
- LAN Wins: 0.075[<sup>2</sup>](#table1)

The average of these factors is 0.128<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 639.3
- 400 + ( ( 0.128 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 639.3


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent    | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                             |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            5 |     4941 | 2026-07-18 | Ground Zero | L   | 0.250      | -            | -                | -                | -         |    -2.03 | aliStair, asap, dexter, Liazz, TjP |
|            4 |     4944 | 2026-07-17 | FlyQuest    | L   | 0.249      | -            | -                | -                | -         |    -0.11 | aliStair, asap, dexter, Liazz, TjP |
|            3 |     4945 | 2026-07-17 | Ground Zero | W   | 0.248      | 0.316        | 0.007 (0.001)    | 0.196 (0.015)    | 1 (0.248) |     5.86 | aliStair, asap, dexter, Liazz, TjP |
|            2 |     4987 | 2026-07-16 | Rooster     | W   | 0.242      | 0.316        | 0.005 (0.000)    | 0.235 (0.018)    | 1 (0.242) |     5.52 | aliStair, asap, dexter, Liazz, TjP |
|            1 |     4988 | 2026-07-16 | Mindfreak   | W   | 0.242      | 0.316        | 0.001 (0.000)    | 0.152 (0.012)    | 1 (0.242) |     4.82 | aliStair, asap, dexter, Liazz, TjP |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($263.36)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-07-18 |      0.255 | $1,034.00      | $263.36         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
