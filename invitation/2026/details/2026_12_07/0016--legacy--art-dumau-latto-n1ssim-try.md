### Roster Details<br />
Team Name: Legacy<br />
Roster: arT, dumau, latto, n1ssim, try<br />
Global Rank: [16](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [2]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  1557.1<br />
<br />
Final Rank Value (1557.1) = Starting Rank Value (1622.6) + Head To Head Adjustments (-65.5)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.953[<sup>1</sup>](#table2)
- Bounty Collected: 0.678[<sup>2</sup>](#table1)
- Opponent Network: 0.315[<sup>2</sup>](#table1)
- LAN Wins: 0.680[<sup>2</sup>](#table1)

The average of these factors is 0.656<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1622.6
- 400 + ( ( 0.656 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1622.6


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
|           34 |      538 | 2026-11-11 | Falcons           | L   | 1.000      | -            | -                | -                | -         |    -8.69 | arT, dumau, ksloks, latto, try     |
|           33 |      560 | 2026-11-10 | FURIA             | L   | 1.000      | -            | -                | -                | -         |    -4.22 | arT, dumau, ksloks, latto, try     |
|           32 |      780 | 2026-11-03 | B8                | L   | 0.971      | -            | -                | -                | -         |   -20.51 | arT, dumau, ksloks, latto, try     |
|           31 |      806 | 2026-11-01 | The MongolZ       | L   | 0.962      | -            | -                | -                | -         |    -9.84 | arT, dumau, ksloks, latto, try     |
|           30 |      992 | 2026-10-27 | The MongolZ       | L   | 0.925      | -            | -                | -                | -         |    -9.43 | arT, dumau, latto, n1ssim, try     |
|           29 |     1014 | 2026-10-26 | Liquid            | L   | 0.919      | -            | -                | -                | -         |   -17.80 | arT, dumau, latto, n1ssim, try     |
|           28 |     1037 | 2026-10-25 | DENDELE           | W   | 0.912      | 1.000        | 0.138 (0.126)    | 0.350 (0.319)    | 1 (0.912) |     5.58 | arT, dumau, latto, n1ssim, try     |
|           27 |     1071 | 2026-10-24 | Nemiga            | L   | 0.905      | -            | -                | -                | -         |   -16.53 | arT, dumau, latto, n1ssim, try     |
|           26 |     1401 | 2026-10-16 | BETBOOM           | L   | 0.853      | -            | -                | -                | -         |    -7.04 | arT, dumau, latto, n1ssim, try     |
|           25 |     1448 | 2026-10-15 | FURIA             | L   | 0.847      | -            | -                | -                | -         |    -5.21 | arT, dumau, latto, n1ssim, try     |
|           24 |     1502 | 2026-10-14 | PARIVISION        | W   | 0.839      | 1.000        | 0.475 (0.399)    | 0.457 (0.384)    | 1 (0.839) |    13.53 | arT, dumau, latto, n1ssim, try     |
|           23 |     1857 | 2026-10-06 | M80               | L   | 0.786      | -            | -                | -                | -         |   -19.83 | bobz, dumau, latto, n1ssim, try    |
|           22 |     1877 | 2026-10-05 | 1win              | L   | 0.778      | -            | -                | -                | -         |   -17.00 | bobz, dumau, latto, n1ssim, try    |
|           21 |     1911 | 2026-10-04 | ShindeN           | W   | 0.770      | -            | -                | -                | 1 (0.770) |     0.64 | bobz, dumau, latto, n1ssim, try    |
|           20 |     1947 | 2026-10-03 | PARIVISION        | L   | 0.764      | -            | -                | -                | -         |   -13.64 | bobz, dumau, latto, n1ssim, try    |
|           19 |     2950 | 2026-09-13 | G2                | W   | 0.631      | 1.000        | 0.632 (0.398)    | 0.372 (0.235)    | 1 (0.631) |    10.57 | arT, dumau, latto, n1ssim, try     |
|           18 |     3004 | 2026-09-12 | MIBR              | W   | 0.624      | 1.000        | 0.284 (0.177)    | 0.479 (0.299)    | 1 (0.624) |     5.49 | arT, dumau, latto, n1ssim, try     |
|           17 |     3120 | 2026-09-10 | FURIA             | W   | 0.611      | 1.000        | 1.000 (0.611)    | 0.631 (0.385)    | 1 (0.611) |    16.02 | arT, dumau, latto, n1ssim, try     |
|           16 |     3188 | 2026-09-09 | Alliance          | W   | 0.603      | 1.000        | -                | 0.491 (0.296)    | 1 (0.603) |     2.35 | arT, dumau, latto, n1ssim, try     |
|           15 |     3224 | 2026-09-08 | magic             | W   | 0.596      | 1.000        | -                | 0.647 (0.385)    | 1 (0.596) |     1.86 | arT, dumau, latto, n1ssim, try     |
|           14 |     3574 | 2026-08-30 | Vitality          | L   | 0.540      | -            | -                | -                | -         |    -4.88 | arT, dumau, latto, n1ssim, try     |
|           13 |     3651 | 2026-08-29 | Falcons           | L   | 0.533      | -            | -                | -                | -         |    -6.00 | arT, dumau, latto, n1ssim, try     |
|           12 |     3749 | 2026-08-27 | FUT               | W   | 0.519      | 1.000        | 0.665 (0.345)    | -                | 1 (0.519) |     8.15 | arT, dumau, latto, n1ssim, try     |
|           11 |     3914 | 2026-08-23 | FURIA             | W   | 0.491      | 1.000        | 1.000 (0.491)    | 0.631 (0.309)    | 1 (0.491) |    13.42 | arT, dumau, latto, n1ssim, try     |
|           10 |     3927 | 2026-08-22 | Spirit            | L   | 0.486      | -            | -                | -                | -         |    -3.84 | arT, dumau, latto, n1ssim, try     |
|            9 |     3957 | 2026-08-21 | Falcons           | W   | 0.478      | 1.000        | 0.854 (0.409)    | -                | -         |    10.23 | arT, dumau, latto, n1ssim, try     |
|            8 |     3987 | 2026-08-20 | Natus Vincere     | W   | 0.471      | 1.000        | 0.578 (0.272)    | -                | -         |    11.25 | arT, dumau, latto, n1ssim, try     |
|            7 |     4071 | 2026-08-16 | MIBR              | W   | 0.446      | 1.000        | 0.284 (0.127)    | 0.479 (0.214)    | -         |     4.77 | arT, dumau, latto, n1ssim, try     |
|            6 |     4174 | 2026-08-13 | FaZe              | L   | 0.426      | -            | -                | -                | -         |    -9.37 | arT, dumau, latto, n1ssim, try     |
|            5 |     4204 | 2026-08-12 | Ninjas in Pyjamas | W   | 0.418      | 1.000        | -                | 0.762 (0.319)    | -         |     4.61 | arT, dumau, latto, n1ssim, try     |
|            4 |     5517 | 2026-06-14 | G2                | L   | 0.026      | -            | -                | -                | -         |    -0.38 | arT, dumau, latto, n1ssim, saadzin |
|            3 |     5549 | 2026-06-13 | PARIVISION        | W   | 0.019      | -            | -                | -                | -         |     0.34 | arT, dumau, latto, n1ssim, saadzin |
|            2 |     5608 | 2026-06-12 | Natus Vincere     | L   | 0.012      | -            | -                | -                | -         |    -0.09 | arT, dumau, latto, n1ssim, saadzin |
|            1 |     5632 | 2026-06-11 | MOUZ              | L   | 0.005      | -            | -                | -                | -         |    -0.02 | arT, dumau, latto, n1ssim, saadzin |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($422,581.77)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.89) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-11-15 |      1.000 | $60,000.00     | $60,000.00      |
| 2026-11-08 |      1.000 | $4,000.00      | $4,000.00       |
| 2026-10-31 |      0.952 | $18,750.00     | $17,846.24      |
| 2026-10-18 |      0.867 | $30,000.00     | $26,003.11      |
| 2026-10-11 |      0.819 | $14,000.00     | $11,468.35      |
| 2026-09-13 |      0.631 | $300,000.00    | $189,272.78     |
| 2026-09-06 |      0.586 | $32,500.00     | $19,038.61      |
| 2026-08-23 |      0.492 | $190,000.00    | $93,503.21      |
| 2026-06-21 |      0.072 | $20,000.00     | $1,449.47       |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
