SISSOMA aims to mechanistically model the formation and fate of aggregates in the ocean’s mixed layer. By using a 2D, size & density space, this framework provides the opportunity to investigate how key parameters such as stickiness, self-similarity, primary production and turbulence affect both the size – structure and the total amount of the carbon export out of the mixed layer.

The basic model is run by the call:

simo = coagfunTidylnln(a,alpha,epsilon,Ptotal,Tmax,seasonal,rfactor,simin)

where the input parameters are
- a:	the self-similarity parameter e.g. 1.7 to 2.1 [-]
- alpha:	the stickiness factor, in the range 0 to 1 [-]
- epsilon:	turbulent dissipation rate e.g. 1E-4 [m2 s-3]
- Ptotal:	rate of production of primary particles e.g. 1E6 [µg C m-2 day-1]
- Tmax:	the time span of simulations e.g. 3*365 [days]
- seasonal:	0 for steady and 1 for a simple seasonal production cycle
- rfactor: the remineralization factor [1/day]
- simin: input structure for intial values of N and M

All relevant output is passed through the structure simo. Most relevant are
- simo.N:	Aggregate distribution at Tmax:  Size and density resolved number [m-3] 
- simo.M:	Aggregate distribution at Tmax:  Size and density resolved mass [µg C m-3]  
- simo.p:	All run parameters
- simo.w:	Sinking speed [m day-1]
- simo.d:	Excess density [µg µm-3]
- simo.m:	Mass [µg]

Regarding the sensitivity analysis, use the two following steps:
1. batchrunlnln.m (it runs the simulations for each parameter of interest and saves them into a struct)
2. batchplotx.m (it creates the plots for the chosen parameter which can be changed at the start of the script)
