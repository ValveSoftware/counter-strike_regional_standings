### Roster Details<br />
Team Name: Nas<br />
Roster: Biuckmt, Corazz, Mirorr, Mort1s, p5p<br />
Global Rank: [241](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Asia]( ../../standings_asia_2026_12_07.md)<br />
Regional Rank: [25]( ../../standings_asia_2026_12_07.md)<br />
<br />
Final Rank Value:  638.6<br />
<br />
Final Rank Value (638.6) = Starting Rank Value (624.2) + Head To Head Adjustments (14.4)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.273[<sup>1</sup>](#table2)
- Bounty Collected: 0.201[<sup>2</sup>](#table1)
- Opponent Network: 0.008[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.120<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 624.2
- 400 + ( ( 0.120 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 624.2


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent  | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                               |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|           14 |     1697 | 2026-10-09 | THE UNIT  | L   | 0.805      | -            | -                | -                | -         |   -13.39 | Biuckmt, Corazz, Mirorr, Mort1s, p5p |
|           13 |     1747 | 2026-10-08 | Legion    | W   | 0.798      | 0.333        | 0.001 (0.000)    | 0.073 (0.020)    | 0 (0.000) |    11.52 | Biuckmt, Corazz, Mirorr, Mort1s, p5p |
|           12 |     1821 | 2026-10-07 | Kaleido   | L   | 0.792      | -            | -                | -                | -         |    -8.77 | Biuckmt, Corazz, Mirorr, Mort1s, p5p |
|           11 |     2536 | 2026-09-23 | Rare Atom | L   | 0.698      | -            | -                | -                | -         |    -3.50 | Biuckmt, Corazz, Mirorr, Mort1s, p5p |
|           10 |     2606 | 2026-09-22 | Kaleido   | L   | 0.692      | -            | -                | -                | -         |    -8.43 | Biuckmt, Corazz, Mirorr, Mort1s, p5p |
|            9 |     2662 | 2026-09-20 | LFO 9     | W   | 0.678      | 0.270        | 0.001 (0.000)    | 0.121 (0.022)    | 0 (0.000) |     7.67 | Biuckmt, Corazz, Mirorr, Mort1s, p5p |
|            8 |     2883 | 2026-09-15 | Secret    | W   | 0.643      | 0.270        | 0.000 (0.000)    | 0.046 (0.008)    | 0 (0.000) |     6.12 | Biuckmt, Corazz, Mirorr, Mort1s, p5p |
|            7 |     2964 | 2026-09-12 | WXM       | W   | 0.629      | 0.270        | 0.002 (0.000)    | 0.023 (0.004)    | 0 (0.000) |     6.86 | Biuckmt, Corazz, Mirorr, Mort1s, p5p |
|            6 |     3066 | 2026-09-10 | Legion    | W   | 0.616      | 0.270        | 0.001 (0.000)    | 0.073 (0.012)    | 0 (0.000) |     9.10 | Biuckmt, Corazz, Mirorr, Mort1s, p5p |
|            5 |     3713 | 2026-08-28 | Alter Ego | L   | 0.525      | -            | -                | -                | -         |    -1.91 | Biuckmt, Corazz, Mirorr, Mort1s, p5p |
|            4 |     3754 | 2026-08-27 | XDM       | W   | 0.519      | 0.333        | 0.001 (0.000)    | 0.068 (0.012)    | 0 (0.000) |     8.48 | Biuckmt, Corazz, Mirorr, Mort1s, p5p |
|            3 |     3801 | 2026-08-26 | BRONUUD   | W   | 0.512      | 0.333        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |     3.55 | Biuckmt, Corazz, Mirorr, Mort1s, p5p |
|            2 |     3846 | 2026-08-25 | The Huns  | L   | 0.505      | -            | -                | -                | -         |    -1.42 | Biuckmt, Corazz, Mirorr, Mort1s, p5p |
|            1 |     3891 | 2026-08-24 | The Huns  | L   | 0.497      | -            | -                | -                | -         |    -1.42 | Biuckmt, Corazz, Mirorr, Mort1s, p5p |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($1,017.66)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-09-20 |      0.678 | $1,500.00      | $1,017.66       |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
