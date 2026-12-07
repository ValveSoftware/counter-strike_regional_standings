### Roster Details<br />
Team Name: Villainous<br />
Roster: Burglar, DYLAN, Jolts, Panic, Sunk<br />
Global Rank: [252](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [52]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  623.2<br />
<br />
Final Rank Value (623.2) = Starting Rank Value (618.7) + Head To Head Adjustments (4.5)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.234[<sup>1</sup>](#table2)
- Bounty Collected: 0.190[<sup>2</sup>](#table1)
- Opponent Network: 0.002[<sup>2</sup>](#table1)
- LAN Wins: 0.044[<sup>2</sup>](#table1)

The average of these factors is 0.117<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 618.7
- 400 + ( ( 0.117 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 618.7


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
|            6 |     5060 | 2026-07-12 | NuTorious       | W   | 0.214      | 0.303        | 0.007 (0.000)    | 0.193 (0.012)    | 1 (0.214) |     4.75 | Burglar, DYLAN, Jolts, Panic, Sunk |
|            5 |     5069 | 2026-07-12 | SportsBetExpert | L   | 0.213      | -            | -                | -                | -         |    -0.51 | Burglar, DYLAN, Jolts, Panic, Sunk |
|            4 |     5080 | 2026-07-12 | Celestial       | W   | 0.212      | 0.303        | 0.000 (0.000)    | 0.000 (0.000)    | 1 (0.212) |     1.52 | Burglar, DYLAN, Jolts, Panic, Sunk |
|            3 |     5276 | 2026-06-29 | regain          | L   | 0.128      | -            | -                | -                | -         |    -1.41 | Burglar, DYLAN, Jolts, Panic, Sunk |
|            2 |     5425 | 2026-06-20 | Club 333        | L   | 0.068      | -            | -                | -                | -         |    -1.05 | Burglar, DYLAN, Jolts, Panic, Sunk |
|            1 |     5443 | 2026-06-19 | DETONATE        | W   | 0.061      | 0.398        | 0.004 (0.000)    | 0.201 (0.005)    | 0 (0.000) |     1.14 | Burglar, DYLAN, Jolts, Panic, Sunk |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($256.63)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-07-12 |      0.214 | $500.00        | $106.93         |
| 2026-06-21 |      0.075 | $2,000.00      | $149.69         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
