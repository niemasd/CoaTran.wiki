The [non-homogeneous Poisson process](https://en.wikipedia.org/wiki/Poisson_point_process#Inhomogeneous_Poisson_point_process) (NHPP) is a generalization of Poisson point process, but instead of having a constant rate <img src="https://latex.codecogs.com/gif.latex?\lambda"> over time, we have an arbitrary rate function <img src="https://latex.codecogs.com/gif.latex?\lambda(t)">.

# NHPP Arrival Time Properties
The PDF of the arrival time of an NHPP is <img src="https://latex.codecogs.com/gif.latex?p(t)=\lambda(t)\exp\left(-\int_{x=0}^{t}{\lambda(x)}\right)">.

The CDF of the arrival time of an NHPP is <img src="https://latex.codecogs.com/gif.latex?P(t)=1-\exp\left(-\int_{x=0}^{t}{\lambda(x)}\right)">.