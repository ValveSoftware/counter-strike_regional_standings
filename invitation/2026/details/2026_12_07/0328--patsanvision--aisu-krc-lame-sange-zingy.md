### Roster Details<br />
Team Name: PATSANVISION<br />
Roster: Aisu, krc, LAME, Sange, ZinGY<br />
Global Rank: [328](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [214]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  501.9<br />
<br />
Final Rank Value (501.9) = Starting Rank Value (488.7) + Head To Head Adjustments (13.2)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.188[<sup>2</sup>](#table1)
- Opponent Network: 0.002[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.048<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 488.7
- 400 + ( ( 0.048 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 488.7


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent    | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                        |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            5 |     2743 | 2026-09-18 | LFO 9       | L   | 0.665      | -            | -                | -                | -         |    -9.55 | Aisu, krc, LAME, Sange, ZinGY |
|            4 |     2801 | 2026-09-17 | WXM         | W   | 0.658      | 0.270        | 0.002 (0.000)    | 0.023 (0.004)    | 0 (0.000) |    10.85 | Aisu, krc, LAME, Sange, ZinGY |
|            3 |     2844 | 2026-09-16 | XDM         | W   | 0.651      | 0.270        | 0.001 (0.000)    | 0.068 (0.012)    | 0 (0.000) |    13.83 | Aisu, krc, LAME, Sange, ZinGY |
|            2 |     2880 | 2026-09-15 | bLight blue | W   | 0.643      | 0.270        | 0.000 (0.000)    | 0.026 (0.004)    | 0 (0.000) |     9.92 | Aisu, krc, LAME, Sange, ZinGY |
|            1 |     3064 | 2026-09-11 | PRISONBREAK | L   | 0.616      | -            | -                | -                | -         |   -11.86 | Aisu, krc, LAME, Sange, ZinGY |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
