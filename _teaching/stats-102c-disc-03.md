---
title: "Box–Muller, Cholesky, and Importance Sampling"
collection: teaching
permalink: /teaching/stats-102c/disc-3/
date: 2026-10-16
month_only: false
course: "STATS 102C"
discussion: 3
source: /files/stats-102c/stats102c_disc03.Rmd
description: "Discussion notes for STATS 102C at UCLA: Box–Muller, Cholesky, and Importance Sampling."
---

*STATS 102C, Discussion 3.* [Download the R Markdown file](/files/stats-102c/stats102c_disc03.Rmd)

Recall that so far we've discussed a few methods for sampling from complicated distributions. We assume we can sample from $$U(0,1)$$ and we can use that to sample from other distributions. We have discussed the following methods:

- Inverse CDF method
- Rejection sampling

To review briefly, the inverse CDF method allows us to sample from distributions which have a closed form CDF by inverting the CDF. Rejection sampling allows us to sample from distributions which are bounded by a simpler distribution that we can sample from. The efficiency of rejection sampling depends on how well the simpler distribution bounds the target distribution.

Compositional methods allow us to expand this universe to a few more distributions. Importance sampling is broader and allows us to sample from distributions that are not necessarily easy to sample from directly.

### Compositional Methods: Box-Muller Transform and Change of Variables

The Box-Muller transform allows us to sample from a standard normal distribution using two independent uniform random variables. The transform is given by:

$$
Z_1 = \sqrt{-2 \ln U_1} \cos(2\pi U_2), Z_2 = \sqrt{-2 \ln U_1} \sin(2\pi U_2)
$$

where $$U_1$$ and $$U_2$$ are independent random variables uniformly distributed on $$(0,1)$$. The resulting $$Z_1$$ and $$Z_2$$ (where $$Z_2 = \sqrt{-2 \ln U_1} \sin(2\pi U_2)$$) are independent standard normal random variables.

Box-Muller is not so important on its own, but it is important for thinking more deeply about change of variables. You may recall from a probability class that if $$X$$ is a random variable with density $$f_X(x)$$ and $$Y = g(X)$$ is a transformation of $$X$$, then the density of $$Y$$ can be found using the change of variables formula:

$$
f_Y(y) = f_X(g^{-1}(y)) \left| \frac{dg^{-1}(y)}{dy} \right|
$$

In multiple dimensions, if $$\mathbf{X}$$ is a random vector with density $$f_{\mathbf{X}}(\mathbf{x})$$ and $$\mathbf{Y} = g(\mathbf{X})$$ is a transformation of $$\mathbf{X}$$, then the density of $$\mathbf{Y}$$ can be found using the multivariate change of variables formula:

$$
f_{\mathbf{Y}}(\mathbf{y}) = f_{\mathbf{X}}(g^{-1}(\mathbf{y})) \left| \det \left( \frac{\partial g^{-1}(\mathbf{y})}{\partial \mathbf{y}} \right) \right|
$$

where $$\frac{\partial g^{-1}(\mathbf{y})}{\partial \mathbf{y}}$$ is the Jacobian matrix of the inverse transformation.

Now let's see how we can use change of variables to sample from a distribution that is not easy to sample from directly via Box-Muller. Let $$\theta \sim U(0, 2\pi)$$ and $$V \sim \text{Exp}(\frac12)$$ and let $$\theta \perp V$$. Let $$X = \sqrt{V} \cos(\theta)$$ and $$Y = \sqrt{V} \sin(\theta)$$. Defined this way, we can relate $$(X,Y)$$ to $$(V,\theta)$$ via the transformation:

$$
g(v,\theta) = (\sqrt{v} \cos(\theta), \sqrt{v} \sin(\theta)) = (x,y)
$$

Then $$(X,Y)$$ has a standard bivariate normal distribution via the following derivation:

$$
f(x,y) = f_{V,\theta}(v,\theta) \left| \det \left( \frac{\partial (v,\theta)}{\partial (x,y)} \right) \right|
$$

where $$v = x^2 + y^2$$ and $$\theta = \tan^{-1}(y/x)$$. The Jacobian determinant is given by:

$$
\left| \det \left( \frac{\partial (v,\theta)}{\partial (x,y)} \right) \right| = 2
$$

Finally, thanks to the independence of $$V$$ and $$\theta$$, we have:

$$
f_{V,\theta}(v,\theta) = f_V(v) f_\theta(\theta) = \frac12 e^{-v/2} \cdot \frac{1}{2\pi} = \frac{1}{4\pi} e^{-v/2}
$$

which gives us the standard bivariate normal density:

$$
f(x,y) = \frac{1}{4\pi} e^{-(x^2 + y^2)/2} \cdot 2 = \frac{1}{2\pi} e^{-(x^2 + y^2)/2}
$$

We can observe this working in the following code snippet, where we sample from $$U(0, 2\pi)$$ and $$\text{Exp}(\frac12)$$ and then transform to get samples from the standard bivariate normal distribution.

