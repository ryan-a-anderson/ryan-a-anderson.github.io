---
title: "Importance Sampling with Unnormalized Densities"
collection: teaching
permalink: /teaching/stats-102c/disc-4/
date: 2026-10-23
month_only: false
course: "STATS 102C"
discussion: 4
source: /files/stats-102c/stats102c_disc04.Rmd
description: "Discussion notes for STATS 102C at UCLA: Importance Sampling with Unnormalized Densities."
---

*STATS 102C, Discussion 4.* [Download the R Markdown file](/files/stats-102c/stats102c_disc04.Rmd)

I wanted to review a central fact about changing distributions over which you take an expectation that makes importance sampling work. In importance sampling, we're trying to compute an expectation of some function $$h(x)$$ of a random variable $$x$$ with respect to a density $$f$$. Because $$f$$ may be difficult to sample from, we instead sample from a different density $$g$$ and use importance weights to correct for the difference. So we end up with an expectation with respect to $$g$$ instead of $$f$$.

The key fact is that we can write the expectation with respect to $$f$$ in terms of an expectation with respect to $$g$$. The way you convert is precisely by multiplying by the importance weight $$w(x) = f(x)/g(x)$$.

Let $$f$$ be a density and $$h$$ be a function. Then we have:

$$
E_f[h(X)] = \int h(x) f(x) dx = \int h(x) \frac{f(x)}{g(x)} g(x) dx = E_g[h(X) w(X)],
$$

where $$w(x) = f(x)/g(x)$$ is the importance weight. This is the key fact that allows us to sample from a different distribution $$g$$ and still compute expectations with respect to $$f$$.

Finally, because sample means are consistent estimators of expectations, we can estimate $$E_f[h(X)]$$ by sampling from $$g$$ and computing the sample mean of $$h(X) w(X)$$. This means we don't have to evaluate the integral with respect to $$f$$ directly, which may be difficult or impossible. We only need to be able to evaluate $$f(x)$$ and $$g(x)$$ pointwise, which is often much easier.

We discussed unnormalized densities in class. For example, consider the following unnormalized density:

$$
f(x) = \exp(-x^2/2)
$$

This is the unnormalized density of a standard normal distribution. The normalized density would be:

$$
p(x) = \frac{1}{\sqrt{2\pi}} \exp(-x^2/2)
$$

While we can work with unnormalized densities, we often need to normalize them to ensure they integrate to 1. The normalization constant can be computed as:

$$
Z = \int_{-\infty}^{\infty} f(x) dx
$$

If we can compute $$Z$$, we can then obtain the normalized density $$p(x) = f(x)/Z$$. If not, we can still use importance sampling to estimate expectations with respect to the unnormalized density.

We require a normalized trial density $$q(x)$$ for importance sampling. Sample from $$q(x)$$ and compute the importance weights:

$$
w(x) = \frac{f(x)}{q(x)}
$$

Let's see an example of an unnormalized density which is difficult to compute the normalization constant for. Consider the following unnormalized density:

$$
f(x) = \exp(-x^4)
$$

The tails of this distribution are lighter than those of a normal distribution, and the normalization constant $$Z$$ is not easy to compute analytically. It turns out to relate to the gamma function, which is not trivial to compute.

However, we can still use importance sampling to estimate expectations with respect to this distribution.

Let the trial distribution be a standard normal distribution:

$$
q(x) = \frac{1}{\sqrt{2\pi}} \exp(-x^2/2)
$$

Then we can compute the importance weights as:

$$
w(x) = \frac{f(x)}{q(x)} = \frac{\exp (-x^4)}{\frac{1}{\sqrt{2\pi}} \exp(-x^2/2)} = \sqrt{2\pi} \exp(-x^4 + x^2/2)
$$

If we've done this right then the weights should be positive, and their mean should estimate $$Z = \int f(x) dx$$.

```r
# Define the unnormalized density function
f <- function(x) {
  exp(-x^4)
}

# Define the trial density function (standard normal)
q <- function(x) {
  dnorm(x)
}

# Define the importance weights function
w <- function(x) {
  f(x) / q(x)
}

# Sample from the trial distribution
set.seed(123)
n_samples <- 10000
samples <- rnorm(n_samples)
# Compute the importance weights
weights <- w(samples)

# Estimate is sample mean of the weights
estimate <- mean(weights)
estimate
```

```
## [1] 1.813812
```

The variance of the estimate can be computed as:

$$
\text{Var}(\hat{\mu}) = \frac{1}{n} \text{Var}(w)
$$

Let's compute the variance of the estimate:

```r
# Compute the variance of the weights
var_estimate <- var(weights) / n_samples
var_estimate
```

```
## [1] 0.0001052587
```

Let's see how this improves with n_samples:

```r
total_samples <- 200
int_estimates <- numeric(total_samples)
var_estimates <- numeric(total_samples)
for (i in 1:total_samples) {
  samples <- rnorm(i)
  weights <- w(samples)
  estimate <- mean(weights)
  int_estimates[i] <- estimate
  var_estimate <- var(weights) / i
  var_estimates[i] <- var_estimate
}
plot(int_estimates, type = "l", main = "Estimate vs Sample Size", xlab = "Sample Size", ylab = "Estimate")
```

![Plot from the R code above](/images/stats-102c/disc04-unnamed-chunk-3-1.png)

```r
plot(var_estimates, type = "l", main = "Variance of Estimate vs Sample Size", xlab = "Sample Size", ylab = "Variance",ylim=c(0,0.1))
```

![Plot from the R code above](/images/stats-102c/disc04-unnamed-chunk-3-2.png)
