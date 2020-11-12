Let <img src="https://latex.codecogs.com/gif.latex?S_0"> denote the initial effective population size at the time of infection <img src="https://latex.codecogs.com/gif.latex?\tau_I">, and assume that the effective population size grows exponentially with growth rate <img src="https://latex.codecogs.com/gif.latex?r"> such that the effective population size at current time <img src="https://latex.codecogs.com/gif.latex?\tau"> (i.e., time <img src="https://latex.codecogs.com/gif.latex?\tau-\tau_I"> after infection) is <img src="https://latex.codecogs.com/gif.latex?S(\tau)=S_0\exp\left(r\left(\tau-\tau_I\right)\right)">.

# Unconstrained Coalescence 
**NEED TO FIX**

## Cumulative Density Function (CDF) — *P*(*t*)
Remember that the current time is <img src="https://latex.codecogs.com/gif.latex?\tau">, and <img src="https://latex.codecogs.com/gif.latex?t\le\tau-\tau_I"> is backward time from <img src="https://latex.codecogs.com/gif.latex?\tau">. Thus, the effective population size at time <img src="https://latex.codecogs.com/gif.latex?t"> is <img src="https://latex.codecogs.com/gif.latex?S_0\exp\left(r\left(\tau-\tau_I-t\right)\right)">. The CDF of the next arrival time is as follows:

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}P(t)&=1-\exp\left(-\int_{x=0}^{t}{\frac{N\left(N-1\right)}{2S_0\exp\left(r\left(\tau-\tau_I-x\right)\right)}}\right)\\&=1-\exp\left(-\frac{N\left(N-1\right)}{2S_0}\int_{x=0}^{t}{\exp\left(r\left(x+\tau_I-\tau\right)\right)}\right)\\&=1-\exp\left(-\frac{N\left(N-1\right)}{2S_0}\cdot\frac{\exp\left(r\left(\tau_I-\tau\right)\right)}{r}\exp\left(rt-1\right)\right)\\&=1-\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(t+\tau_I-\tau\right)-1\right)}{2rS_0}\right)\end{align*}">

## Inverse CDF — *t*(*P*)

<img src="https://latex.codecogs.com/gif.latex?t(P)=\frac{r\left(\tau-\tau_I\right)-\ln\left(\frac{N(1-N)}{2erS_0\ln\left(1-P\right)}\right)}{r}">

# Constrained Coalescence
## Cumulative Density Function (CDF) — *P*(*t*|*T*)
<img src="https://latex.codecogs.com/gif.latex?P(t|T)=\frac{1-\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(t+\tau_I-\tau\right)-1\right)}{2rS_0}\right)}{1-\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(T+\tau_I-\tau\right)-1\right)}{2rS_0}\right)}">

## Inverse CDF — *t*(*P*|*T*)
<img src="https://latex.codecogs.com/gif.latex?\begin{align*}P&=\frac{1-\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(t+\tau_I-\tau\right)-1\right)}{2rS_0}\right)}{1-\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(T+\tau_I-\tau\right)-1\right)}{2rS_0}\right)}\\P\left(1-\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(T+\tau_I-\tau\right)-1\right)}{2rS_0}\right)\right)&=1-\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(t+\tau_I-\tau\right)-1\right)}{2rS_0}\right)\\\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(t+\tau_I-\tau\right)-1\right)}{2rS_0}\right)&=1-P\left(1-\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(T+\tau_I-\tau\right)-1\right)}{2rS_0}\right)\right)\\-\frac{N\left(N-1\right)\exp\left(r\left(t+\tau_I-\tau\right)-1\right)}{2rS_0}&=\ln\left(1-P\left(1-\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(T+\tau_I-\tau\right)-1\right)}{2rS_0}\right)\right)\right)\\\end{align*}">

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}\exp\left(r\left(t+\tau_I-\tau\right)-1\right)&=-\frac{2rS_0\ln\left(1-P\left(1-\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(T+\tau_I-\tau\right)-1\right)}{2rS_0}\right)\right)\right)}{N\left(N-1\right)}\\r\left(t+\tau_I-\tau\right)-1&=\ln\left(-\frac{2rS_0\ln\left(1-P\left(1-\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(T+\tau_I-\tau\right)-1\right)}{2rS_0}\right)\right)\right)}{N\left(N-1\right)}\right)\\r\left(t+\tau_I-\tau\right)&=\ln\left(-\frac{2rS_0\ln\left(1-P\left(1-\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(T+\tau_I-\tau\right)-1\right)}{2rS_0}\right)\right)\right)}{N\left(N-1\right)}\right)+1\\t+\tau_I-\tau&=\frac{\ln\left(-\frac{2rS_0\ln\left(1-P\left(1-\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(T+\tau_I-\tau\right)-1\right)}{2rS_0}\right)\right)\right)}{N\left(N-1\right)}\right)+1}{r}\end{align*}">

<img src="https://latex.codecogs.com/gif.latex?t(P|T)=\frac{\ln\left(-\frac{2rS_0\ln\left(1-P\left(1-\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(T+\tau_I-\tau\right)-1\right)}{2rS_0}\right)\right)\right)}{N\left(N-1\right)}\right)+1}{r}+\tau-\tau_I">