# Exponential Distribution Notes
The exponential distribution is the probability distribution of the time between events in a Poisson point process with rate <img src="https://latex.codecogs.com/gif.latex?\lambda">.

## Exponential Distribution Properties
The mean of the exponential distribution is <img src="https://latex.codecogs.com/gif.latex?\frac{1}{\lambda}">, the median of the exponential distribution is <img src="https://latex.codecogs.com/gif.latex?\frac{\ln\left(2\right)}{\lambda}">, and the variance of the exponential distribution is <img src="https://latex.codecogs.com/gif.latex?\frac{1}{\lambda^2}">.

The PDF of the exponential distribution is <img src="https://latex.codecogs.com/gif.latex?p(t)=\lambda\exp\left(-\lambda%20t\right)">.

The CDF of the exponential distribution is <img src="https://latex.codecogs.com/gif.latex?P(t)=1-\exp\left(-\lambda%20t\right)">.

The inverse CDF of the exponential distribution is <img src="https://latex.codecogs.com/gif.latex?t(P)=-\frac{\ln(1-P)}{\lambda}">.

## Truncated Exponential Distribution
Normally, the exponential distribution can have values in the range <img src="https://latex.codecogs.com/gif.latex?\left[0,\infty\right)">. What if we wanted to truncate the distribution at <img src="https://latex.codecogs.com/gif.latex?t">, i.e., sample values from an exponential distribution with rate <img src="https://latex.codecogs.com/gif.latex?\lambda"> but disregarding samples outside of the range <img src="https://latex.codecogs.com/gif.latex?\left[0,T\right]"> for some constant <img src="https://latex.codecogs.com/gif.latex?T">? The CDF of the truncated exponential distribution is the following:

<img src="https://latex.codecogs.com/gif.latex?P(t|T)=\begin{cases}\frac{P(t)}{P(T)}=\frac{1-\exp\left(-\lambda t\right)}{1-\exp\left(-\lambda T\right)}&\text{if}~t<T\\0&\text{otherwise}\end{cases}">

The inverse CDF of the truncated exponential distribution is the following:

<img src="https://latex.codecogs.com/gif.latex?t(P)=-\frac{\ln\left(1-P\left(1-\exp\left(-\lambda%20T\right)\right)\right)}{\lambda}">

# Constant Effective Population Size
Let <img src="https://latex.codecogs.com/gif.latex?f(t)=C"> denote the constant effective population size. The intensity function would be the following:

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}I(t)&=\int_{0}^{t}{\frac{1}{f(s)}}ds\\&=\int_{0}^{t}{\frac{1}{C}}ds\\&=\frac{t}{C}\end{align*}">

Therefore, the CDF would be the following:

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}P(t)&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\right)\\&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(\frac{t_0}{C}-\frac{t_0+t}{C}\right)\right)\\&=1-\exp\left(\frac{-tN\left(N-1\right)}{2C}\right)\end{align*}">

Given that an exponential random variable with rate <img src="https://latex.codecogs.com/gif.latex?\lambda"> has CDF <img src="https://latex.codecogs.com/gif.latex?P(t)=1-\exp\left(-\lambda%20t\right)">, this is just an exponential random variable with rate <img src="https://latex.codecogs.com/gif.latex?\lambda=\frac{N\left(N-1\right)}{2C}">.

# Exponential Effective Population Growth
Let <img src="https://latex.codecogs.com/gif.latex?N_0"> denote the initial effective population size upon infection, and assume that the effective population size grows exponentially with growth rate <img src="https://latex.codecogs.com/gif.latex?g">such that the effective population size at time <img src="https://latex.codecogs.com/gif.latex?t"> after infection is <img src="https://latex.codecogs.com/gif.latex?f(t)=N_0\exp\left(gt\right)">. The intensity function would be the following:

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}I(t)&=\int_{0}^{t}{\frac{1}{f(s)}}ds\\&=\int_{0}^{t}{\frac{1}{N_0\exp\left(gs\right)}}ds\\&=\frac{1}{N_0}\int_{0}^{t}{\exp\left(-gs\right)}ds\\&=\frac{1-\exp\left(-gt\right)}{gN_0}\end{align*}">

Therefore, the CDF would be the following:

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}P(t)&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\right)\\&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(\frac{1-\exp\left(-gt_0\right)}{gN_0}-\frac{1-\exp\left(-g\left(t_0+t\right)\right)}{gN_0}\right)\right)\\&=1-\exp\left(\frac{N\left(N-1\right)}{2gN_0}\left(\exp\left(-g\left(t_0+t\right)\right)-\exp\left(-gt_0\right)\right)\right)\\&=\text{TODO}\end{align*}">