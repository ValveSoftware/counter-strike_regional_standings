### Roster Details<br />
Team Name: INFINITE<br />
Roster: Blytz, Dytor, kreaz, mhN1, sl3nd<br />
Global Rank: [222](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [156]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  677.2<br />
<br />
Final Rank Value (677.2) = Starting Rank Value (668.1) + Head To Head Adjustments (9.1)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.275[<sup>1</sup>](#table2)
- Bounty Collected: 0.260[<sup>2</sup>](#table1)
- Opponent Network: 0.012[<sup>2</sup>](#table1)
- LAN Wins: 0.029[<sup>2</sup>](#table1)

The average of these factors is 0.144<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 668.1
- 400 + ( ( 0.144 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 668.1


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
|           12 |     5352 | 2026-06-26 | Acend         | L   | 0.105      | -            | -                | -                | -         |    -0.51 | Blytz, Dytor, kreaz, mhN1, sl3nd |
|           11 |     5360 | 2026-06-25 | Betclic       | W   | 0.100      | 0.548        | 0.085 (0.005)    | 0.592 (0.032)    | 1 (0.100) |     3.01 | Blytz, Dytor, kreaz, mhN1, sl3nd |
|           10 |     5375 | 2026-06-25 | FOKUS         | W   | 0.097      | 0.548        | 0.075 (0.004)    | 0.786 (0.042)    | 1 (0.097) |     2.90 | Blytz, Dytor, kreaz, mhN1, sl3nd |
|            9 |     5403 | 2026-06-23 | K27           | W   | 0.085      | 0.548        | 0.074 (0.003)    | 0.616 (0.029)    | 1 (0.085) |     2.63 | Blytz, Dytor, kreaz, mhN1, sl3nd |
|            8 |     5407 | 2026-06-23 | Spectre       | L   | 0.084      | -            | -                | -                | -         |    -0.58 | Blytz, Dytor, kreaz, mhN1, sl3nd |
|            7 |     5423 | 2026-06-21 | INOX Division | W   | 0.070      | 0.371        | 0.039 (0.001)    | 0.561 (0.015)    | 0 (0.000) |     1.62 | Blytz, Dytor, kreaz, mhN1, sl3nd |
|            6 |     5439 | 2026-06-20 | Walczaki      | L   | 0.063      | -            | -                | -                | -         |    -0.93 | Blytz, Dytor, kreaz, mhN1, sl3nd |
|            5 |     5456 | 2026-06-19 | ex-RUBY       | L   | 0.058      | -            | -                | -                | -         |    -1.03 | Blytz, Dytor, kreaz, mhN1, sl3nd |
|            4 |     5464 | 2026-06-18 | Butterfly     | W   | 0.052      | 0.371        | 0.001 (0.000)    | 0.050 (0.001)    | 0 (0.000) |     0.77 | Blytz, Dytor, kreaz, mhN1, sl3nd |
|            3 |     5483 | 2026-06-16 | Nemesis       | L   | 0.039      | -            | -                | -                | -         |    -0.03 | Blytz, Dytor, kreaz, mhN1, sl3nd |
|            2 |     5496 | 2026-06-15 | ex-RUBY       | W   | 0.033      | 0.435        | 0.001 (0.000)    | 0.009 (0.000)    | 0 (0.000) |     0.45 | Blytz, Dytor, kreaz, mhN1, sl3nd |
|            1 |     5522 | 2026-06-14 | Virtus.pro    | W   | 0.025      | 0.371        | 0.105 (0.001)    | 0.644 (0.006)    | 0 (0.000) |     0.78 | Blytz, Dytor, kreaz, mhN1, sl3nd |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($1,077.29)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-06-28 |      0.120 | $6,250.00      | $752.19         |
| 2026-06-22 |      0.078 | $3,000.00      | $233.26         |
| 2026-06-17 |      0.046 | $2,000.00      | $91.84          |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
