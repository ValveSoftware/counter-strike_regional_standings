### Roster Details<br />
Team Name: Washed<br />
Roster: ANSG1, kiR, kroK, Lucky, suma<br />
Global Rank: [281](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [185]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  576.3<br />
<br />
Final Rank Value (576.3) = Starting Rank Value (575.3) + Head To Head Adjustments (1.1)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.221[<sup>1</sup>](#table2)
- Bounty Collected: 0.149[<sup>2</sup>](#table1)
- Opponent Network: 0.000[<sup>2</sup>](#table1)
- LAN Wins: 0.007[<sup>2</sup>](#table1)

The average of these factors is 0.094<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 575.3
- 400 + ( ( 0.094 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 575.3


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent         | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                        |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            5 |     5544 | 2026-06-13 | MASONIC          | W   | 0.020      | 0.357        | 0.003 (0.000)    | 0.220 (0.002)    | 1 (0.020) |     0.40 | ANSG1, kiR, kroK, Lucky, suma |
|            4 |     5565 | 2026-06-13 | MASQ             | W   | 0.018      | 0.357        | 0.000 (0.000)    | 0.001 (0.000)    | 1 (0.018) |     0.27 | ANSG1, kiR, kroK, Lucky, suma |
|            3 |     5581 | 2026-06-13 | ex-Sashi Academy | W   | 0.017      | 0.357        | 0.000 (0.000)    | 0.054 (0.000)    | 1 (0.017) |     0.28 | ANSG1, kiR, kroK, Lucky, suma |
|            2 |     5595 | 2026-06-12 | STATE            | L   | 0.013      | -            | -                | -                | -         |    -0.03 | ANSG1, kiR, kroK, Lucky, suma |
|            1 |     5605 | 2026-06-12 | Invicta          | W   | 0.012      | 0.357        | 0.000 (0.000)    | 0.000 (0.000)    | 1 (0.012) |     0.14 | ANSG1, kiR, kroK, Lucky, suma |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($138.90)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-06-13 |      0.020 | $7,097.00      | $138.90         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
