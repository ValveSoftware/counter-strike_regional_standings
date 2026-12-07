### Roster Details<br />
Team Name: Vexar<br />
Roster: ADntZ, Bottega666, datet, KEEMBO, obsward<br />
Global Rank: [183](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [133]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  738.5<br />
<br />
Final Rank Value (738.5) = Starting Rank Value (700.7) + Head To Head Adjustments (37.8)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.253[<sup>1</sup>](#table2)
- Bounty Collected: 0.276[<sup>2</sup>](#table1)
- Opponent Network: 0.117[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.161<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 700.7
- 400 + ( ( 0.161 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 700.7


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent             | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                     |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           39 |     1796 | 2026-10-07 | Privateer            | L   | 0.793      | -            | -                | -                | -         |   -16.70 | ADntZ, aMPYLS0N, Bottega666, datet, KEEMBO |
|           38 |     1826 | 2026-10-07 | VELQOR               | L   | 0.792      | -            | -                | -                | -         |   -12.45 | ADntZ, aMPYLS0N, Bottega666, datet, KEEMBO |
|           37 |     2320 | 2026-09-26 | Bushido Wildcats     | L   | 0.717      | -            | -                | -                | -         |    -5.45 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           36 |     2576 | 2026-09-22 | WW                   | L   | 0.693      | -            | -                | -                | -         |    -5.15 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           35 |     2623 | 2026-09-22 | INOX Division        | W   | 0.690      | 0.371        | 0.039 (0.010)    | 0.561 (0.143)    | 0 (0.000) |    16.27 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           34 |     2661 | 2026-09-20 | Lunacy               | W   | 0.679      | 0.371        | 0.008 (0.002)    | 0.785 (0.197)    | 0 (0.000) |    13.13 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           33 |     2668 | 2026-09-20 | LFO 10               | W   | 0.678      | 0.371        | 0.004 (0.001)    | 0.247 (0.062)    | 0 (0.000) |     9.67 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           32 |     2709 | 2026-09-19 | DragonClaw           | W   | 0.670      | -            | -                | -                | 0 (0.000) |     2.67 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           31 |     2810 | 2026-09-17 | Toobisie             | W   | 0.658      | -            | -                | -                | 0 (0.000) |     7.35 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           30 |     2846 | 2026-09-16 | Illyrians            | W   | 0.651      | 0.371        | 0.016 (0.004)    | 0.976 (0.235)    | 0 (0.000) |    12.44 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           29 |     2874 | 2026-09-15 | LFO 10               | L   | 0.644      | -            | -                | -                | -         |    -4.11 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           28 |     2932 | 2026-09-13 | benched gods         | L   | 0.632      | -            | -                | -                | -         |    -9.18 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           27 |     3045 | 2026-09-11 | Saint Sinners        | W   | 0.618      | 0.371        | 0.002 (0.000)    | -                | 0 (0.000) |     9.68 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           26 |     3246 | 2026-09-07 | Dark Moon            | L   | 0.591      | -            | -                | -                | -         |   -13.86 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           25 |     3280 | 2026-09-06 | BASEMENT BOYS        | L   | 0.586      | -            | -                | -                | -         |    -2.43 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           24 |     3311 | 2026-09-06 | Noir Verse           | W   | 0.584      | 0.317        | 0.011 (0.002)    | 0.864 (0.160)    | 0 (0.000) |    11.53 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           23 |     3758 | 2026-08-27 | Sashi                | L   | 0.518      | -            | -                | -                | -         |    -2.52 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           22 |     3803 | 2026-08-26 | Falcons Force        | W   | 0.512      | 0.371        | 0.002 (0.000)    | 0.419 (0.079)    | 0 (0.000) |    11.64 | ADntZ, Bottega666, datet, KarmaN, obsward  |
|           21 |     3886 | 2026-08-24 | Lunacy               | L   | 0.498      | -            | -                | -                | -         |    -4.97 | ADntZ, Bottega666, datet, KarmaN, obsward  |
|           20 |     3918 | 2026-08-23 | Raccoons             | W   | 0.490      | -            | -                | -                | 0 (0.000) |     4.88 | ADntZ, Bottega666, datet, KarmaN, obsward  |
|           19 |     3961 | 2026-08-21 | Banda Chuya          | W   | 0.478      | 0.371        | 0.008 (0.001)    | 0.601 (0.106)    | -         |     8.66 | ADntZ, Bottega666, datet, KarmaN, obsward  |
|           18 |     4035 | 2026-08-18 | Hype Tech            | L   | 0.459      | -            | -                | -                | -         |    -3.11 | ADntZ, Bottega666, datet, KarmaN, obsward  |
|           17 |     4060 | 2026-08-17 | NEW VISION           | W   | 0.451      | -            | -                | -                | -         |     4.40 | ADntZ, Bottega666, datet, KarmaN, obsward  |
|           16 |     4095 | 2026-08-16 | ROUNDS               | W   | 0.444      | -            | -                | -                | -         |     3.52 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           15 |     4173 | 2026-08-13 | Subtop De France     | W   | 0.426      | -            | -                | -                | -         |     2.75 | ADntZ, Bottega666, datet, KarmaN, KEEMBO   |
|           14 |     4199 | 2026-08-12 | Raccoons             | L   | 0.419      | -            | -                | -                | -         |    -9.43 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           13 |     4466 | 2026-08-02 | Inner Circle Academy | L   | 0.353      | -            | -                | -                | -         |    -1.87 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           12 |     4486 | 2026-08-02 | Leo                  | L   | 0.351      | -            | -                | -                | -         |    -2.63 | ADntZ, Bottega666, datet, KEEMBO, obsward  |
|           11 |     4551 | 2026-07-31 | ex-RUSTEC            | L   | 0.338      | -            | -                | -                | -         |    -3.07 | ADntZ, datet, KarmaN, KEEMBO, obsward      |
|           10 |     4622 | 2026-07-29 | 33                   | W   | 0.324      | 0.435        | 0.018 (0.002)    | 0.799 (0.112)    | -         |     7.93 | ADntZ, datet, KarmaN, KEEMBO, obsward      |
|            9 |     4644 | 2026-07-28 | Phantom              | L   | 0.319      | -            | -                | -                | -         |    -0.60 | ADntZ, datet, KarmaN, KEEMBO, obsward      |
|            8 |     4731 | 2026-07-25 | Honvéd               | W   | 0.300      | -            | -                | -                | -         |     2.40 | ADntZ, datet, KarmaN, KEEMBO, obsward      |
|            7 |     4787 | 2026-07-24 | PRIVATE              | L   | 0.292      | -            | -                | -                | -         |    -0.29 | ADntZ, datet, KarmaN, KEEMBO, obsward      |
|            6 |     4915 | 2026-07-19 | BIG Academy          | W   | 0.257      | -            | -                | -                | -         |     2.27 | ADntZ, datet, KarmaN, KEEMBO, obsward      |
|            5 |     4937 | 2026-07-18 | SAW Youngsters       | W   | 0.251      | 0.384        | 0.002 (0.000)    | 0.404 (0.039)    | -         |     5.68 | ADntZ, datet, KarmaN, KEEMBO, obsward      |
|            4 |     4959 | 2026-07-17 | ROUNDS               | L   | 0.246      | -            | -                | -                | -         |    -5.76 | ADntZ, datet, KarmaN, KEEMBO, obsward      |
|            3 |     5007 | 2026-07-16 | SAW Youngsters       | W   | 0.237      | 0.384        | -                | 0.404 (0.037)    | -         |     5.38 | ADntZ, datet, KarmaN, KEEMBO, obsward      |
|            2 |     5067 | 2026-07-12 | Inner Circle Academy | L   | 0.213      | -            | -                | -                | -         |    -0.72 | ADntZ, datet, KarmaN, KEEMBO, obsward      |
|            1 |     5083 | 2026-07-12 | HOTU                 | L   | 0.212      | -            | -                | -                | -         |    -0.12 | ADntZ, datet, KarmaN, KEEMBO, obsward      |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($525.04)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-09-23 |      0.700 | $750.00        | $525.04         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
