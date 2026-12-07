### Roster Details<br />
Team Name: Xcity<br />
Roster: ATLAS, gag, mda, qu1ck, tuzon<br />
Global Rank: [291](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [192]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  557.6<br />
<br />
Final Rank Value (557.6) = Starting Rank Value (537.8) + Head To Head Adjustments (19.8)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.203[<sup>2</sup>](#table1)
- Opponent Network: 0.005[<sup>2</sup>](#table1)
- LAN Wins: 0.088[<sup>2</sup>](#table1)

The average of these factors is 0.074<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 537.8
- 400 + ( ( 0.074 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 537.8


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent      | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                        |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            7 |     1397 | 2026-10-16 | QUAZAR        | L   | 0.854      | -            | -                | -                | -         |    -1.69 | ATLAS, gag, mda, qu1ck, tuzon |
|            6 |     1402 | 2026-10-16 | Y27           | W   | 0.853      | 0.303        | 0.000 (0.000)    | 0.023 (0.006)    | 1 (0.853) |    13.29 | ATLAS, gag, mda, qu1ck, tuzon |
|            5 |     1421 | 2026-10-16 | Black Phoenix | L   | 0.852      | -            | -                | -                | -         |    -0.57 | ATLAS, gag, mda, qu1ck, tuzon |
|            4 |     3663 | 2026-08-29 | LUNTIKI       | L   | 0.532      | -            | -                | -                | -         |    -0.38 | ATLAS, gag, mda, qu1ck, tuzon |
|            3 |     3746 | 2026-08-27 | Color         | L   | 0.519      | -            | -                | -                | -         |    -1.78 | ATLAS, gag, mda, qu1ck, tuzon |
|            2 |     3881 | 2026-08-24 | Nemesis       | L   | 0.499      | -            | -                | -                | -         |    -0.22 | ATLAS, gag, mda, qu1ck, tuzon |
|            1 |     3921 | 2026-08-23 | Walczaki      | W   | 0.490      | 0.490        | 0.005 (0.001)    | 0.175 (0.042)    | 0 (0.000) |    11.15 | ATLAS, gag, mda, qu1ck, tuzon |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
