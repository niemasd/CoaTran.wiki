THIS MIGHT BE HELPFUL: https://github.com/beast-dev/beast-mcmc/blob/f62cf395998ce1cd0538412177a13e672f96e9ac/src/dr/evolution/coalescent/ExponentialBSPGrowth.java#L38

THIS MIGHT HELP PUT THAT INTO CONTEXT: https://github.com/beast-dev/beast-mcmc/blob/master/src/dr/evolution/coalescent/CoalescentSimulator.java#L146

Let <img src="https://latex.codecogs.com/gif.latex?S_0"> denote the initial effective population size at the time of infection <img src="https://latex.codecogs.com/gif.latex?\tau_I">, and assume that the effective population size grows exponentially with growth rate <img src="https://latex.codecogs.com/gif.latex?r"> such that the effective population size at current time <img src="https://latex.codecogs.com/gif.latex?\tau"> (i.e., time <img src="https://latex.codecogs.com/gif.latex?\tau-\tau_I"> after infection) is <img src="https://latex.codecogs.com/gif.latex?S(\tau)=S_0\exp\left(r\left(\tau-\tau_I\right)\right)">.

# Cumulative Density Function (CDF) — *P*(*t*)
Remember that the current time is <img src="https://latex.codecogs.com/gif.latex?\tau">, and <img src="https://latex.codecogs.com/gif.latex?t\le\tau-\tau_I"> is backward time from <img src="https://latex.codecogs.com/gif.latex?\tau">. Thus, the effective population size at time <img src="https://latex.codecogs.com/gif.latex?t"> is <img src="https://latex.codecogs.com/gif.latex?S_0\exp\left(r\left(\tau-\tau_I-t\right)\right)">. The CDF of the next arrival time is as follows:

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}P(t)&=1-\exp\left(-\int_{x=0}^{t}{\frac{N\left(N-1\right)}{2S_0\exp\left(r\left(\tau-\tau_I-x\right)\right)}}\right)\\&=1-\exp\left(-\frac{N\left(N-1\right)}{2S_0}\int_{x=0}^{t}{\exp\left(r\left(x+\tau_I-\tau\right)\right)}\right)\\&=1-\exp\left(-\frac{N\left(N-1\right)}{2S_0}\cdot\frac{\exp\left(r\left(\tau_I-\tau\right)\right)}{r}\exp\left(rt-1\right)\right)\\&=1-\exp\left(-\frac{N\left(N-1\right)\exp\left(r\left(\tau_I-\tau\right)\right)}{2rS_0}\exp\left(rt-1\right)\right)\end{align*}">

# Inverse CDF — *t*(*P*)

TODO