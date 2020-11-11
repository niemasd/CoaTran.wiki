THIS MIGHT BE HELPFUL: https://github.com/beast-dev/beast-mcmc/blob/f62cf395998ce1cd0538412177a13e672f96e9ac/src/dr/evolution/coalescent/ExponentialBSPGrowth.java#L38

THIS MIGHT HELP PUT THAT INTO CONTEXT: https://github.com/beast-dev/beast-mcmc/blob/master/src/dr/evolution/coalescent/CoalescentSimulator.java#L146

Let <img src="https://latex.codecogs.com/gif.latex?N_0"> denote the initial effective population size at the time of infection <img src="https://latex.codecogs.com/gif.latex?\tau_I">, and assume that the effective population size grows exponentially with growth rate <img src="https://latex.codecogs.com/gif.latex?r"> such that the effective population size at current time <img src="https://latex.codecogs.com/gif.latex?\tau"> (i.e., time <img src="https://latex.codecogs.com/gif.latex?\tau-\tau_I"> after infection) is <img src="https://latex.codecogs.com/gif.latex?S(\tau)=N_0\exp\left(r\left(\tau-\tau_I\right)\right)">.

# Cumulative Density Function (CDF) — *P*(*t*)
Remember that the current time is <img src="https://latex.codecogs.com/gif.latex?\tau">, and <img src="https://latex.codecogs.com/gif.latex?t\le\tau-\tau_I"> is backward time from <img src="https://latex.codecogs.com/gif.latex?\tau">. Thus, the effective population size at time <img src="https://latex.codecogs.com/gif.latex?t"> is <img src="https://latex.codecogs.com/gif.latex?N_0\exp\left(r\left(\tau-\tau_I-t\right)\right)">. The CDF of the next arrival time is as follows:

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}P(t)&=1-\exp\left(-\int_{x=0}^{t}{\frac{N\left(N-1\right)}{2N_0\exp\left(r\left(\tau-\tau_I-x\right)\right)}}\right)\\&=1-\exp\left(-\frac{N\left(N-1\right)}{2N_0}\int_{x=0}^{t}{\exp\left(r\left(x+\tau_I-\tau\right)\right)}\right)\end{align*}">

TODO

# I THINK EVERYTHING BELOW NEEDS TO BE FIXED. NEED TO READ GRIFFITHS & TAVARE (1994)!!!

Thus, the effective population size function is <img src="https://latex.codecogs.com/gif.latex?f(t)=N_0\exp\left(r\left(t_I-t\right)\right)">.

# Intensity Function — *I*(*t*)

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}I(t)&=\int_{0}^{t}{\frac{1}{f(s)}}ds\\&=\int_{0}^{t}{\frac{1}{N_0\exp\left(r\left(t_I-s\right)\right)}}ds\\&=\frac{1}{N_0}\int_{0}^{t}{\frac{1}{\exp\left(rt_I-rs\right)}}ds\\&=\frac{1}{N_0\exp\left(rt_I\right)}\int_{0}^{t}{\exp\left(rs\right)}\\&=\frac{\exp\left(rt\right)-1}{rN_0\exp\left(rt_I\right)}\end{align*}">

# Cumulative Density Function (CDF) — *P*(*t*)

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}P(t)&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\right)\\&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(\left(\frac{\exp\left(rt_0\right)-1}{rN_0\exp\left(rt_I\right)}\right)-\left(\frac{\exp\left(r\left(t_0+t\right)\right)-1}{rN_0\exp\left(rt_I\right)}\right)\right)\right)\\&=1-\exp\left(\frac{N\left(N-1\right)\exp\left(r\left(t_0-t_I\right)\right)\left(1-\exp\left(rt\right)\right)}{2rN_0}\right)\end{align*}">

# Inverse CDF — *t*(*P*)

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}P(t)&=1-\exp\left(\frac{N\left(N-1\right)\exp\left(r\left(t_0-t_I\right)\right)\left(1-\exp\left(rt\right)\right)}{2rN_0}\right)\\\exp\left(\frac{N\left(N-1\right)\exp\left(r\left(t_0-t_I\right)\right)\left(1-\exp\left(rt\right)\right)}{2rN_0}\right)&=1-P\\\frac{N\left(N-1\right)\exp\left(r\left(t_0-t_I\right)\right)\left(1-\exp\left(rt\right)\right)}{2rN_0}&=\ln\left(1-P\right)\\\1-\exp\left(rt\right)&=\frac{2rN_0\ln\left(1-P\right)}{N\left(N-1\right)\exp\left(r\left(t_0-t_I\right)\right)}\\\exp\left(rt\right)&=1-\frac{2rN_0\ln\left(1-P\right)}{N\left(N-1\right)\exp\left(r\left(t_0-t_I\right)\right)}\\rt&=\ln\left(1-\frac{2rN_0\ln\left(1-P\right)}{N\left(N-1\right)\exp\left(r\left(t_0-t_I\right)\right)}\right)\\t\left(P\right)&=\frac{1}{r}\ln\left(1-\frac{2rN_0\ln\left(1-P\right)}{N\left(N-1\right)\exp\left(r\left(t_0-t_I\right)\right)}\right)\end{align*}">