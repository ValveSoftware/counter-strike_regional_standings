### Roster Details<br />
Team Name: PAQT<br />
Roster: AykeN, raiNyyy, stratefly, TIKI1769, wEAVER<br />
Global Rank: [159](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [115]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  799.5<br />
<br />
Final Rank Value (799.5) = Starting Rank Value (796.2) + Head To Head Adjustments (3.3)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.306[<sup>1</sup>](#table2)
- Bounty Collected: 0.227[<sup>2</sup>](#table1)
- Opponent Network: 0.008[<sup>2</sup>](#table1)
- LAN Wins: 0.310[<sup>2</sup>](#table1)

The average of these factors is 0.213<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 796.2
- 400 + ( ( 0.213 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 796.2


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent    | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                      |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            7 |      417 | 2026-11-15 | Revenge     | W   | 1.000      | 0.299        | 0.001 (0.000)    | 0.035 (0.010)    | 1 (1.000) |     8.86 | AykeN, raiNyyy, s4rsen, stratefly, wEAVER   |
|            6 |      426 | 2026-11-15 | DNK         | L   | 1.000      | -            | -                | -                | -         |   -19.64 | AykeN, raiNyyy, s4rsen, stratefly, wEAVER   |
|            5 |     2134 | 2026-09-30 | Rune Eaters | L   | 0.743      | -            | -                | -                | -         |    -9.36 | AykeN, raiNyyy, stratefly, TIKI1769, wEAVER |
|            4 |     2177 | 2026-09-29 | VISION      | W   | 0.737      | 0.371        | 0.002 (0.001)    | 0.027 (0.007)    | 1 (0.737) |     7.92 | AykeN, raiNyyy, stratefly, TIKI1769, wEAVER |
|            3 |     2183 | 2026-09-29 | DEPO        | W   | 0.736      | 0.371        | 0.010 (0.003)    | 0.214 (0.058)    | 1 (0.736) |    15.66 | AykeN, raiNyyy, stratefly, TIKI1769, wEAVER |
|            2 |     3617 | 2026-08-30 | Game Point  | W   | 0.538      | 0.301        | 0.001 (0.000)    | 0.000 (0.000)    | 1 (0.538) |     2.92 | kumao, raiNyyy, stratefly, TIKI1769, wEAVER |
|            1 |     3627 | 2026-08-30 | Omega       | L   | 0.536      | -            | -                | -                | -         |    -3.09 | kumao, raiNyyy, stratefly, TIKI1769, wEAVER |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($2,570.10)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.01) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-15 |      1.000 | $674.00        | $674.00         |
| 2026-09-30 |      0.745 | $2,000.00      | $1,489.47       |
| 2026-08-30 |      0.538 | $756.00        | $406.63         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
