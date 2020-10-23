Let <img src="https://latex.codecogs.com/gif.latex?f(t)=C"> denote the constant effective population size. The intensity function would be the following:

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}I(t)&=\int_{0}^{t}{\frac{1}{f(s)}}ds\\&=\int_{0}^{t}{\frac{1}{C}}ds\\&=\frac{t}{C}\end{align*}">

Therefore, the CDF would be the following:

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}P(t)&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\right)\\&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(\frac{t_0}{C}-\frac{t_0+t}{C}\right)\right)\\&=1-\exp\left(\frac{-tN\left(N-1\right)}{2C}\right)\end{align*}">

Given that an exponential random variable with rate <img src="https://latex.codecogs.com/gif.latex?\lambda"> has CDF <img src="https://latex.codecogs.com/gif.latex?P(t)=1-\exp\left(-\lambda%20t\right)">, this is just an exponential random variable with rate <img src="https://latex.codecogs.com/gif.latex?\lambda=\frac{N\left(N-1\right)}{2C}">.