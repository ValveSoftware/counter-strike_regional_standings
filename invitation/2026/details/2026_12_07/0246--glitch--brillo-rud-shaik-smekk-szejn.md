### Roster Details<br />
Team Name: Glitch<br />
Roster: Brillo, rud, shaiK, smekk, szejn<br />
Global Rank: [246](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [171]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  631.7<br />
<br />
Final Rank Value (631.7) = Starting Rank Value (594.4) + Head To Head Adjustments (37.3)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.245[<sup>2</sup>](#table1)
- Opponent Network: 0.016[<sup>2</sup>](#table1)
- LAN Wins: 0.156[<sup>2</sup>](#table1)

The average of these factors is 0.104<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 594.4
- 400 + ( ( 0.104 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 594.4


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent      | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                           |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            5 |     1978 | 2026-10-02 | BASEMENT BOYS | L   | 0.759      | -            | -                | -                | -         |    -2.23 | Brillo, rud, shaiK, smekk, szejn |
|            4 |     1985 | 2026-10-02 | Prestige      | W   | 0.759      | 0.371        | 0.006 (0.002)    | 0.268 (0.075)    | 1 (0.759) |    19.13 | Brillo, rud, shaiK, smekk, szejn |
|            3 |     2003 | 2026-10-02 | Sashi         | W   | 0.758      | 0.371        | 0.024 (0.007)    | 0.307 (0.086)    | 1 (0.758) |    21.71 | Brillo, rud, shaiK, smekk, szejn |
|            2 |     2021 | 2026-10-02 | Voca          | L   | 0.758      | -            | -                | -                | -         |    -0.84 | Brillo, rud, shaiK, smekk, szejn |
|            1 |     2036 | 2026-10-02 | BC.Game       | L   | 0.758      | -            | -                | -                | -         |    -0.51 | Brillo, rud, shaiK, smekk, szejn |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
