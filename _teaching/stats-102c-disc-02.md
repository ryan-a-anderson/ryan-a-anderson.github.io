---
title: "Inverse CDF Method and Rejection Sampling"
collection: teaching
permalink: /teaching/stats-102c/disc-2/
date: 2026-10-09
month_only: false
course: "STATS 102C"
discussion: 2
source: /files/stats-102c/stats102c_disc02.Rmd
description: "Discussion notes for STATS 102C at UCLA: Inverse CDF Method and Rejection Sampling."
---

*STATS 102C, Discussion 2.* [Download the R Markdown file](/files/stats-102c/stats102c_disc02.Rmd)

So far, we have talked about the problem of sampling from different distributions. 

Bayesian statistics provides us a nice way of doing so - if we have a prior distribution and a likelihood function, we can use Bayes' theorem to get a posterior distribution. When the prior is conjugate to the likelihood, the posterior becomes a nice closed form distribution. 

However, when the prior is not conjugate to the likelihood, we may not have a closed form posterior distribution. In this case, we can use sampling methods to approximate the posterior distribution.

Remember to start that the only axiom we have is that we can always sample from $$U[0,1]$$. Everything else follows from that!

### Inverse CDF Trick

The inverse CDF trick is a method for generating random samples from a given probability distribution using its cumulative distribution function (CDF). The idea is to use the fact that if $$U$$ is a uniform random variable on the interval $$[0, 1]$$, then the random variable $$X = F^{-1}(U)$$ has the desired distribution, where $$F^{-1}$$ is the inverse of the CDF of the target distribution.

Recall that a random variable $$X$$ distributed according to a law $$f$$ has a probability density function $$f(x)$$. The cumulative distribution function (CDF) $$F(x)$$ is defined as:

$$
F(x) = P(X \leq x) = \int_{-\infty}^{x} f(t) dt.
$$

The goal with inverse CDF trick is to now set $$U = F(X)$$ and solve for $$X$$. How do we get $$F^{-1}(U)$$? Let's define it carefully via:

$$
F^{-1}(u) = \min \{ x : F(x) \geq u \}, u \in (0,1).
$$

We want to prove the statement: for $$X \sim f$$ with CDF $$F$$ and $$U \sim U[0,1]$$, we have $$F^{-1}(U) \sim f$$. That is easy to see --- since $$U\sim U[0,1]$$, then $$\forall x \in \mathbb{R}$$

$$
P(F^{-1}(U) \leq x) = P(\min\{t : F(t) \geq U \} \leq x) = P(U \leq F(x)) = F(x).
$$

Let's see some examples:

#### $$U[a,b]$$
How do we sample from $$U[a,b]$$? Try the inverse CDF trick. If $$X \sim U[a,b]$$, then $$f(x) = \frac{1}{b-a}$$ for $$x \in [a,b]$$ and $$0$$ otherwise. The CDF is:

$$
F(x) = \begin{cases}
0 & x < a \\
\frac{x-a}{b-a} & a \leq x \leq b \\
1 & x > b
\end{cases}
$$

Let's set $$U = F(X)$$ and solve for $$X$$. We have:

$$
U = \frac{X-a}{b-a} \implies X = U(b-a) + a.
$$

Now we sample $$U \sim U[0,1]$$ and set $$X = U(b-a) + a$$. This gives us a sample from $$U[a,b]$$. Below we do it for $$U[2,5]$$.

```r
set.seed(1215)
u <- runif(1000)
a <- 2
b <- 5
x <- u * (b - a) + a
hist(x, breaks = 30, main = "Histogram of Samples from U[2, 5]", xlab = "x", col = "lightblue")
```

![Plot from the R code above](/images/stats-102c/disc02-unnamed-chunk-1-1.png)

Note this is identical to `runif(1000, min = 2, max = 5)`.

```r
set.seed(1215)
u <- runif(1000,min = 2, max = 5)
hist(u, breaks = 30, main = "Histogram of Samples from U[2, 5]", xlab = "x", col = "lightblue")
```

![Plot from the R code above](/images/stats-102c/disc02-unnamed-chunk-2-1.png)

#### Exponential Distribution

How do we sample from an exponential distribution? Let $$X \sim \text{Exp}(\lambda)$$, then $$f(x) = \lambda e^{-\lambda x}$$ for $$x \geq 0$$ and $$0$$ otherwise. The CDF is:

$$
F(x) = \begin{cases}
0 & x < 0 \\
1 - e^{-\lambda x} & x \geq 0
\end{cases}
$$

Set $$U = F(X)$$ and solve for $$X$$. We have:

$$
U = 1 - e^{-\lambda X} \to e^{-\lambda X} = 1 - U \to -\lambda X = \ln(1 - U) \to X = -\frac{1}{\lambda} \ln(1 - U).
$$

Let's try it out for $$\lambda = 2$$.

