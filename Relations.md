Relation Ranges info from Game file libraries/factions.xml:
`Default Relation Ranges:
  self:      1.0  to  1.0
  member:    0.1  to  1.0
  friend:    0.01 to  1.0
  neutral:  -0.01 to  0.01
  enemy:    -1.0  to -0.01
  kill:     -1.0  to -0.1
  nemesis:  -1.0  to -1.0

UI value mapping (analogously for negative values):
  1.0       = 30
  0.32      = 25
  0.1       = 20
  0.032     = 15
  0.01      = 10
  0.0032    = 5
These values are fixed. Between them, logarithmic interpolation is used. Approximate formulas:
  uivalue = 10 * log10(relation * 1000)
  relation = 10^(uivalue / 10) / 1000
Between -0.0032 and +0.0032 (UI -5...+5) linear interpolation is used, and 0.00064 equates to one UI value step.`
Based on this Info the raw Values for the Ranks are:
30	1,00000	
29	0,79433	to	1,00000
28	0,63096	to	0,79433
27	0,50119	to	0,63096
26	0,39811	to	0,50119
25	0,32000	to	0,39811
24	0,25119	to	0,32000
23	0,19953	to	0,25119
22	0,15849	to	0,19953
21	0,12589	to	0,15849
20	0,10000	to	0,12589
19	0,07943	to	0,10000
18	0,06310	to	0,07943
17	0,05012	to	0,06310
16	0,03981	to	0,05012
15	0,03200	to	0,03981
14	0,02512	to	0,03200
13	0,01995	to	0,02512
12	0,01585	to	0,01995
11	0,01259	to	0,01585
10	0,01000	to	0,01259
9	0,00794	to	0,01000
8	0,00631	to	0,00794
7	0,00501	to	0,00631
6	0,00398	to	0,00501
5	0,00320	to	0,00398
4	0,00224	to	0,00320
3	0,00160	to	0,00224
2	0,00096	to	0,00160
1	0,00032	to	0,00096
0	-0,00032	to	0,00032
Negative ranks analogue to this.