```r
set.seed(123)
n_samples <- 10000
# Sample from U(0, 2pi) and Exp(1/2) via inverse CDF trick
u <- runif(n_samples)
theta <- 2 * pi * u
v <- -2 * log(runif(n_samples)) # Inverse CDF of Exp(1/2)

# Transform to get samples from standard bivariate normal
x <- sqrt(v) * cos(theta)
y <- sqrt(v) * sin(theta)

# Plot the samples
plot(x, y, pch = 20, col = rgb(0, 0, 1, 0.5), main = "Samples from Standard Bivariate Normal", xlab = "X", ylab = "Y", asp = 1)
```

![Plot from the R code above](/images/stats-102c/disc03-unnamed-chunk-1-1.png)

### Compositional Methods - Bivariate Normal and Cholesky Decomposition

We can also use compositional methods to sample from a bivariate normal distribution with a given mean vector and covariance matrix. Let $$\mathbf{X} \sim N(\boldsymbol{\mu}, \Sigma)$$, where $$\boldsymbol{\mu}$$ is the mean vector and $$\Sigma$$ is the covariance matrix. We can use the Cholesky decomposition of $$\Sigma$$ to transform standard normal samples into samples from the desired bivariate normal distribution.

Start with standard normal samples $$\mathbf{Z} \sim N(\mathbf{0}, I)$$, where $$I$$ is the identity matrix. Then we can obtain samples from $$\mathbf{X}$$ using the transformation:

$$
\mathbf{X} = \boldsymbol{\mu} + L \mathbf{Z}
$$

where $$L$$ is the lower triangular matrix obtained from the Cholesky decomposition of $$\Sigma$$, i.e., $$\Sigma = LL^T$$.

For a bivariate normal distribution with mean vector $$\boldsymbol{\mu} = \begin{pmatrix} \mu_1 \\ \mu_2 \end{pmatrix}$$ and covariance matrix $$\Sigma = \begin{pmatrix} \sigma_1^2 & \rho \sigma_1 \sigma_2 \\ \rho \sigma_1 \sigma_2 & \sigma_2^2 \end{pmatrix}$$, we can sample as follows:

```r
set.seed(456)
n_samples <- 10000
mu <- c(1, 2)
sigma1 <- 1
sigma2 <- 2
rho <- 0.5
# Covariance matrix
Sigma <- matrix(c(sigma1^2, rho * sigma1 * sigma2, rho * sigma1 * sigma2, sigma2^2), nrow = 2)
# Cholesky decomposition (chol() returns the upper triangle, so we transpose it below)
L <- chol(Sigma)

# Sample from standard normal
Z <- matrix(rnorm(2 * n_samples), nrow = 2)
# Transform to get samples from bivariate normal
X <- mu + t(L) %*% Z

# Plot the samples
plot(X[1, ], X[2, ], pch = 20, col = rgb(1, 0, 0, 0.5), main = "Samples from Bivariate Normal Distribution", xlab = "X1", ylab = "X2", asp = 1)
```

![Plot from the R code above](/images/stats-102c/disc03-unnamed-chunk-2-1.png)

Computing Cholesky decomposition is a powerful tool for sampling from multivariate normal distributions, and it can be extended to higher dimensions as well.

### Importance Sampling

Like rejection sampling, importance sampling is a method for estimating properties of a distribution when direct sampling is difficult. The idea is to sample from an easier distribution and then weight the samples to account for the difference between the target and proposal distributions.

Let's say we want to use $${N}(2, 1)$$ as the trial distribution $$g(x)$$ to estimate

$$
\mu = \int_0^5 \exp\left[-0.5(x-2)^2 - 0.1\,|\cos(2x)|\right] \mathrm{d}x
$$

by importance sampling. We'll generate 1000 samples to estimate $$\hat\mu$$ and compute its standard deviation.

#### Step 1: Write the integral as an expectation

Importance sampling starts from a density $$f$$ and a function $$h$$, and estimates $$E_f[h(X)]$$. This problem gives a bare integral, so we first put it in that form.

Let $$k(x) = \exp\left[-0.5(x-2)^2 - 0.1\vert \cos(2x)\vert \right]$$. Take $$f$$ to be the $$\text{Unif}(0, 5)$$ density:

$$
\mu = \int_0^5 k(x)\,\mathrm{d}x = 5 \int_0^5 k(x) \cdot \frac{1}{5}\,\mathrm{d}x = E_f[h(X)],
$$

where $$f(x) = \frac{1}{5} \text{ on } D = [0, 5], h(x) = 5k(x)$$.

#### Step 2: Why not just sample uniformly?

```r
k <- function(x) exp(-0.5 * (x - 2)^2 - 0.1 * abs(cos(2 * x)))

curve(k(x), 0, 5, lwd = 2, las = 1, ylab = "", xlim = c(-1, 6))
curve(dnorm(x, 2, 1) * sqrt(2 * pi), add = TRUE, lty = 2, col = "blue", lwd = 2)
abline(v = c(0, 5), col = "gray")
legend("topright", c("k(x)", expression(sqrt(2*pi) %.% g(x))),
       lty = 1:2, col = c("black", "blue"), lwd = 2, inset = 0.02)
```

