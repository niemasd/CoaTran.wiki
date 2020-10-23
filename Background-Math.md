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