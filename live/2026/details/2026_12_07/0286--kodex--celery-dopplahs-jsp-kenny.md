### Roster Details<br />
Team Name: KODEX<br />
Roster: celery, dopplahs, JSP, kenny<br />
Global Rank: [286](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Americas]( ../../standings_americas_2026_12_07.md)<br />
Regional Rank: [65]( ../../standings_americas_2026_12_07.md)<br />
<br />
Final Rank Value:  563.2<br />
<br />
Final Rank Value (563.2) = Starting Rank Value (572.0) + Head To Head Adjustments (-8.8)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.216[<sup>1</sup>](#table2)
- Bounty Collected: 0.153[<sup>2</sup>](#table1)
- Opponent Network: 0.001[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.092<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 572.0
- 400 + ( ( 0.092 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 572.0


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent         | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                               |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            7 |     1315 | 2026-10-18 | DETONATE         | L   | 0.868      | -            | -                | -                | -         |    -8.55 | celery, dopplahs, JSP, kenny, TyRa   |
|            6 |     1318 | 2026-10-18 | EMPIRE           | L   | 0.868      | -            | -                | -                | -         |   -10.11 | celery, dopplahs, JSP, kenny, TyRa   |
|            5 |     1330 | 2026-10-18 | Master One       | W   | 0.866      | 0.278        | 0.000 (0.000)    | 0.000 (0.000)    | 0 (0.000) |    10.41 | celery, dopplahs, JSP, kenny, TyRa   |
|            4 |     2555 | 2026-09-22 | LAG              | L   | 0.696      | -            | -                | -                | -         |    -1.53 | celery, dopplahs, JSP, kenny, Toasty |
|            3 |     2682 | 2026-09-19 | Unreal Nightmare | W   | 0.674      | 0.333        | 0.000 (0.000)    | 0.056 (0.013)    | 0 (0.000) |     9.19 | celery, dopplahs, JSP, kenny, Toasty |
|            2 |     2856 | 2026-09-15 | Marsborne        | L   | 0.648      | -            | -                | -                | -         |    -3.36 | celery, dopplahs, JSP, kenny, Toasty |
|            1 |     3633 | 2026-08-29 | Desi Boyz        | L   | 0.535      | -            | -                | -                | -         |    -4.84 | celery, dopplahs, JSP, kenny, Toasty |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($108.53)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-10-18 |      0.868 | $125.00        | $108.53         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
