The measures that have been implemented and presented in this tool rely on the mathematical formulas presented in this section. Some measures have been computed for the soccer datasets, while others have been implemented for the social network datasets. However, since both the datasets represent a network that evolves over time, it is possible to use all the formulas for both scenarios.

## Heat maps
It is possible to compute several kinds of heat maps. An example is the radix tridimensional heatmap, where in the soccer dataset the peaks indicate an higher presence of players in the corresponding area:

![Radix tridimensional HM](https://raw.githubusercontent.com/nicolopinci/INTEGRA/master/images/radixHM.png "Radix tridimensional HM")

## Amortized degree

The amortized degree δ of a vertex i at the timestamp t<sub>s</sub> is defined as:
 
![amortized]

For instance, in social network analysis, the GVR associated with amortized degree encodes which users are active and if their activity remains constant through time.

## Activity peaks
![activitypeaks]

also over a period of time:

![aptime]

In social network analysis, the activity peak measures the activity variation of a user, depending on the value of ρ or ρ<sub>γ</sub> (a positive value denotes an increment in the user activity and viceversa).

## Eccentricity

![eccentricity]

![Eccentricity GVR](https://raw.githubusercontent.com/nicolopinci/INTEGRA/master/images/eccentricity.png "Eccentricity GVR")

In soccer matches, it measures the accessibility degree of a level from the other vertices, for a given time frame. Eccentricity, therefore, describes the spread degree of the players on the soccer field and how central a player is if compared to the other players of the same team. 

## Density

For a specific moment:

![density]

and through a time interval:

![densitytime]

where n<sub>m</sub> is the number of edges and n<sub>u</sub> is the number of vertices (thus, n<sub>u</sub> <sup>2</sup> is the maximum number of edges for a given timestamp)

## Local clustering

For a specific moment:

![local-clustering]

and through a time interval:

![lc-time]

The local clustering coefficient of a vertex in a directed graph represents the closeness of its neighbours to form a complete graph.

[amortized]: http://chart.apis.google.com/chart?cht=tx&chl=\delta(i,t_s)=k\cdot\delta(i,t_s-1)\sum_{j=0}^{n_{u}}a_{i,j}(t_s)

[activitypeaks]: http://chart.apis.google.com/chart?cht=tx&chl=\rho(i,t_s)=\sum_{j=0}^{n_{u}}a_{i,j}(t_s)-\sum_{j=0}^{n_{u}}a_{i,j}(t_s-1)

[aptime]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_\gamma(i,\tau,b,r)=\sum_{t_s=b\lfloor{\frac{\tau}{r}}\rfloor}^{(b%2B1)\lfloor{\frac{\tau}{r}}\rfloor}\Bigl(\sum_{j=0}^{n_{u}}a_{i,j}(t_s)-\sum_{j=0}^{n_{u}}a_{i,j}(t_s-1)\Bigr) 

[eccentricity]: http://chart.apis.google.com/chart?cht=tx&chl=\epsilon_i=max(d_{ij})

[density]: http://chart.apis.google.com/chart?cht=tx&chl=\mu(t)=\frac{n_m(t)}{[n_u(t)]^2}

[densitytime]: http://chart.apis.google.com/chart?cht=tx&chl=\mu^*(t_1,t_2)=\sum_{t=t_1}^{t_2}{\frac{n_m(t)}{[n_u(t)]^2}}

[local-clustering]: http://chart.apis.google.com/chart?cht=tx&chl=\kappa(i,t_s)=\frac{E_i(t_s)}{k_i(t_s)\cdot(k_i(t_s)-1)}

[lc-time]: http://chart.apis.google.com/chart?cht=tx&chl=\kappa^*(i,t_s)=-ln\Bigl(\frac{E_i(t_s)}{k_i(t_s)\cdot(k_i(t_s)-1)}\Bigr)
