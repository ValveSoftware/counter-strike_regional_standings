### Roster Details<br />
Team Name: MTX<br />
Roster: EgorMercedes, frakenzor, md262, sen1ar, yab0ku<br />
Global Rank: [295](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [195]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  552.8<br />
<br />
Final Rank Value (552.8) = Starting Rank Value (538.6) + Head To Head Adjustments (14.2)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.210[<sup>2</sup>](#table1)
- Opponent Network: 0.009[<sup>2</sup>](#table1)
- LAN Wins: 0.078[<sup>2</sup>](#table1)

The average of these factors is 0.074<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 538.6
- 400 + ( ( 0.074 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 538.6


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent      | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                         |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            5 |     1977 | 2026-10-02 | Johnny Speeds | W   | 0.759      | 0.371        | 0.006 (0.002)    | 0.328 (0.092)    | 1 (0.759) |    21.84 | EgorMercedes, frakenzor, md262, sen1ar, yab0ku |
|            4 |     1990 | 2026-10-02 | EAC           | L   | 0.759      | -            | -                | -                | -         |    -4.91 | EgorMercedes, frakenzor, md262, sen1ar, yab0ku |
|            3 |     2000 | 2026-10-02 | 9INE          | L   | 0.758      | -            | -                | -                | -         |    -1.97 | EgorMercedes, frakenzor, md262, sen1ar, yab0ku |
|            2 |     2018 | 2026-10-02 | JiJieHao      | L   | 0.758      | -            | -                | -                | -         |    -0.27 | EgorMercedes, frakenzor, md262, sen1ar, yab0ku |
|            1 |     2028 | 2026-10-02 | FOKUS         | L   | 0.758      | -            | -                | -                | -         |    -0.54 | EgorMercedes, frakenzor, md262, sen1ar, yab0ku |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
