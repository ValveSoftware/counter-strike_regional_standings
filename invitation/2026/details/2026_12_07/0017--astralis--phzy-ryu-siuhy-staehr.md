### Roster Details<br />
Team Name: Astralis<br />
Roster: phzy, ryu, siuhy, Staehr<br />
Global Rank: [17](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [14]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  1553.6<br />
<br />
Final Rank Value (1553.6) = Starting Rank Value (1489.1) + Head To Head Adjustments (64.4)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.580[<sup>1</sup>](#table2)
- Bounty Collected: 0.564[<sup>2</sup>](#table1)
- Opponent Network: 0.282[<sup>2</sup>](#table1)
- LAN Wins: 0.913[<sup>2</sup>](#table1)

The average of these factors is 0.585<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1489.1
- 400 + ( ( 0.585 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1489.1


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent          | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                             |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           35 |      104 | 2026-11-30 | The MongolZ       | W   | 1.000      | 0.477        | 0.673 (0.321)    | 0.442 (0.211)    | 1 (1.000) |    23.79 | Anlelele, phzy, ryu, siuhy, Staehr |
|           34 |      124 | 2026-11-29 | FUT               | L   | 1.000      | -            | -                | -                | -         |    -9.92 | Anlelele, phzy, ryu, siuhy, Staehr |
|           33 |      146 | 2026-11-28 | Natus Vincere     | W   | 1.000      | 0.477        | 0.578 (0.276)    | -                | 1 (1.000) |    25.30 | Anlelele, phzy, ryu, siuhy, Staehr |
|           32 |      161 | 2026-11-27 | Imperial          | W   | 1.000      | 0.477        | -                | 0.635 (0.303)    | 1 (1.000) |    10.28 | Anlelele, phzy, ryu, siuhy, Staehr |
|           31 |      922 | 2026-10-29 | Eternal Fire      | L   | 0.940      | -            | -                | -                | -         |   -17.55 | jabbi, phzy, ryu, siuhy, Staehr    |
|           30 |      939 | 2026-10-29 | Inner Circle      | W   | 0.939      | -            | -                | -                | 1 (0.939) |     7.98 | jabbi, phzy, ryu, siuhy, Staehr    |
|           29 |      972 | 2026-10-28 | magic             | W   | 0.931      | 0.500        | 0.173 (0.081)    | 0.647 (0.301)    | 1 (0.931) |     6.42 | jabbi, phzy, ryu, siuhy, Staehr    |
|           28 |      985 | 2026-10-27 | fnatic            | L   | 0.926      | -            | -                | -                | -         |   -18.52 | cmtry, phzy, ryu, siuhy, Staehr    |
|           27 |     1412 | 2026-10-16 | MIBR              | L   | 0.852      | -            | -                | -                | -         |   -14.48 | cmtry, phzy, ryu, siuhy, Staehr    |
|           26 |     1513 | 2026-10-14 | HOTU              | W   | 0.838      | 0.477        | 0.210 (0.084)    | 0.689 (0.276)    | 1 (0.838) |     8.79 | cmtry, phzy, ryu, siuhy, Staehr    |
|           25 |     1521 | 2026-10-14 | Sashi             | W   | 0.837      | -            | -                | -                | 1 (0.837) |     1.13 | cmtry, phzy, ryu, siuhy, Staehr    |
|           24 |     1886 | 2026-10-04 | Nemiga            | W   | 0.773      | 0.500        | 0.499 (0.193)    | 0.970 (0.375)    | 1 (0.773) |    14.70 | HooXi, jabbi, phzy, ryu, Staehr    |
|           23 |     1901 | 2026-10-04 | Luminosity        | W   | 0.772      | -            | -                | -                | 1 (0.772) |     8.99 | HooXi, jabbi, phzy, ryu, Staehr    |
|           22 |     1922 | 2026-10-03 | fnatic            | W   | 0.766      | 0.500        | -                | 0.737 (0.282)    | 1 (0.766) |     8.79 | HooXi, jabbi, phzy, ryu, Staehr    |
|           21 |     1942 | 2026-10-03 | BIG               | W   | 0.764      | 0.500        | 0.175 (0.067)    | -                | -         |    11.96 | HooXi, jabbi, phzy, ryu, Staehr    |
|           20 |     2002 | 2026-10-02 | FaZe              | W   | 0.758      | 0.500        | 0.193 (0.073)    | -                | -         |    10.67 | HooXi, jabbi, phzy, ryu, Staehr    |
|           19 |     2062 | 2026-10-01 | Alliance          | L   | 0.753      | -            | -                | -                | -         |   -17.48 | HooXi, jabbi, phzy, ryu, Staehr    |
|           18 |     2313 | 2026-09-26 | 100 Thieves       | L   | 0.718      | -            | -                | -                | -         |   -12.17 | HooXi, jabbi, phzy, ryu, Staehr    |
|           17 |     2376 | 2026-09-25 | Betclic           | W   | 0.712      | -            | -                | -                | -         |     4.31 | HooXi, jabbi, phzy, ryu, Staehr    |
|           16 |     2633 | 2026-09-21 | FOKUS             | W   | 0.685      | 0.450        | -                | 0.786 (0.242)    | -         |     3.53 | HooXi, jabbi, phzy, ryu, Staehr    |
|           15 |     2638 | 2026-09-21 | Sangal            | W   | 0.684      | 0.450        | -                | 0.855 (0.263)    | -         |     6.29 | HooXi, jabbi, phzy, ryu, Staehr    |
|           14 |     3124 | 2026-09-10 | 5star             | L   | 0.610      | -            | -                | -                | -         |   -16.75 | HooXi, jabbi, phzy, ryu, Staehr    |
|           13 |     3168 | 2026-09-09 | BETBOOM           | L   | 0.605      | -            | -                | -                | -         |    -2.07 | HooXi, jabbi, phzy, ryu, Staehr    |
|           12 |     3203 | 2026-09-08 | G2                | W   | 0.599      | 1.000        | 0.632 (0.378)    | 0.372 (0.223)    | -         |    13.76 | HooXi, jabbi, phzy, ryu, Staehr    |
|           11 |     4003 | 2026-08-19 | G2                | L   | 0.465      | -            | -                | -                | -         |    -4.30 | HooXi, jabbi, phzy, ryu, Staehr    |
|           10 |     4074 | 2026-08-16 | Ninjas in Pyjamas | W   | 0.446      | 1.000        | 0.227 (0.101)    | 0.762 (0.340)    | -         |     7.53 | HooXi, jabbi, phzy, ryu, Staehr    |
|            9 |     4175 | 2026-08-13 | Falcons           | L   | 0.426      | -            | -                | -                | -         |    -2.44 | HooXi, jabbi, phzy, ryu, Staehr    |
|            8 |     4198 | 2026-08-12 | MIBR              | W   | 0.419      | 1.000        | 0.284 (0.119)    | -                | -         |     6.82 | HooXi, jabbi, phzy, ryu, Staehr    |
|            7 |     4511 | 2026-08-01 | MOUZ              | L   | 0.346      | -            | -                | -                | -         |    -0.66 | HooXi, jabbi, phzy, ryu, Staehr    |
|            6 |     4539 | 2026-07-31 | paiN              | W   | 0.340      | -            | -                | -                | -         |     2.31 | HooXi, jabbi, phzy, ryu, Staehr    |
|            5 |     4739 | 2026-07-25 | HOTU              | W   | 0.299      | -            | -                | -                | -         |     3.92 | HooXi, jabbi, phzy, ryu, Staehr    |
|            4 |     4781 | 2026-07-24 | HEROIC            | L   | 0.293      | -            | -                | -                | -         |    -4.85 | HooXi, jabbi, phzy, ryu, Staehr    |
|            3 |     4847 | 2026-07-22 | HOTU              | L   | 0.278      | -            | -                | -                | -         |    -5.33 | HooXi, jabbi, phzy, ryu, Staehr    |
|            2 |     4857 | 2026-07-21 | FOKUS             | W   | 0.273      | -            | -                | -                | -         |     1.32 | HooXi, jabbi, phzy, ryu, Staehr    |
|            1 |     4866 | 2026-07-21 | Nemesis           | W   | 0.272      | -            | -                | -                | -         |     2.35 | HooXi, jabbi, phzy, ryu, Staehr    |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($89,529.02)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.19) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-10-30 |      0.947 | $11,000.00     | $10,411.74      |
| 2026-10-17 |      0.860 | $4,000.00      | $3,439.02       |
| 2026-10-04 |      0.773 | $25,000.00     | $19,326.58      |
| 2026-09-26 |      0.720 | $6,000.00      | $4,318.94       |
| 2026-09-13 |      0.631 | $20,000.00     | $12,618.19      |
| 2026-08-23 |      0.492 | $35,000.00     | $17,224.28      |
| 2026-08-02 |      0.352 | $63,125.00     | $22,190.28      |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
