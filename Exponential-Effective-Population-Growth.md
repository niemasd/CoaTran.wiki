Let <img src="https://latex.codecogs.com/gif.latex?N_0"> denote the initial effective population size upon infection, and assume that the effective population size grows exponentially with growth rate <img src="https://latex.codecogs.com/gif.latex?g">such that the effective population size at time <img src="https://latex.codecogs.com/gif.latex?t"> after infection is <img src="https://latex.codecogs.com/gif.latex?N_0\exp\left(gt\right)">, meaning the effective population size <img src="https://latex.codecogs.com/gif.latex?t"> time in the past would be <img src="https://latex.codecogs.com/gif.latex?f(t)=N_0\exp\left(-g\left(t-t_0\right)\right)">

FIX EVERYTHING BELOW THIS BASED ON MY UPDATED f(t)!!!

# Intensity Function — *I*(*t*)

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}I(t)&=\int_{0}^{t}{\frac{1}{f(s)}}ds\\&=\int_{0}^{t}{\frac{1}{N_0\exp\left(gs\right)}}ds\\&=\frac{1}{N_0}\int_{0}^{t}{\exp\left(-gs\right)}ds\\&=\frac{1-\exp\left(-gt\right)}{gN_0}\end{align*}">

# Cumulative Density Function (CDF) — *P*(*t*)

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}P(t)&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(I\left(t_0\right)-I\left(t_0+t\right)\right)\right)\\&=1-\exp\left(\frac{N\left(N-1\right)}{2}\left(\frac{1-\exp\left(-gt_0\right)}{gN_0}-\frac{1-\exp\left(-g\left(t_0+t\right)\right)}{gN_0}\right)\right)\\&=1-\exp\left(\frac{N\left(N-1\right)}{2gN_0}\left(\exp\left(-g\left(t_0+t\right)\right)-\exp\left(-gt_0\right)\right)\right)\\&=1-\exp\left(\frac{N\left(N-1\right)}{2gN_0}\left(\exp\left(-gt_0\right)\exp\left(-gt\right)-\exp\left(-gt_0\right)\right)\right)\\&=1-\exp\left(\frac{N\left(N-1\right)}{2gN_0}\exp\left(-gt_0\right)\left(\exp\left(-gt\right)-1\right)\right)\end{align*}">

# Inverse CDF — *t*(*P*)

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}P(t)&=1-\exp\left(\frac{N\left(N-1\right)}{2gN_0}\exp\left(-gt_0\right)\left(\exp\left(-gt\right)-1\right)\right)\\\exp\left(\frac{N\left(N-1\right)}{2gN_0}\exp\left(-gt_0\right)\left(\exp\left(-gt\right)-1\right)\right)&=1-P\\\frac{N\left(N-1\right)}{2gN_0}\exp\left(-gt_0\right)\left(\exp\left(-gt\right)-1\right)&=\ln\left(1-P\right)\\\exp\left(-gt\right)-1&=\frac{2gN_0}{N\left(N-1\right)}\exp\left(gt_0\right)\ln\left(1-P\right)\\\exp\left(-gt\right)&=\frac{2gN_0}{N\left(N-1\right)}\exp\left(gt_0\right)\ln\left(1-P\right)+1\\-gt&=\ln\left(\frac{2gN_0}{N\left(N-1\right)}\exp\left(gt_0\right)\ln\left(1-P\right)+1\right)\\t(P)&=-\frac{1}{g}\ln\left(\frac{2gN_0}{N\left(N-1\right)}\exp\left(gt_0\right)\ln\left(1-P\right)+1\right)\end{align*}">