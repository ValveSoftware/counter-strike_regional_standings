### Roster Details<br />
Team Name: Wingman<br />
Roster: la3euka, Minor, MoWeL, xnkka, Z1W0W<br />
Global Rank: [339](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [218]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  480.6<br />
<br />
Final Rank Value (480.6) = Starting Rank Value (476.4) + Head To Head Adjustments (4.2)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.139[<sup>2</sup>](#table1)
- Opponent Network: 0.001[<sup>2</sup>](#table1)
- LAN Wins: 0.025[<sup>2</sup>](#table1)

The average of these factors is 0.041<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 476.4
- 400 + ( ( 0.041 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 476.4


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent   | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                              |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            5 |     4951 | 2026-07-17 | QUAZAR     | L   | 0.247      | -            | -                | -                | -         |    -0.32 | la3euka, Minor, MoWeL, xnkka, Z1W0W |
|            4 |     4968 | 2026-07-17 | PRIVATE    | L   | 0.245      | -            | -                | -                | -         |    -0.07 | la3euka, Minor, MoWeL, xnkka, Z1W0W |
|            3 |     4982 | 2026-07-17 | NEW VISION | W   | 0.243      | 0.303        | 0.000 (0.000)    | 0.079 (0.006)    | 1 (0.243) |     4.43 | la3euka, Minor, MoWeL, xnkka, Z1W0W |
|            2 |     5493 | 2026-06-15 | Lilmix     | L   | 0.033      | -            | -                | -                | -         |    -0.14 | la3euka, Minor, MoWeL, xnkka, Z1W0W |
|            1 |     5611 | 2026-06-12 | XI         | W   | 0.011      | 0.143        | 0.004 (0.000)    | 0.067 (0.000)    | 0 (0.000) |     0.27 | la3euka, Minor, MoWeL, xnkka, Z1W0W |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
