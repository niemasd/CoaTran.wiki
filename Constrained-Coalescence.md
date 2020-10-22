Suppose that we know that all lineages must coalesce before time <img src="https://latex.codecogs.com/gif.latex?T"> (e.g. if <img src="https://latex.codecogs.com/gif.latex?T"> is the known time of infection of an individual, and we assume transmission is a complete bottleneck).

# Cumulative Density Function (CDF)
If we condition <img src="https://latex.codecogs.com/gif.latex?P"> on this, the CDF becomes the following:

<img src="https://latex.codecogs.com/gif.latex?P(t|T)=\begin{cases}\frac{1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\right)}{1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(T\right)\right)\right)}&\text{if}~t%3CT-t_0\\1&\text{otherwise}\end{cases}">

# Sampling
A sample from this distribution can be taken by sampling a value <img src="https://latex.codecogs.com/gif.latex?U"> from the uniform distribution on <img src="https://latex.codecogs.com/gif.latex?\left[0,1\right]">, and then solving <img src="https://latex.codecogs.com/gif.latex?P(t)=U"> for <img src="https://latex.codecogs.com/gif.latex?t">. If <img src="https://latex.codecogs.com/gif.latex?D=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I(T)\right)\right)">:

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}U&=\frac{1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\right)}{D}\\UD&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\right)\\\ln\left(1-UD\right)&=\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\\I\left(t_0\right)-\frac{2}{N\left(N-1\right)}\ln\left(1-UD\right)&=I\left(t_0+t\right)\\I^{-1}\left(I\left(t_0\right)-\frac{2}{N\left(N-1\right)}\ln\left(1-UD\right)\right)&=t_0+t\\I^{-1}\left(I\left(t_0\right)-\frac{2}{N\left(N-1\right)}\ln\left(1-UD\right)\right)-t_0&=t\end{align*}">