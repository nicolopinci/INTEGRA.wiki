The measures that have been implemented and presented in this tool rely on mathematical formulas, that describe measures. This section introduces some examples of measures.

## Amortized degree

![amortized]

## Activity peaks
![activitypeaks]

also over a period of time:

![aptime]

## Eccentricity

![eccentricity]






[amortized]: http://chart.apis.google.com/chart?cht=tx&chl=\delta(i,t_s)=k\cdot\delta(i,t_s-1)\sum_{j=0}^{n_{u}}a_{i,j}(t_s)

[activitypeaks]: http://chart.apis.google.com/chart?cht=tx&chl=\rho(i,t_s)=\sum_{j=0}^{n_{u}}a_{i,j}(t_s)-\sum_{j=0}^{n_{u}}a_{i,j}(t_s-1)

[aptime]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_\gamma(i,\tau,b,r)=\sum_{t_s=b\lfloor{\frac{\tau}{r}}\rfloor}^{(b+1)\lfloor{\frac{\tau}{r}}\rfloor}\Bigl(\sum_{j=0}^{n_{u}}a_{i,j}(t_s)-\sum_{j=0}^{n_{u}}a_{i,j}(t_s-1)\Bigr) 

[eccentricity]: http://chart.apis.google.com/chart?cht=tx&chl=\epsilon_i=max(d_{ij})