```r
set.seed(1215)
lambda <- 2
u <- runif(1000)
x <- -log(1 - u) / lambda
hist(x, breaks = 30, main = "Histogram of Samples from Exp(2)", xlab = "x", col = "lightgreen")
```

![Plot from the R code above](/images/stats-102c/disc02-unnamed-chunk-3-1.png)

#### Discrete Distributions

Let $$X$$ be a random variable with density $$P(X = 1) = 0.2, P(X=2) = 0.5, P(X=3) = 0.3$$. CDF of $$X$$ $$F(X) = P(X \leq x)$$ is discontinuous --- can we still do inverse CDF trick?

Yes! Set $$U = F(X)$$ and solve for $$X$$. Then $$F^{-1}(0 \leq u \leq 0.2) = 1$$, $$F^{-1}(0.2 < u \leq 0.7) = 2$$, and $$F^{-1}(0.7 < u \leq 1) = 3$$.

Let's check it out: 

```r
u <- runif(1000)
x <- ifelse(u <= 0.2, 1, ifelse(u <= 0.7, 2, 3))
table(x) / length(x)
```

```
## x
##     1     2     3 
## 0.207 0.495 0.298
```

### Other Transformations and Compositions

There are other easy tricks to help with sampling distributions that are tricky. For example, the Chi-square distribution is a squared standard normal distribution. So if $$Z \sim N(0,1)$$, then $$X = Z^2 \sim \chi^2_1$$. It is also a Gamma distribution with shape parameter $$k = 1/2$$ and scale parameter $$\theta = 2$$.

```r
chi_sq_og <- rchisq(1000, df = 1)
hist(chi_sq_og, breaks = 30, main = "Histogram of Samples from Chi-Square Distribution", xlab = "x", col = "lightcoral")
```

![Plot from the R code above](/images/stats-102c/disc02-unnamed-chunk-5-1.png)

```r
chi_sq_z <- rnorm(1000)^2
hist(chi_sq_z, breaks = 30, main = "Histogram of Samples from Chi-Square Distribution", xlab = "x", col = "lightcoral")
```

![Plot from the R code above](/images/stats-102c/disc02-unnamed-chunk-5-2.png)

```r
chi_sq_gamma <- rgamma(1000, shape = 1/2, scale = 2)
hist(chi_sq_gamma, breaks = 30, main = "Histogram of Samples from Chi-Square Distribution", xlab = "x", col = "lightcoral")
```

![Plot from the R code above](/images/stats-102c/disc02-unnamed-chunk-5-3.png)

Also an $$F$$-distribution is a ratio of two independent Chi-square random variables, each divided by its degrees of freedom. 

### Rejection Sampling

Inverse CDF trick and other transformations are great, if we know of closed form analytical expressions for the CDF or if there exist transformations between laws that are easy to compute. But what about when you don't have either?

In this case we have to use clever methods to sample from distributions. One such clever method is rejection sampling.

The accept-reject algorithm works as follows: for any distribution $$f(x)$$ with support on $$[a,b]$$ that is bounded by $$M$$, we can sample from $$f(x)$$ by sampling from a uniform distribution on $$[a,b]$$ and accepting the sample with probability proportional to $$f(x)$$. 

1. Generate $$X \sim U[a,b]$$ and compute $$r = \frac{f(X)}{M}$$.
2. Generate $$U \sim U[0,1]$$.
3. If $$U \leq r$$, accept $$X$$; otherwise, reject $$X$$ and go back to step 1.

A common example is sampling from a Beta distribution using rejection sampling. The Beta distribution has density function:

$$
f(x) = \frac{x^{\alpha - 1} (1 - x)^{\beta - 1}}{B(\alpha, \beta)}, \quad 0 < x < 1,
$$

When $$\alpha,\beta$$ are not integers, the Beta distribution does not have a closed form CDF. However, we can use rejection sampling to sample from it.

```r
set.seed(1215)
alpha <- 2
beta <- 5
f <- function(x) {
  ifelse(x < 0 | x > 1, 0, (x^( alpha - 1) * (1 - x)^(beta - 1)) / beta(alpha, beta))
}
M <- 2.5 # just above the maximum f(0.2) = 2.46, at x = (alpha - 1) / (alpha + beta - 2) = 0.2
n_samples <- 1000
samples <- numeric(n_samples)
total_tries <- 0
for (i in 1:n_samples) {
  repeat {
    x <- runif(1)
    u <- runif(1)
    total_tries <- total_tries + 1
    if (u <= f(x) / M) break # accept; otherwise reject and try again
  }
  samples[i] <- x
}
hist(samples, breaks = 30, main = "Histogram of Samples from Beta(2, 5)", xlab = "x", col = "lightblue")
```

![Plot from the R code above](/images/stats-102c/disc02-unnamed-chunk-6-1.png)

```r
total_tries
```

```
## [1] 2482
```
