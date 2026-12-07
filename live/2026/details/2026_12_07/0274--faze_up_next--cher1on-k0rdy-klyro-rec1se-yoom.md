### Roster Details<br />
Team Name: FaZe Up Next<br />
Roster: Cher1on, k0rdy, klyrO, rec1se, yoom<br />
Global Rank: [274](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [182]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  588.5<br />
<br />
Final Rank Value (588.5) = Starting Rank Value (572.7) + Head To Head Adjustments (15.8)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.210[<sup>2</sup>](#table1)
- Opponent Network: 0.020[<sup>2</sup>](#table1)
- LAN Wins: 0.141[<sup>2</sup>](#table1)

The average of these factors is 0.093<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 572.7
- 400 + ( ( 0.093 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 572.7


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                              |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            6 |     2393 | 2026-09-25 | MOUZ NXT | L   | 0.711      | -            | -                | -                | -         |    -4.47 | Cher1on, k0rdy, klyrO, rec1se, yoom |
|            5 |     2404 | 2026-09-25 | GenOne   | L   | 0.710      | -            | -                | -                | -         |    -1.25 | Cher1on, k0rdy, klyrO, rec1se, yoom |
|            4 |     2412 | 2026-09-25 | MOUZ NXT | W   | 0.710      | 0.406        | 0.006 (0.002)    | 0.692 (0.200)    | 1 (0.710) |    18.24 | Cher1on, k0rdy, klyrO, rec1se, yoom |
|            3 |     2775 | 2026-09-17 | NT       | L   | 0.660      | -            | -                | -                | -         |    -1.22 | Cher1on, k0rdy, klyrO, rec1se, yoom |
|            2 |     2812 | 2026-09-17 | 7o7      | W   | 0.657      | 0.362        | 0.000 (0.000)    | 0.000 (0.000)    | 1 (0.657) |     5.64 | Cher1on, k0rdy, klyrO, rec1se, yoom |
|            1 |     2819 | 2026-09-17 | NT       | L   | 0.657      | -            | -                | -                | -         |    -1.14 | Cher1on, k0rdy, klyrO, rec1se, yoom |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
