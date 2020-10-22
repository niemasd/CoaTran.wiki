Much of this content was obtained from the [excellent write-up by Matthew Hall](https://github.com/olli0601/PANGEA.HIV.sim/blob/master/man/VirusTreeSimulator_maths.pdf).

# General Coalescent Function
Let <img src="https://latex.codecogs.com/gif.latex?f\colon\mathbb{R}\rightarrow\left[0,\infty\right)"> denote a function such that <img src="https://latex.codecogs.com/gif.latex?f(t)"> is the effective population size at time <img src="https://latex.codecogs.com/gif.latex?t">, where the timescale of <img src="https://latex.codecogs.com/gif.latex?t"> is in backwards time. Let <img src="https://latex.codecogs.com/gif.latex?I\colon\mathbb{R}\rightarrow\left[0,\infty\right)"> denote a function such that <img src="https://latex.codecogs.com/gif.latex?I(t)=\int_{0}^{t}{\frac{1}{f(s)}}ds"> is the intensity function, and suppose <img src="https://latex.codecogs.com/gif.latex?I"> has a calculable inverse <img src="https://latex.codecogs.com/gif.latex?I^{-1}\colon\left[0,\infty\right)\rightarrow\mathbb{R}">.

## Probability Density Function (PDF)
If there are <img src="https://latex.codecogs.com/gif.latex?N"> lineages at time <img src="https://latex.codecogs.com/gif.latex?t_0">, then the probability density function for the time until the first coalescence is the following:

<img src="https://latex.codecogs.com/gif.latex?%5Cbegin%7Balign%2A%7Dp%28t%29%26%3D%5Cfrac%7BN%5Cleft%28N-1%5Cright%29%7D%7B2f%5Cleft%28t_0%2Bt%5Cright%29%7D%5Cexp%5Cleft%28-%5Cint_%7Bt_0%7D%5E%7Bt_0%2Bt%7D%7B%5Cfrac%7BN%5Cleft%28N-1%5Cright%29%7D%7B2f%28s%29%7D%7Dds%5Cright%29%5C%5C%26%3D%5Cfrac%7BN%5Cleft%28N-1%5Cright%29%7D%7B2f%5Cleft%28t_0%2Bt%5Cright%29%7D%5Cexp%5Cleft%28%5Cfrac%7BN%5Cleft%28N-1%5Cright%29%7D%7B2%7D%5Cleft%28I%5Cleft%28t_0%5Cright%29-I%5Cleft%28t_0%2Bt%5Cright%29%5Cright%29%5Cright%29%5Cend%7Balign%2A%7D">

## Cumulative Density Function (CDF)
The cumulative density function is the following:

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}P(t)&=\int_{0}^{t}{\frac{N\left(N-1\right)}{2f\left(t_0+r\right)}\exp\left(-\int_{t_0}^{t_0+r}{\frac{N\left(N-1\right)}{2f(s)}ds}\right)}dr\\&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\right)\end{align*}">

# Inverse Transform Sampling
If we have a probability distribution with a CDF of <img src="https://latex.codecogs.com/gif.latex?P(x)"> and thus an inverse CDF of <img src="https://latex.codecogs.com/gif.latex?x(P)">, we can use [inverse transform sampling](https://en.wikipedia.org/wiki/Inverse_transform_sampling) to sample from the probability distribution distribution. Basically, we can do the following:
1. Sample a value <img src="https://latex.codecogs.com/gif.latex?P"> uniformly from the range <img src="https://latex.codecogs.com/gif.latex?\left[0,1\right]">
2. Compute <img src="https://latex.codecogs.com/gif.latex?x(P)"> by plugging <img src="https://latex.codecogs.com/gif.latex?P"> into the inverse CDF function
3. The resulting value <img src="https://latex.codecogs.com/gif.latex?x(P)"> is a sample from our probability distribution

# Constrained Coalescence
Suppose that we know that all lineages must coalesce before time <img src="https://latex.codecogs.com/gif.latex?T"> (e.g. if <img src="https://latex.codecogs.com/gif.latex?T"> is the known time of infection of an individual, and we assume transmission is a complete bottleneck).

## Cumulative Density Function (CDF)
If we condition <img src="https://latex.codecogs.com/gif.latex?P"> on this, the CDF becomes the following:

<img src="https://latex.codecogs.com/gif.latex?P(t|T)=\begin{cases}\frac{1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\right)}{1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(T\right)\right)\right)}&\text{if}~t%3CT-t_0\\1&\text{otherwise}\end{cases}">

## Sampling
A sample from this distribution can be taken by sampling a value <img src="https://latex.codecogs.com/gif.latex?U"> from the uniform distribution on <img src="https://latex.codecogs.com/gif.latex?\left[0,1\right]">, and then solving <img src="https://latex.codecogs.com/gif.latex?P(t)=U"> for <img src="https://latex.codecogs.com/gif.latex?t">. If <img src="https://latex.codecogs.com/gif.latex?D=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I(T)\right)\right)">:

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}U&=\frac{1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\right)}{D}\\UD&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\right)\\\ln\left(1-UD\right)&=\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\\I\left(t_0\right)-\frac{2}{N\left(N-1\right)}\ln\left(1-UD\right)&=I\left(t_0+t\right)\\I^{-1}\left(I\left(t_0\right)-\frac{2}{N\left(N-1\right)}\ln\left(1-UD\right)\right)&=t_0+t\\I^{-1}\left(I\left(t_0\right)-\frac{2}{N\left(N-1\right)}\ln\left(1-UD\right)\right)-t_0&=t\end{align*}">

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