![Plot from the R code above](/images/stats-102c/disc03-plot-integrand-1.png)

The integrand is essentially a $${N}(2,1)$$ bump with a small wiggle. Uniform sampling wastes draws near 0 and 5, where $$k(x)$$ is small. A trial distribution shaped like $$k(x)$$ should do better.

#### Step 3: Check that $$g$$ is a valid trial distribution

1. **Support:** $$g(x) > 0$$ for all $$x \in \mathbb{R}$$, which contains $$D = [0, 5]$$.
2. **Sampleable:** we can draw from $${N}(2, 1)$$ with inverse-CDF or `rnorm`.

Note that $$g$$'s support is *larger* than $$D$$. Draws outside $$[0, 5]$$ are allowed, but since $$f(x) = 0$$ there, they receive weight 0.

#### Step 4: Importance weights

$$
w(x) = \frac{f(x)}{g(x)} = \frac{\frac{1}{5}\, I(0 \le x \le 5)}{\frac{1}{\sqrt{2\pi}} e^{-(x-2)^2/2}}
= \frac{\sqrt{2\pi}}{5}\, e^{(x-2)^2/2}\, I(0 \le x \le 5).
$$

Multiplying by $$h(x) = 5k(x)$$, the Gaussian factor cancels:

$$
w(x)h(x) = \sqrt{2\pi}\, \exp\left[-0.1|\cos(2x)|\right] I(0 \le x \le 5).
$$

The importance sampling estimator is

$$
\hat\mu = \frac{1}{n}\sum_{i=1}^n w(X^{(i)})\, h(X^{(i)}), \qquad X^{(i)} \overset{\text{iid}}{\sim} \mathcal{N}(2, 1).
$$

#### Step 5: Compute $$\hat\mu$$ and its standard deviation

The variance of $$\hat\mu$$ is estimated by:

$$
v_n = \frac{1}{n^2}\sum_{i=1}^n \left[w(X^{(i)})h(X^{(i)}) - \hat\mu\right]^2,
\qquad \widehat{\text{SD}}(\hat\mu) = \sqrt{v_n}.
$$

```r
set.seed(9999) # for reproducibility
n <- 1000

# Generate n points from g = N(2, 1)
X <- rnorm(n, mean = 2, sd = 1)

# Indicator for the support of f
inD <- (X >= 0 & X <= 5)

# Importance weights w = f / g (zero outside [0, 5])
W <- (1 / 5) / dnorm(X, mean = 2, sd = 1) * inD

# h(X) = 5 * k(X)
hX <- 5 * k(X)

# Importance sampling estimate
mu_hat <- mean(W * hX)

# Standard deviation of mu_hat
v_n <- sum((W * hX - mu_hat)^2) / n^2
sd_hat <- sqrt(v_n)

c(mu_hat = mu_hat, sd = sd_hat)
```

```
##     mu_hat         sd 
## 2.30298589 0.01091437
```

**Sanity checks.**

```r
# Mean of the importance weights should be close to 1
mean(W)
```

```
## [1] 0.9605251
```

```r
# Proportion of draws falling outside [0, 5]
mean(!inD)
```

```
## [1] 0.021
```

```r
# "True" value by numerical integration
integrate(k, 0, 5)
```

```
## 2.296976 with absolute error < 0.00016
```

#### Step 6: How good is this? Compare to uniform sampling

```r
set.seed(9999)
U <- runif(n, 0, 5)
hU <- 5 * k(U)                       # importance weights are all 1 here
mu_unif <- mean(hU)
sd_unif <- sqrt(sum((hU - mu_unif)^2) / n^2)

rbind(importance = c(estimate = mu_hat, sd = sd_hat),
      uniform    = c(estimate = mu_unif, sd = sd_unif))
```

```
##            estimate         sd
## importance 2.302986 0.01091437
## uniform    2.250928 0.04969006
```

#### Discussion

- **Why is the SD so small?** After the cancellation in Step 4, $$w(x)h(x) = \sqrt{2\pi}\,e^{-0.1\vert \cos 2x\vert }$$ on $$[0, 5]$$, which only ranges between about 2.27 and 2.51. Most of the remaining variability comes from the roughly 2.4% of draws that land outside $$[0, 5]$$ and contribute 0. The trial distribution is nearly proportional to the integrand, which is the ideal case.
- **SD of $$\hat\mu$$ vs. SD of the summands.** The problem asks for the standard deviation of the *estimator* $$\hat\mu$$, which is $$\sqrt{v_n}$$ and shrinks like $$1/\sqrt{n}$$. This is not `sd(W * hX)`, which is the spread of the individual terms.
- **Common mistakes.**
  - Forgetting the indicator, so draws outside $$[0, 5]$$ are counted. This estimates the integral over all of $$\mathbb{R}$$, which is slightly larger.
  - Dropping the $$1/5$$ in $$f$$ (or the 5 in $$h$$). The two cancel in $$w \cdot h$$, but `mean(W)` will no longer be near 1.
