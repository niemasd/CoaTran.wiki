Test $x$. Test $$x$$.

$$x$$

If we have a probability distribution with a CDF of <img src="https://latex.codecogs.com/gif.latex?P(x)"> and thus an inverse CDF of <img src="https://latex.codecogs.com/gif.latex?x(P)">, we can use [inverse transform sampling](https://en.wikipedia.org/wiki/Inverse_transform_sampling) to sample from the probability distribution distribution. Basically, we can do the following:
1. Sample a value <img src="https://latex.codecogs.com/gif.latex?P"> uniformly from the range <img src="https://latex.codecogs.com/gif.latex?\left[0,1\right]">
2. Compute <img src="https://latex.codecogs.com/gif.latex?x(P)"> by plugging <img src="https://latex.codecogs.com/gif.latex?P"> into the inverse CDF function
3. The resulting value <img src="https://latex.codecogs.com/gif.latex?x(P)"> is a sample from our probability distribution