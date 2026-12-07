### Roster Details<br />
Team Name: BOJONG<br />
Roster: ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe<br />
Global Rank: [245](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [170]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  632.7<br />
<br />
Final Rank Value (632.7) = Starting Rank Value (645.1) + Head To Head Adjustments (-12.5)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.283[<sup>1</sup>](#table2)
- Bounty Collected: 0.228[<sup>2</sup>](#table1)
- Opponent Network: 0.015[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.132<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 645.1
- 400 + ( ( 0.132 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 645.1


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent         | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                   |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           15 |      113 | 2026-11-29 | Prestige         | L   | 1.000      | -            | -                | -                | -         |    -6.57 | ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe |
|           14 |      118 | 2026-11-29 | HAVU             | W   | 1.000      | 0.307        | 0.011 (0.003)    | 0.407 (0.125)    | 0 (0.000) |    26.28 | ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe |
|           13 |      141 | 2026-11-28 | SINQU            | W   | 1.000      | 0.307        | 0.003 (0.001)    | 0.097 (0.030)    | 0 (0.000) |    17.55 | ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe |
|           12 |      169 | 2026-11-27 | HAVU             | L   | 1.000      | -            | -                | -                | -         |    -3.96 | ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe |
|           11 |     1458 | 2026-10-15 | WBT              | L   | 0.845      | -            | -                | -                | -         |    -1.08 | ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe |
|           10 |     1464 | 2026-10-15 | Spectre          | L   | 0.845      | -            | -                | -                | -         |    -3.88 | ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe |
|            9 |     1474 | 2026-10-15 | ex-ENCE          | L   | 0.844      | -            | -                | -                | -         |    -2.75 | ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe |
|            8 |     2979 | 2026-09-12 | The Golden Horde | L   | 0.626      | -            | -                | -                | -         |    -9.23 | ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe |
|            7 |     3028 | 2026-09-11 | MADMAN           | W   | 0.620      | 0.278        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     4.51 | ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe |
|            6 |     3087 | 2026-09-10 | TitanFlow        | L   | 0.613      | -            | -                | -                | -         |    -8.10 | ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe |
|            5 |     3157 | 2026-09-09 | LFO 7            | L   | 0.605      | -            | -                | -                | -         |   -10.15 | ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe |
|            4 |     3329 | 2026-09-05 | Fire Flux        | L   | 0.579      | -            | -                | -                | -         |    -4.92 | ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe |
|            3 |     4583 | 2026-07-30 | SINQU            | L   | 0.332      | -            | -                | -                | -         |    -3.91 | ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe |
|            2 |     4594 | 2026-07-30 | KUUSAMO          | L   | 0.331      | -            | -                | -                | -         |    -5.35 | ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe |
|            1 |     4598 | 2026-07-30 | ex-ENCE          | L   | 0.330      | -            | -                | -                | -         |    -0.92 | ArtwOo, BlNGB0NG, jkzin, stunt, Villeboe |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($1,373.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-29 |      1.000 | $1,373.00      | $1,373.00       |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
