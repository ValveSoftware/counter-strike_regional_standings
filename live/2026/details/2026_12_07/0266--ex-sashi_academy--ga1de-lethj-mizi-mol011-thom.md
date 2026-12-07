### Roster Details<br />
Team Name: ex-Sashi Academy<br />
Roster: GA1De, Lethj, Mizi, Mol011, Thom<br />
Global Rank: [266](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [181]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  608.7<br />
<br />
Final Rank Value (608.7) = Starting Rank Value (598.3) + Head To Head Adjustments (10.5)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.182[<sup>1</sup>](#table2)
- Bounty Collected: 0.215[<sup>2</sup>](#table1)
- Opponent Network: 0.027[<sup>2</sup>](#table1)
- LAN Wins: 0.001[<sup>2</sup>](#table1)

The average of these factors is 0.106<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 598.3
- 400 + ( ( 0.106 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 598.3


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent             | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                            |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           15 |     3137 | 2026-09-09 | Enjoy                | L   | 0.607      | -            | -                | -                | -         |    -3.00 | Lethj, Mizi, Mol011, noike, Thom  |
|           14 |     3196 | 2026-09-08 | mellren              | L   | 0.602      | -            | -                | -                | -         |    -3.63 | Lethj, Mizi, Mol011, noike, Thom  |
|           13 |     3990 | 2026-08-20 | Noir Verse           | L   | 0.471      | -            | -                | -                | -         |    -3.24 | Lethj, Mizi, Mol011, noike, Thom  |
|           12 |     4011 | 2026-08-19 | Misa                 | W   | 0.465      | 0.303        | 0.004 (0.001)    | 0.469 (0.066)    | 0 (0.000) |    10.03 | Damsi, Mizi, Mol011, noike, Thom  |
|           11 |     4064 | 2026-08-17 | Drama                | W   | 0.451      | 0.303        | 0.000 (0.000)    | 0.643 (0.088)    | 0 (0.000) |     8.24 | GA1De, Lethj, Mizi, Mol011, Thom  |
|           10 |     4076 | 2026-08-16 | Inner Circle Academy | L   | 0.446      | -            | -                | -                | -         |    -1.46 | GA1De, Lethj, Mizi, Mol011, Thom  |
|            9 |     4107 | 2026-08-15 | Noir Verse           | L   | 0.439      | -            | -                | -                | -         |    -2.72 | GA1De, Lethj, Mizi, Mol011, Thom  |
|            8 |     4115 | 2026-08-15 | SAW Youngsters       | L   | 0.439      | -            | -                | -                | -         |    -3.03 | GA1De, Lethj, Mizi, Mol011, Thom  |
|            7 |     4146 | 2026-08-14 | Inner Circle Academy | W   | 0.432      | 0.344        | 0.011 (0.002)    | 0.778 (0.116)    | 0 (0.000) |    12.24 | GA1De, Lethj, Mizi, Mol011, Thom  |
|            6 |     5211 | 2026-07-03 | eternal premium      | L   | 0.151      | -            | -                | -                | -         |    -3.26 | Damsi, ETYYY, Lethj, Mizi, Mol011 |
|            5 |     5288 | 2026-06-29 | Enjoy                | L   | 0.125      | -            | -                | -                | -         |    -0.57 | Damsi, ETYYY, Lethj, Mizi, Mol011 |
|            4 |     5347 | 2026-06-26 | eternal premium      | W   | 0.106      | 0.333        | 0.000 (0.000)    | 0.010 (0.000)    | 0 (0.000) |     1.05 | Damsi, Lethj, Mizi, Mol011, Thom  |
|            3 |     5581 | 2026-06-13 | Washed               | L   | 0.017      | -            | -                | -                | -         |    -0.28 | Bl4zE, Damsi, Mizi, Mol011, Thom  |
|            2 |     5599 | 2026-06-12 | Invicta              | W   | 0.013      | 0.357        | 0.000 (0.000)    | 0.000 (0.000)    | 1 (0.013) |     0.14 | Bl4zE, Damsi, Mizi, Mol011, Thom  |
|            1 |     5604 | 2026-06-12 | STATE                | L   | 0.012      | -            | -                | -                | -         |    -0.03 | Bl4zE, Damsi, Mizi, Mol011, Thom  |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($15.44)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-06-13 |      0.020 | $789.00        | $15.44          |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
