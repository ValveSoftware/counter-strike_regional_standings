### Roster Details<br />
Team Name: B8<br />
Roster: alex666, esenthial, kensizor, npl, s1zzi<br />
Global Rank: [23](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [18]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  1453.1<br />
<br />
Final Rank Value (1453.1) = Starting Rank Value (1479.3) + Head To Head Adjustments (-26.2)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.543[<sup>1</sup>](#table2)
- Bounty Collected: 0.591[<sup>2</sup>](#table1)
- Opponent Network: 0.312[<sup>2</sup>](#table1)
- LAN Wins: 0.872[<sup>2</sup>](#table1)

The average of these factors is 0.579<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 1479.3
- 400 + ( ( 0.579 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 1479.3


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent          | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                   |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           43 |       18 | 2026-12-05 | SAW               | L   | 1.000      | -            | -                | -                | -         |   -24.70 | alex666, esenthial, kensizor, npl, s1zzi |
|           42 |       31 | 2026-12-04 | Betclic           | W   | 1.000      | -            | -                | -                | 1 (1.000) |     7.24 | alex666, esenthial, kensizor, npl, s1zzi |
|           41 |       83 | 2026-12-01 | Iberian Soul      | W   | 1.000      | 0.396        | -                | 0.664 (0.263)    | 1 (1.000) |     6.97 | alex666, esenthial, kensizor, npl, s1zzi |
|           40 |       86 | 2026-12-01 | PURE              | W   | 1.000      | -            | -                | -                | 1 (1.000) |     3.96 | alex666, esenthial, kensizor, npl, s1zzi |
|           39 |      752 | 2026-11-03 | Natus Vincere     | L   | 0.976      | -            | -                | -                | -         |    -5.13 | alex666, esenthial, kensizor, npl, s1zzi |
|           38 |      780 | 2026-11-03 | Legacy            | W   | 0.971      | 1.000        | 0.893 (0.868)    | 0.275 (0.267)    | 1 (0.971) |    20.51 | alex666, esenthial, kensizor, npl, s1zzi |
|           37 |      807 | 2026-11-01 | HEROIC            | L   | 0.962      | -            | -                | -                | -         |   -12.56 | alex666, esenthial, kensizor, npl, s1zzi |
|           36 |      936 | 2026-10-29 | FaZe              | L   | 0.939      | -            | -                | -                | -         |   -15.33 | alex666, esenthial, kensizor, npl, s1zzi |
|           35 |      955 | 2026-10-29 | HOTU              | L   | 0.937      | -            | -                | -                | -         |   -17.02 | alex666, esenthial, kensizor, npl, s1zzi |
|           34 |      971 | 2026-10-28 | K27               | W   | 0.931      | 0.435        | -                | 0.616 (0.249)    | 1 (0.931) |     9.68 | alex666, esenthial, kensizor, npl, s1zzi |
|           33 |      975 | 2026-10-28 | Alliance          | W   | 0.931      | 0.435        | 0.183 (0.074)    | -                | 1 (0.931) |     7.09 | alex666, esenthial, kensizor, npl, s1zzi |
|           32 |     1001 | 2026-10-27 | K27               | L   | 0.924      | -            | -                | -                | -         |   -19.27 | alex666, esenthial, kensizor, npl, s1zzi |
|           31 |     2042 | 2026-10-02 | fnatic            | L   | 0.757      | -            | -                | -                | -         |   -15.65 | alex666, esenthial, kensizor, npl, s1zzi |
|           30 |     2088 | 2026-10-01 | Luminosity        | L   | 0.751      | -            | -                | -                | -         |   -15.55 | alex666, esenthial, kensizor, npl, s1zzi |
|           29 |     2592 | 2026-09-22 | Luminosity        | L   | 0.692      | -            | -                | -                | -         |   -14.88 | alex666, esenthial, kensizor, npl, s1zzi |
|           28 |     2785 | 2026-09-17 | M80               | W   | 0.659      | -            | -                | -                | 1 (0.659) |     6.63 | alex666, esenthial, kensizor, npl, s1zzi |
|           27 |     2800 | 2026-09-17 | Luminosity        | W   | 0.658      | 0.500        | 0.135 (0.044)    | -                | 1 (0.658) |     5.92 | alex666, esenthial, kensizor, npl, s1zzi |
|           26 |     2803 | 2026-09-17 | Ninjas in Pyjamas | W   | 0.658      | 0.500        | 0.227 (0.075)    | 0.762 (0.251)    | 1 (0.658) |     8.29 | alex666, esenthial, kensizor, npl, s1zzi |
|           25 |     2811 | 2026-09-17 | GamerLegion       | W   | 0.658      | 0.500        | 0.139 (0.046)    | -                | 1 (0.658) |     6.38 | alex666, esenthial, kensizor, npl, s1zzi |
|           24 |     2822 | 2026-09-17 | Metizport         | W   | 0.657      | 0.500        | -                | 0.722 (0.237)    | -         |     4.18 | alex666, esenthial, kensizor, npl, s1zzi |
|           23 |     2984 | 2026-09-12 | Nemiga            | L   | 0.625      | -            | -                | -                | -         |    -7.50 | alex666, esenthial, kensizor, npl, s1zzi |
|           22 |     2999 | 2026-09-12 | 1win              | W   | 0.624      | 0.769        | 0.302 (0.145)    | 0.600 (0.288)    | -         |    10.12 | alex666, esenthial, kensizor, npl, s1zzi |
|           21 |     3031 | 2026-09-11 | Nuclear TigeRES   | W   | 0.620      | 0.769        | -                | 0.975 (0.464)    | -         |     3.86 | alex666, esenthial, kensizor, npl, s1zzi |
|           20 |     3059 | 2026-09-11 | Inner Circle      | W   | 0.617      | 0.769        | 0.117 (0.055)    | -                | -         |     5.72 | alex666, esenthial, kensizor, npl, s1zzi |
|           19 |     3099 | 2026-09-10 | 1win              | L   | 0.612      | -            | -                | -                | -         |    -8.83 | alex666, esenthial, kensizor, npl, s1zzi |
|           18 |     3177 | 2026-09-09 | 33                | W   | 0.604      | 0.769        | -                | 0.799 (0.371)    | -         |     0.96 | alex666, esenthial, kensizor, npl, s1zzi |
|           17 |     3385 | 2026-09-04 | Nuclear TigeRES   | W   | 0.572      | 0.769        | -                | 0.975 (0.429)    | -         |     3.53 | alex666, esenthial, kensizor, npl, s1zzi |
|           16 |     3430 | 2026-09-03 | HOTU              | W   | 0.565      | 0.769        | 0.210 (0.091)    | 0.689 (0.300)    | -         |     7.81 | alex666, esenthial, kensizor, npl, s1zzi |
|           15 |     3461 | 2026-09-02 | EYEBALLERS        | W   | 0.560      | -            | -                | -                | -         |     1.33 | alex666, esenthial, kensizor, npl, s1zzi |
|           14 |     3475 | 2026-09-02 | Color             | W   | 0.558      | -            | -                | -                | -         |     0.84 | alex666, esenthial, kensizor, npl, s1zzi |
|           13 |     3983 | 2026-08-20 | Spirit            | L   | 0.472      | -            | -                | -                | -         |    -1.94 | alex666, esenthial, kensizor, npl, s1zzi |
|           12 |     4147 | 2026-08-14 | Vitality          | W   | 0.432      | 1.000        | 1.000 (0.432)    | -                | -         |    12.04 | alex666, esenthial, kensizor, npl, s1zzi |
|           11 |     4201 | 2026-08-12 | PARIVISION        | W   | 0.418      | 1.000        | 0.475 (0.199)    | -                | -         |     9.70 | alex666, esenthial, kensizor, npl, s1zzi |
|           10 |     5113 | 2026-07-10 | Virtus.pro        | L   | 0.199      | -            | -                | -                | -         |    -4.59 | alex666, esenthial, kensizor, npl, s1zzi |
|            9 |     5145 | 2026-07-09 | Sangrija          | W   | 0.191      | -            | -                | -                | -         |     0.01 | alex666, esenthial, kensizor, npl, s1zzi |
|            8 |     5181 | 2026-07-05 | BIG               | L   | 0.164      | -            | -                | -                | -         |    -2.33 | alex666, esenthial, kensizor, npl, s1zzi |
|            7 |     5200 | 2026-07-04 | Lynn Vision       | W   | 0.156      | -            | -                | -                | -         |     1.05 | alex666, esenthial, kensizor, npl, s1zzi |
|            6 |     5210 | 2026-07-03 | Alliance          | L   | 0.151      | -            | -                | -                | -         |    -3.54 | alex666, esenthial, kensizor, npl, s1zzi |
|            5 |     5225 | 2026-07-02 | Nemesis           | L   | 0.145      | -            | -                | -                | -         |    -3.28 | alex666, esenthial, kensizor, npl, s1zzi |
|            4 |     5242 | 2026-07-01 | MIBR              | W   | 0.139      | -            | -                | -                | -         |     2.33 | alex666, esenthial, kensizor, npl, s1zzi |
|            3 |     5574 | 2026-06-13 | FUT               | L   | 0.017      | -            | -                | -                | -         |    -0.17 | alex666, esenthial, kensizor, npl, s1zzi |
|            2 |     5616 | 2026-06-12 | The MongolZ       | L   | 0.010      | -            | -                | -                | -         |    -0.05 | alex666, esenthial, kensizor, npl, s1zzi |
|            1 |     5629 | 2026-06-11 | FURIA             | L   | 0.005      | -            | -                | -                | -         |    -0.01 | alex666, esenthial, kensizor, npl, s1zzi |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($68,089.12)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.14) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-12-05 |      1.000 | $3,000.00      | $3,000.00       |
| 2026-11-08 |      1.000 | $25,000.00     | $25,000.00      |
| 2026-10-29 |      0.940 | $3,000.00      | $2,818.53       |
| 2026-10-04 |      0.773 | $7,500.00      | $5,797.98       |
| 2026-09-23 |      0.701 | $10,000.00     | $7,006.24       |
| 2026-08-23 |      0.492 | $35,000.00     | $17,224.28      |
| 2026-07-12 |      0.211 | $27,500.00     | $5,792.62       |
| 2026-06-21 |      0.072 | $20,000.00     | $1,449.47       |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
