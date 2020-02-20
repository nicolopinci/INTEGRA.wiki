The measures that have been implemented and presented in this tool rely on the mathematical formulas presented in this section. Some measures have been computed for the soccer datasets, while others have been implemented for the social network datasets. However, since both the datasets represent a network that evolves over time, it is possible to use all the formulas for both scenarios.

## Heat maps
It is possible to compute several kinds of heat maps. An example is the radix tridimensional heatmap, where in the soccer dataset the peaks indicate an higher presence of players in the corresponding area:

![Radix tridimensional HM](https://raw.githubusercontent.com/nicolopinci/INTEGRA/master/images/radixHM.png "Radix tridimensional HM")

## Amortized degree

![amortized]

## Activity peaks
![activitypeaks]

also over a period of time:

![aptime]

## Eccentricity

![eccentricity]

![Eccentricity GVR](https://raw.githubusercontent.com/nicolopinci/INTEGRA/master/images/eccentricity.png "Eccentricity GVR")


## Density

For a specific moment:

![density]

and through a time interval:

![densitytime]

## Local clustering

For a specific moment:

![local-clustering]

and through a time interval:

![lc-time]


[amortized]: http://chart.apis.google.com/chart?cht=tx&chl=\delta(i,t_s)=k\cdot\delta(i,t_s-1)\sum_{j=0}^{n_{u}}a_{i,j}(t_s)

[activitypeaks]: http://chart.apis.google.com/chart?cht=tx&chl=\rho(i,t_s)=\sum_{j=0}^{n_{u}}a_{i,j}(t_s)-\sum_{j=0}^{n_{u}}a_{i,j}(t_s-1)

[aptime]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_\gamma(i,\tau,b,r)=\sum_{t_s=b\lfloor{\frac{\tau}{r}}\rfloor}^{(b%2B1)\lfloor{\frac{\tau}{r}}\rfloor}\Bigl(\sum_{j=0}^{n_{u}}a_{i,j}(t_s)-\sum_{j=0}^{n_{u}}a_{i,j}(t_s-1)\Bigr) 

[eccentricity]: http://chart.apis.google.com/chart?cht=tx&chl=\epsilon_i=max(d_{ij})

[density]: http://chart.apis.google.com/chart?cht=tx&chl=\mu(t)=\frac{n_m(t)}{[n_u(t)]^2}

[densitytime]: http://chart.apis.google.com/chart?cht=tx&chl=\mu^*(t_1,t_2)=\sum_{t=t_1}^{t_2}{\frac{n_m(t)}{[n_u(t)]^2}}

[local-clustering]: http://chart.apis.google.com/chart?cht=tx&chl=\kappa(i,t_s)=\frac{E_i(t_s)}{k_i(t_s)\cdot(k_i(t_s)-1)}

[lc-time]: http://chart.apis.google.com/chart?cht=tx&chl=\kappa^*(i,t_s)=-ln\Bigl(\frac{E_i(t_s)}{k_i(t_s)\cdot(k_i(t_s)-1)}\Bigr)
