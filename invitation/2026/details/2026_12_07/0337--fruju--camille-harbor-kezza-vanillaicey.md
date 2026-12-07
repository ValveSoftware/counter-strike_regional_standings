### Roster Details<br />
Team Name: Fruju<br />
Roster: camille, Harbor, Kezza, vanillaicey<br />
Global Rank: [337](../../standings_global_2026_12_07.md)<br />
<br />
Region: [Asia]( ../../standings_asia_2026_12_07.md)<br />
Regional Rank: [41]( ../../standings_asia_2026_12_07.md)<br />
<br />
Final Rank Value:  485.4<br />
<br />
Final Rank Value (485.4) = Starting Rank Value (495.8) + Head To Head Adjustments (-10.3)<br />

#### Starting Rank Value<br />
To figure out a rosters's Starting Rank Value, first take the average of these four factors:<br />
- Bounty Offered: 0.000[<sup>1</sup>](#table2)
- Bounty Collected: 0.200[<sup>2</sup>](#table1)
- Opponent Network: 0.005[<sup>2</sup>](#table1)
- LAN Wins: 0.000[<sup>2</sup>](#table1)

The average of these factors is 0.051<br />
<br />
Next, take the maximum and minimum average across all teams and compute the following:<br />
- 400 + ( ( Roster_Average - Min_Average ) / ( Max_Average - Min_Average ) ) * 1600 = 495.8
- 400 + ( ( 0.051 - 0.000 ) / ( 0.859 - 0.000 ) ) * 1600 = 495.8


#### Factors<br />
Below you can see a table of all of the matches that contributed to this roster's Final Rank Value.<br />
Note:<br />

- For Bounty Collected, Opponent Network, and LAN Wins, we consider only the ten best results over the past 6 months.
- Raw values for those factors are multiplied by Age Weight. Bounty and Opponent Network values are also multiplied by Event Weight. The adjusted value is shown in parenthesis.
- The final value for a factor is the total of its adjusted values divided by 10. Bounty Collected is further scaled by the curve function[<sup>3</sup>](#curveFunction)
- Head to head adjustments are based on rosters' starting rank values. The results shown below are adjusted by Age Weight and not Event Weight
<span id="table1"></span><br />


| Match Played | Match ID | Date       | Opponent     | W/L | Age Weight | Event Weight | Bounty Collected | Opponent Network | LAN Wins  | H2H Adj. | Roster                                        |
| -: | -: | :- | :- | :- | :- | :- | :- | :- | :- | -: | :- |
|            5 |     1551 | 2026-10-13 | Rooster      | L   | 0.830      | -            | -                | -                | -         |    -4.37 | camille, ElephanT, Harbor, Kezza, vanillaicey |
|            4 |     1575 | 2026-10-12 | MARKandLARRY | L   | 0.824      | -            | -                | -                | -         |    -9.36 | camille, Harbor, Kezza, PearL, vanillaicey    |
|            3 |     1661 | 2026-10-10 | Rooster      | W   | 0.810      | 0.278        | 0.005 (0.001)    | 0.235 (0.053)    | 0 (0.000) |    21.38 | camille, Harbor, Kezza, PearL, vanillaicey    |
|            2 |     2475 | 2026-09-24 | LFO 8        | L   | 0.704      | -            | -                | -                | -         |    -8.20 | camille, Harbor, Kezza, PearL, vanillaicey    |
|            1 |     2622 | 2026-09-22 | ex-Arcade    | L   | 0.690      | -            | -                | -                | -         |    -9.77 | camille, Harbor, Kezza, PearL, vanillaicey    |

<br />
<span id="table2"></span><br />
To calculate a roster's Bounty Offered:<br />

- First, take the sum of their top 10 scaled winnings ($0.00)
- Divide that value by the 5th highest value among all rosters ($473,140.04)
- The final value (0.00) is scaled by the curve function.[<sup>3</sup>](#curveFunction)

<span id="curveFunction"></span>_The Curve Function: 1 / ( 1 + abs( log10( x ) ) )_<br />

---
_Event data for Regional Standings provided by HLTV.org_<br />
