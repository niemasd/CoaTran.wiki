The exponential distribution is the probability distribution of the time between events in a Poisson point process with rate <img src="https://latex.codecogs.com/gif.latex?\lambda">.

# Exponential Distribution Properties
The mean of the exponential distribution is <img src="https://latex.codecogs.com/gif.latex?\frac{1}{\lambda}">, the median of the exponential distribution is <img src="https://latex.codecogs.com/gif.latex?\frac{\ln\left(2\right)}{\lambda}">, and the variance of the exponential distribution is <img src="https://latex.codecogs.com/gif.latex?\frac{1}{\lambda^2}">.

The PDF of the exponential distribution is <img src="https://latex.codecogs.com/gif.latex?p(t)=\lambda\exp\left(-\lambda%20t\right)">.

The CDF of the exponential distribution is <img src="https://latex.codecogs.com/gif.latex?P(t)=1-\exp\left(-\lambda%20t\right)">.

The inverse CDF of the exponential distribution is <img src="https://latex.codecogs.com/gif.latex?t(P)=-\frac{\ln(1-P)}{\lambda}">.

The minimum of <img src="https://latex.codecogs.com/gif.latex?n"> exponential random variables with rates <img src="https://latex.codecogs.com/gif.latex?\lambda_1,\lambda_2,\ldots,\lambda_n"> is an exponential random variable with rate <img src="https://latex.codecogs.com/gif.latex?\sum_{i=1}^{n}{\lambda_i}">, and the probability that exponential random variable <img src="https://latex.codecogs.com/gif.latex?j\in\left[%201\ldots%20n\right]"> achieved that minimum is <img src="https://latex.codecogs.com/gif.latex?\frac{\lambda_j}{\sum_{i=1}^{n}{\lambda_i}}">.

The minimum of <img src="https://latex.codecogs.com/gif.latex?n"> identically-distributed exponential random variables with rate <img src="https://latex.codecogs.com/gif.latex?\lambda"> is an exponential random variable with rate <img src="https://latex.codecogs.com/gif.latex?\sum_{i=1}^{n}{\lambda}=n\lambda">, and the probability that exponential random variable <img src="https://latex.codecogs.com/gif.latex?j\in\left[%201\ldots%20n\right]"> achieved that minimum is <img src="https://latex.codecogs.com/gif.latex?\frac{\lambda}{n\lambda}=\frac{1}{n}">.

# Truncated Exponential Distribution
Normally, the exponential distribution can have values in the range <img src="https://latex.codecogs.com/gif.latex?\left[0,\infty\right)">. What if we wanted to truncate the distribution at <img src="https://latex.codecogs.com/gif.latex?t">, i.e., sample values from an exponential distribution with rate <img src="https://latex.codecogs.com/gif.latex?\lambda"> but disregarding samples outside of the range <img src="https://latex.codecogs.com/gif.latex?\left[0,T\right]"> for some constant <img src="https://latex.codecogs.com/gif.latex?T">? The CDF of the truncated exponential distribution is the following:

<img src="https://latex.codecogs.com/gif.latex?P(t|T)=\begin{cases}\frac{P(t)}{P(T)}=\frac{1-\exp\left(-\lambda t\right)}{1-\exp\left(-\lambda T\right)}&\text{if}~t<T\\0&\text{otherwise}\end{cases}">

The inverse CDF of the truncated exponential distribution is the following:

<img src="https://latex.codecogs.com/gif.latex?t(P)=-\frac{\ln\left(1-P\left(1-\exp\left(-\lambda%20T\right)\right)\right)}{\lambda}">