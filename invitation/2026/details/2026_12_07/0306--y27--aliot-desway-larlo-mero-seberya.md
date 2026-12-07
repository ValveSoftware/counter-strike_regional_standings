### Roster Details<br />
Team Name: Y27<br />
Roster: Aliot, desway, larlo, mero, seberya<br />
Global Rank: [306](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [201]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  540.1<br />
<br />
Final Rank Value (540.1) = Starting Rank Value (543.1) + Head To Head Adjustments (-3.1)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.234[<sup>2</sup>](#table1)
- Opponent Network: 0.007[<sup>2</sup>](#table1)
- LAN Wins: 0.066[<sup>2</sup>](#table1)

The average of these factors is 0.077<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 543.1
- 400 + ( ( 0.077 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 543.1


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent      | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                              |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            5 |     1402 | 2026-10-16 | Xcity         | L   | 0.853      | -            | -                | -                | -         |   -13.29 | Aliot, desway, larlo, mero, seberya |
|            4 |     1413 | 2026-10-16 | Young TigeRES | L   | 0.852      | -            | -                | -                | -         |    -6.46 | Aliot, desway, larlo, mero, seberya |
|            3 |     2888 | 2026-09-14 | WW            | L   | 0.641      | -            | -                | -                | -         |    -1.74 | Aliot, desway, larlo, mero, seberya |
|            2 |     2891 | 2026-09-14 | Nemiga        | L   | 0.640      | -            | -                | -                | -         |    -0.06 | Aliot, desway, larlo, mero, seberya |
|            1 |     2898 | 2026-09-14 | WW            | W   | 0.639      | 0.417        | 0.020 (0.005)    | 0.269 (0.072)    | 1 (0.639) |    18.46 | Aliot, desway, larlo, mero, seberya |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
