### Roster Details<br />
Team Name: Raccoons<br />
Roster: CYPHER, Ex3rcice, hades, nexa, yxngstxr<br />
Global Rank: [285](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [187]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  566.0<br />
<br />
Final Rank Value (566.0) = Starting Rank Value (540.8) + Head To Head Adjustments (25.2)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.270[<sup>2</sup>](#table1)
- Opponent Network: 0.032[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.076<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 540.8
- 400 + ( ( 0.076 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 540.8


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent         | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                  |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            9 |     3582 | 2026-08-30 | Eternal Fire     | L   | 0.539      | -            | -                | -                | -         |    -0.13 | CYPHER, dycha, Ex3rcice, hades, nexa    |
|            8 |     3616 | 2026-08-30 | BARCA            | L   | 0.538      | -            | -                | -                | -         |    -0.84 | CYPHER, dycha, Ex3rcice, hades, nexa    |
|            7 |     3856 | 2026-08-25 | Mai Tai          | L   | 0.505      | -            | -                | -                | -         |    -8.62 | CYPHER, Ex3rcice, hades, nexa, yxngstxr |
|            6 |     3918 | 2026-08-23 | Vexar            | L   | 0.490      | -            | -                | -                | -         |    -4.88 | CYPHER, Ex3rcice, hades, nexa, yxngstxr |
|            5 |     3991 | 2026-08-20 | Bushido Wildcats | L   | 0.471      | -            | -                | -                | -         |    -1.63 | CYPHER, Ex3rcice, hades, nexa, yxngstxr |
|            4 |     4016 | 2026-08-19 | Black Phoenix    | W   | 0.464      | 0.371        | 0.089 (0.015)    | 1.000 (0.172)    | 0 (0.000) |    14.47 | CYPHER, Ex3rcice, hades, nexa, yxngstxr |
|            3 |     4057 | 2026-08-17 | Fire Flux        | W   | 0.452      | 0.333        | 0.030 (0.004)    | 0.609 (0.092)    | 0 (0.000) |    11.36 | CYPHER, Ex3rcice, hades, nexa, yxngstxr |
|            2 |     4178 | 2026-08-13 | ROUNDS           | W   | 0.425      | 0.333        | 0.000 (0.000)    | 0.071 (0.010)    | 0 (0.000) |     6.00 | CYPHER, Ex3rcice, hades, nexa, yxngstxr |
|            1 |     4199 | 2026-08-12 | Vexar            | W   | 0.419      | 0.333        | 0.001 (0.000)    | 0.336 (0.047)    | 0 (0.000) |     9.43 | CYPHER, Ex3rcice, hades, nexa, yxngstxr |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
