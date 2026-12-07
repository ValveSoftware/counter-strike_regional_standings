### Roster Details<br />
Team Name: QUAZAR<br />
Roster: gehji, kaiori, Ne1XXX, newt, Porya<br />
Global Rank: [87](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [62]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  1033.8<br />
<br />
Final Rank Value (1033.8) = Starting Rank Value (1038.4) + Head To Head Adjustments (-4.7)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.342[<sup>1</sup>](#table2)
- Bounty Collected: 0.334[<sup>2</sup>](#table1)
- Opponent Network: 0.178[<sup>2</sup>](#table1)
- LAN Wins: 0.518[<sup>2</sup>](#table1)

The average of these factors is 0.343<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1038.4
- 400 + ( ( 0.343 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1038.4


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent         | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                             |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           43 |      115 | 2026-11-29 | Revise           | L   | 1.000      | -            | -                | -                | -         |   -26.63 | gehji, kaiori, Ne1XXX, newt, Porya |
|           42 |      152 | 2026-11-28 | KAMUI            | W   | 1.000      | -            | -                | -                | 0 (0.000) |     4.07 | gehji, kaiori, Ne1XXX, newt, Porya |
|           41 |      194 | 2026-11-26 | INFURITY         | W   | 1.000      | -            | -                | -                | 0 (0.000) |     4.16 | gehji, kaiori, Ne1XXX, newt, Porya |
|           40 |      568 | 2026-11-10 | PCIFIC           | L   | 1.000      | -            | -                | -                | -         |   -18.50 | gehji, kaiori, Ne1XXX, newt, Porya |
|           39 |     1356 | 2026-10-17 | Black Phoenix    | W   | 0.860      | 0.303        | 0.089 (0.023)    | 1.000 (0.260)    | 1 (0.860) |    19.33 | gehji, kaiori, Ne1XXX, newt, Porya |
|           38 |     1370 | 2026-10-17 | VP.Future        | W   | 0.858      | -            | -                | -                | 1 (0.858) |     3.99 | gehji, kaiori, Ne1XXX, newt, Porya |
|           37 |     1379 | 2026-10-17 | Young TigeRES    | W   | 0.858      | 0.303        | 0.013 (0.003)    | -                | 1 (0.858) |     4.68 | gehji, kaiori, Ne1XXX, newt, Porya |
|           36 |     1397 | 2026-10-16 | Xcity            | W   | 0.854      | -            | -                | -                | 1 (0.854) |     1.69 | gehji, kaiori, Ne1XXX, newt, Porya |
|           35 |     1427 | 2026-10-16 | VP.Future        | L   | 0.851      | -            | -                | -                | -         |   -23.14 | gehji, kaiori, Ne1XXX, newt, Porya |
|           34 |     1439 | 2026-10-16 | d06eg            | W   | 0.850      | -            | -                | -                | 1 (0.850) |     0.63 | gehji, kaiori, Ne1XXX, newt, Porya |
|           33 |     2278 | 2026-09-26 | SINNERS          | L   | 0.720      | -            | -                | -                | -         |    -3.75 | gehji, kaiori, Ne1XXX, newt, Porya |
|           32 |     2390 | 2026-09-25 | Butterfly        | L   | 0.711      | -            | -                | -                | -         |   -14.15 | gehji, kaiori, Ne1XXX, newt, Porya |
|           31 |     2548 | 2026-09-23 | Misa             | L   | 0.697      | -            | -                | -                | -         |   -18.29 | gehji, kaiori, Ne1XXX, newt, Porya |
|           30 |     2635 | 2026-09-21 | Black Phoenix    | W   | 0.685      | 0.396        | 0.089 (0.024)    | 1.000 (0.271)    | -         |    14.14 | gehji, kaiori, Ne1XXX, newt, Porya |
|           29 |     2658 | 2026-09-20 | G2 Ares          | W   | 0.679      | 0.384        | 0.007 (0.002)    | 0.743 (0.194)    | -         |     7.17 | gehji, kaiori, Ne1XXX, newt, Porya |
|           28 |     2702 | 2026-09-19 | Drama            | W   | 0.671      | 0.396        | -                | 0.643 (0.171)    | -         |     2.63 | gehji, kaiori, Ne1XXX, newt, Porya |
|           27 |     2741 | 2026-09-18 | NAVI Junior      | W   | 0.665      | 0.384        | 0.010 (0.003)    | 0.523 (0.134)    | -         |    10.53 | gehji, kaiori, Ne1XXX, newt, Porya |
|           26 |     2816 | 2026-09-17 | BRUTE            | L   | 0.657      | -            | -                | -                | -         |   -10.97 | gehji, kaiori, Ne1XXX, newt, Porya |
|           25 |     2841 | 2026-09-16 | ex-RUSTEC        | W   | 0.652      | 0.396        | 0.015 (0.004)    | 0.696 (0.180)    | -         |     5.67 | gehji, kaiori, Ne1XXX, newt, Porya |
|           24 |     2877 | 2026-09-15 | Banda Chuya      | W   | 0.644      | 0.384        | 0.008 (0.002)    | 0.601 (0.149)    | -         |     2.96 | gehji, kaiori, Ne1XXX, newt, Porya |
|           23 |     3341 | 2026-09-05 | INFINITE         | L   | 0.578      | -            | -                | -                | -         |    -6.59 | gehji, kaiori, Ne1XXX, newt, Porya |
|           22 |     3404 | 2026-09-04 | SINNERS          | W   | 0.570      | 0.435        | 0.111 (0.027)    | 0.714 (0.177)    | -         |    14.94 | gehji, kaiori, Ne1XXX, newt, Porya |
|           21 |     3422 | 2026-09-03 | Omega            | W   | 0.566      | 0.435        | 0.043 (0.011)    | -                | -         |     9.28 | gehji, kaiori, Ne1XXX, newt, Porya |
|           20 |     3741 | 2026-08-27 | BASEMENT BOYS    | W   | 0.520      | 0.435        | 0.008 (0.002)    | 0.624 (0.141)    | -         |     9.26 | gehji, kaiori, Ne1XXX, newt, Porya |
|           19 |     3751 | 2026-08-27 | Spectre          | W   | 0.519      | 0.435        | -                | 0.458 (0.103)    | -         |     5.45 | gehji, kaiori, Ne1XXX, newt, Porya |
|           18 |     3875 | 2026-08-24 | Nemiga           | L   | 0.499      | -            | -                | -                | -         |    -0.49 | gehji, kaiori, Ne1XXX, newt, Porya |
|           17 |     4715 | 2026-07-26 | NEW VISION       | L   | 0.305      | -            | -                | -                | -         |    -9.10 | gehji, kaiori, Ne1XXX, newt, Porya |
|           16 |     4831 | 2026-07-22 | SAW Youngsters   | W   | 0.280      | -            | -                | -                | -         |     2.34 | gehji, kaiori, Ne1XXX, newt, Porya |
|           15 |     4861 | 2026-07-21 | Enjoy            | W   | 0.272      | -            | -                | -                | -         |     2.75 | gehji, kaiori, Ne1XXX, newt, Porya |
|           14 |     4930 | 2026-07-18 | PsychoFace       | L   | 0.252      | -            | -                | -                | -         |    -6.84 | gehji, kaiori, Ne1XXX, newt, Porya |
|           13 |     4935 | 2026-07-18 | XMETA            | W   | 0.251      | -            | -                | -                | 1 (0.251) |     2.07 | gehji, kaiori, Ne1XXX, newt, Porya |
|           12 |     4951 | 2026-07-17 | Wingman          | W   | 0.247      | -            | -                | -                | 1 (0.247) |     0.32 | gehji, kaiori, Ne1XXX, newt, Porya |
|           11 |     4956 | 2026-07-17 | Enjoy            | W   | 0.246      | -            | -                | -                | 1 (0.246) |     2.49 | gehji, kaiori, Ne1XXX, newt, Porya |
|           10 |     4964 | 2026-07-17 | Spirit Academy   | L   | 0.245      | -            | -                | -                | -         |    -5.15 | gehji, kaiori, Ne1XXX, newt, Porya |
|            9 |     5032 | 2026-07-14 | BRUTE            | W   | 0.225      | -            | -                | -                | -         |     3.62 | gehji, kaiori, Ne1XXX, newt, Porya |
|            8 |     5037 | 2026-07-14 | HOTU             | L   | 0.224      | -            | -                | -                | -         |    -0.81 | gehji, kaiori, Ne1XXX, newt, Porya |
|            7 |     5045 | 2026-07-13 | Bushido Wildcats | W   | 0.220      | -            | -                | -                | -         |     2.21 | gehji, kaiori, Ne1XXX, newt, Porya |
|            6 |     5048 | 2026-07-13 | The Last Resort  | W   | 0.219      | -            | -                | -                | -         |     4.03 | gehji, kaiori, Ne1XXX, newt, Porya |
|            5 |     5059 | 2026-07-12 | Misa             | W   | 0.214      | -            | -                | -                | -         |     1.09 | gehji, kaiori, Ne1XXX, newt, Porya |
|            4 |     5079 | 2026-07-12 | The Last Resort  | L   | 0.212      | -            | -                | -                | -         |    -2.78 | gehji, kaiori, Ne1XXX, newt, Porya |
|            3 |     5413 | 2026-06-21 | Fire Flux        | W   | 0.073      | -            | -                | -                | -         |     0.52 | gehji, kaiori, Ne1XXX, newt, Porya |
|            2 |     5428 | 2026-06-20 | Lilmix           | W   | 0.066      | -            | -                | -                | -         |     0.45 | gehji, kaiori, Ne1XXX, newt, Porya |
|            1 |     5451 | 2026-06-19 | Hermine          | W   | 0.059      | -            | -                | -                | -         |     0.09 | gehji, kaiori, Ne1XXX, newt, Porya |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($5,591.32)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.01) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-29 |      1.000 | $1,500.00      | $1,500.00       |
| 2026-10-17 |      0.860 | $3,000.00      | $2,578.87       |
| 2026-07-18 |      0.253 | $750.00        | $189.57         |
| 2026-07-14 |      0.225 | $1,000.00      | $225.49         |
| 2026-06-21 |      0.073 | $15,000.00     | $1,097.39       |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
