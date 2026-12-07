### Roster Details<br />
Team Name: Honvéd<br />
Roster: esor, excien, fleav, marTineZ, noleN<br />
Global Rank: [305](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [200]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  541.2<br />
<br />
Final Rank Value (541.2) = Starting Rank Value (515.3) + Head To Head Adjustments (25.9)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.210[<sup>2</sup>](#table1)
- Opponent Network: 0.037[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.062<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 515.3
- 400 + ( ( 0.062 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 515.3


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent         | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           10 |      948 | 2026-10-29 | benched gods     | W   | 0.938      | 0.344        | 0.000 (0.000)    | 0.559 (0.181)    | 0 (0.000) |    22.05 | esor, excien, marTineZ, noleN, texmy  |
|            9 |     1300 | 2026-10-19 | Bebop            | L   | 0.871      | -            | -                | -                | -         |    -9.79 | esor, excien, marTineZ, noleN, texmy  |
|            8 |     2698 | 2026-09-19 | Bushido Wildcats | L   | 0.671      | -            | -                | -                | -         |    -2.04 | esor, excien, fleav, iBALLY, noleN    |
|            7 |     2791 | 2026-09-17 | ex-ENCE          | L   | 0.659      | -            | -                | -                | -         |    -1.33 | esor, excien, fleav, iBALLY, noleN    |
|            6 |     2836 | 2026-09-16 | ex-ENCE          | L   | 0.653      | -            | -                | -                | -         |    -1.34 | esor, iBALLY, marTineZ, noleN, sl3nd  |
|            5 |     2839 | 2026-09-16 | Lunacy           | L   | 0.652      | -            | -                | -                | -         |    -3.04 | esor, excien, fleav, iBALLY, marTineZ |
|            4 |     2941 | 2026-09-13 | PCIFIC           | L   | 0.631      | -            | -                | -                | -         |    -1.79 | esor, fleav, iBALLY, marTineZ, noleN  |
|            3 |     2955 | 2026-09-13 | G2 Ares          | W   | 0.630      | 0.371        | 0.007 (0.002)    | 0.743 (0.174)    | 0 (0.000) |    18.41 | esor, fleav, iBALLY, marTineZ, noleN  |
|            2 |     4705 | 2026-07-26 | Privateer        | W   | 0.306      | 0.344        | 0.001 (0.000)    | 0.194 (0.020)    | 0 (0.000) |     7.14 | esor, fleav, iBALLY, marTineZ, noleN  |
|            1 |     4731 | 2026-07-25 | Vexar            | L   | 0.300      | -            | -                | -                | -         |    -2.40 | esor, fleav, iBALLY, marTineZ, noleN  |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
