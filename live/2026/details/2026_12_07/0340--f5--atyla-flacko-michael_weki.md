### Roster Details<br />
Team Name: F5<br />
Roster: atyla, flacko, Michael Weki<br />
Global Rank: [340](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [81]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  477.7<br />
<br />
Final Rank Value (477.7) = Starting Rank Value (459.1) + Head To Head Adjustments (18.6)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.126[<sup>2</sup>](#table1)
- Opponent Network: 0.001[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.032<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 459.1
- 400 + ( ( 0.032 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 459.1


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent        | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                      |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            7 |     2347 | 2026-09-25 | Without a Roof  | L   | 0.714      | -            | -                | -                | -         |    -1.64 | atyla, colin, flacko, Michael Weki, SeRCEra |
|            6 |     2490 | 2026-09-23 | Fathom          | W   | 0.701      | 0.333        | 0.000 (0.000)    | 0.025 (0.006)    | 0 (0.000) |    11.03 | atyla, colin, flacko, Michael Weki, SeRCEra |
|            5 |     2644 | 2026-09-20 | Omen            | W   | 0.682      | 0.333        | 0.000 (0.000)    | 0.025 (0.006)    | 0 (0.000) |    11.81 | atyla, colin, flacko, Michael Weki, SeRCEra |
|            4 |     2764 | 2026-09-17 | Overtake Sector | L   | 0.662      | -            | -                | -                | -         |    -3.24 | atyla, colin, flacko, Michael Weki, SeRCEra |
|            3 |     5158 | 2026-07-07 | Overtake Sector | L   | 0.182      | -            | -                | -                | -         |    -1.08 | 1luke, atyla, bright, flacko, Michael Weki  |
|            2 |     5219 | 2026-07-02 | regain          | L   | 0.148      | -            | -                | -                | -         |    -0.84 | 1luke, atyla, bright, flacko, Michael Weki  |
|            1 |     5274 | 2026-06-29 | Festina Lente   | W   | 0.128      | 0.303        | 0.000 (0.000)    | 0.001 (0.000)    | 0 (0.000) |     2.54 | 1luke, atyla, bright, flacko, Michael Weki  |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
