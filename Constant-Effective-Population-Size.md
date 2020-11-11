Let <img src="https://latex.codecogs.com/gif.latex?f(t)=C"> denote the constant effective population size.

# Intensity Function — *I*(*t*)

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}I(t)&=\int_{0}^{t}{\frac{1}{f(s)}}ds\\&=\int_{0}^{t}{\frac{1}{C}}ds\\&=\frac{t}{C}\end{align*}">

# Unconstrained Coalescence
## Cumulative Density Function (CDF) — *P*(*t*)

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}P(t)&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\right)\\&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(\frac{t_0}{C}-\frac{t_0+t}{C}\right)\right)\\&=1-\exp\left(\frac{-tN\left(N-1\right)}{2C}\right)\end{align*}">

Given that an exponential random variable with rate <img src="https://latex.codecogs.com/gif.latex?\lambda"> has CDF <img src="https://latex.codecogs.com/gif.latex?P(t)=1-\exp\left(-\lambda%20t\right)">, this is just an exponential random variable with rate <img src="https://latex.codecogs.com/gif.latex?\lambda=\frac{N\left(N-1\right)}{2C}">.

### Thinking of each pair of lineages as a separate Poisson process
Equivalently, there are <img src="https://latex.codecogs.com/gif.latex?\binom{N}{2}"> possible pairs of lineages to coalesce. We can imagine the process "lineages <img src="https://latex.codecogs.com/gif.latex?i"> and <img src="https://latex.codecogs.com/gif.latex?j"> coalesce" as a Poisson process with rate <img src="https://latex.codecogs.com/gif.latex?\frac{1}{C}">, meaning the time at which lineages <img src="https://latex.codecogs.com/gif.latex?i"> and <img src="https://latex.codecogs.com/gif.latex?j"> coalesce is an exponential random variable with rate <img src="https://latex.codecogs.com/gif.latex?\frac{1}{C}">. The next coalescent event is simply the first of these <img src="https://latex.codecogs.com/gif.latex?\binom{N}{2}"> Poisson processes to arrive, meaning the time of the next coalescent event is the minimum of these <img src="https://latex.codecogs.com/gif.latex?\binom{N}{2}"> identically-distributed exponential random variables, each with rate <img src="https://latex.codecogs.com/gif.latex?\frac{1}{C}">, which is an exponential random variable with rate <img src="https://latex.codecogs.com/gif.latex?\lambda=\frac{N\left(N-1\right)}{2C}">.

# Constrained Coalescence
The time of the next coalescent event is an exponential random variable with rate <img src="https://latex.codecogs.com/gif.latex?\lambda=\frac{N\left(N-1\right)}{2C}">. If we knew that coalescence must happen before time <img src="https://latex.codecogs.com/gif.latex?T">, the result would simply be a truncated exponential random variable with the same rate. The CDF would thus be the following:

<img src="https://latex.codecogs.com/gif.latex?\lambda=P(t|T)=\frac{1-\exp\left(\frac{-tN\left(N-1\right)}{2C}\right)}{1-\exp\left(\frac{-TN\left(N-1\right)}{2C}\right)}">