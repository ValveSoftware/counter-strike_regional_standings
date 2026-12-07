### Roster Details<br />
Team Name: Sashi<br />
Roster: acoR, Beccie, Cabbi, MistR, Zyphon<br />
Global Rank: [256](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Europe]( ../../standings_europe_2026_12_07.md)<br />
Regional Rank: [176]( ../../standings_europe_2026_12_07.md)<br />
<br />
Final Rank Value:  619.9<br />
<br />
Final Rank Value (619.9) = Starting Rank Value (616.4) + Head To Head Adjustments (3.6)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.247[<sup>1</sup>](#table2)
- Bounty Collected: 0.197[<sup>2</sup>](#table1)
- Opponent Network: 0.002[<sup>2</sup>](#table1)
- LAN Wins: 0.019[<sup>2</sup>](#table1)

The average of these factors is 0.116<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 616.4
- 400 + ( ( 0.116 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 616.4


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent       | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                             |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            6 |     5358 | 2026-06-25 | Inner Circle   | L   | 0.101      | -            | -                | -                | -         |    -0.07 | acoR, Beccie, Cabbi, MistR, Zyphon |
|            5 |     5372 | 2026-06-25 | AM             | W   | 0.098      | 0.548        | 0.001 (0.000)    | 0.003 (0.000)    | 1 (0.098) |     1.59 | acoR, Beccie, Cabbi, MistR, Zyphon |
|            4 |     5392 | 2026-06-24 | Acend          | L   | 0.091      | -            | -                | -                | -         |    -0.33 | acoR, Beccie, Cabbi, MistR, Zyphon |
|            3 |     5405 | 2026-06-23 | 9INE           | W   | 0.085      | 0.548        | 0.015 (0.001)    | 0.362 (0.017)    | 1 (0.085) |     2.30 | acoR, Beccie, Cabbi, MistR, Zyphon |
|            2 |     5457 | 2026-06-19 | KOLESIE        | L   | 0.057      | -            | -                | -                | -         |    -0.90 | acoR, Beccie, Cabbi, MistR, Zyphon |
|            1 |     5490 | 2026-06-16 | Balkan Outlaws | W   | 0.037      | 0.371        | 0.007 (0.000)    | 0.476 (0.007)    | 0 (0.000) |     0.99 | acoR, Beccie, Cabbi, MistR, Zyphon |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($421.23)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

Top ten winnings for this roster:<br />

| Event Date | Age Weight | Prize Winnings | Scaled Winnings |
| :- | -: | :- | :- |
| 2026-06-28 |      0.120 | $3,500.00      | $421.23         |


<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
