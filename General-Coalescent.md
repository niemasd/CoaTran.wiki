# General Coalescent in BEAST
Much of this content was obtained from the [excellent write-up by Matthew Hall](https://github.com/olli0601/PANGEA.HIV.sim/blob/master/man/VirusTreeSimulator_maths.pdf).

Let <img src="https://latex.codecogs.com/gif.latex?f\colon\mathbb{R}\rightarrow\left[0,\infty\right)"> denote a function such that <img src="https://latex.codecogs.com/gif.latex?f(t)"> is the effective population size at time <img src="https://latex.codecogs.com/gif.latex?t">, where the timescale of <img src="https://latex.codecogs.com/gif.latex?t"> is in backwards time. Let <img src="https://latex.codecogs.com/gif.latex?I\colon\mathbb{R}\rightarrow\left[0,\infty\right)"> denote a function such that <img src="https://latex.codecogs.com/gif.latex?I(t)=\int_{0}^{t}{\frac{1}{f(s)}}ds"> is the intensity function, and suppose <img src="https://latex.codecogs.com/gif.latex?I"> has a calculable inverse <img src="https://latex.codecogs.com/gif.latex?I^{-1}\colon\left[0,\infty\right)\rightarrow\mathbb{R}">.

## Probability Density Function (PDF)
If there are <img src="https://latex.codecogs.com/gif.latex?N"> lineages at time <img src="https://latex.codecogs.com/gif.latex?t_0">, then the probability density function for the time until the first coalescence is the following:

<img src="https://latex.codecogs.com/gif.latex?%5Cbegin%7Balign%2A%7Dp%28t%29%26%3D%5Cfrac%7BN%5Cleft%28N-1%5Cright%29%7D%7B2f%5Cleft%28t_0%2Bt%5Cright%29%7D%5Cexp%5Cleft%28-%5Cint_%7Bt_0%7D%5E%7Bt_0%2Bt%7D%7B%5Cfrac%7BN%5Cleft%28N-1%5Cright%29%7D%7B2f%28s%29%7D%7Dds%5Cright%29%5C%5C%26%3D%5Cfrac%7BN%5Cleft%28N-1%5Cright%29%7D%7B2f%5Cleft%28t_0%2Bt%5Cright%29%7D%5Cexp%5Cleft%28%5Cfrac%7BN%5Cleft%28N-1%5Cright%29%7D%7B2%7D%5Cleft%28I%5Cleft%28t_0%5Cright%29-I%5Cleft%28t_0%2Bt%5Cright%29%5Cright%29%5Cright%29%5Cend%7Balign%2A%7D">

## Cumulative Density Function (CDF)
The cumulative density function is the following:

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}P(t)&=\int_{0}^{t}{\frac{N\left(N-1\right)}{2f\left(t_0+r\right)}\exp\left(-\int_{t_0}^{t_0+r}{\frac{N\left(N-1\right)}{2f(s)}ds}\right)}dr\\&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\right)\end{align*}">

# General Coalescent as Independent Poisson Processes
If we have <img src="https://latex.codecogs.com/gif.latex?N"> lineages, we can imagine the coalescence of a single pair of lineages <img src="https://latex.codecogs.com/gif.latex?i,j"> as a Poisson process