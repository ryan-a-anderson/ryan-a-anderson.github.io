---
title: "Metropolis–Hastings and Detailed Balance"
collection: teaching
permalink: /teaching/stats-102c/disc-8/
date: 2026-11-20
month_only: false
course: "STATS 102C"
discussion: 8
source: /files/stats-102c/stats102c_disc08.Rmd
description: "Discussion notes for STATS 102C at UCLA: Metropolis–Hastings and Detailed Balance."
---

*STATS 102C, Discussion 8.* [Download the R Markdown file](/files/stats-102c/stats102c_disc08.Rmd)

In this note we'll outline how we develop the Metropolis-Hastings algorithm for sampling from arbitrary distributions from our knowledge of Markov chains. Discussion 11 covers Gibbs sampling, which is a special case of Metropolis-Hastings that allows for sampling from multivariate distributions by breaking them down into simpler distributions.

### Continuous State Space Markov Chains

The first step in developing the Metropolis-Hastings algorithm is to think about continuous state space Markov chains. We're familiar with discrete state space Markov chains, where we have a finite or countable number of states and transition probabilities between them. In continuous state space Markov chains, the state space is uncountably infinite, and we describe transitions using probability density functions instead of transition matrices.

In a discrete state space Markov chain, we have:

- a transition matrix $$P$$ where $$P(i,j)$$ gives the probability of transitioning from state i to state j.
- &#8203;$$P_{ij} = P(X_{t+1} = j \vert  X_t = i)$$ --- so transition matrices encode conditional probabilities. 
- the evolution of a distribution at time $$t$$ by multiplying by the transition matrix: $$p_{t+1} = p_t P$$
- the stationary distribution $$\pi$$ as a vector that satisfies $$\pi P = \pi$$

In a continuous state space Markov chain, we have: 

- a transition density function $$p(x,y)$$ that gives the probability density of transitioning from state x to state y.  
- &#8203;$$p(x,y) = p(X_{t+1} = y \vert  X_t = x)$$ --- so transition densities encode conditional densities.
- the evolution of the chain using integral equations. Specifically, if $$p_t(x)$$ is the probability density function of the state at time t, then we have:

  $$
  p_{t+1}(y) = \int p(x,y) p_t(x) dx
  $$

- the stationary distribution $$\pi(x)$$ as a function that satisfies:

  $$
  \pi(y) = \int p(x,y) \pi(x) dx
  $$

This is the *global balance* condition for continuous state space Markov chains. It states that the stationary distribution $$\pi(y)$$ is equal to the integral of the transition density $$p(x,y)$$ weighted by the stationary distribution $$\pi(x)$$ over all possible states $$x$$.

The goal of MCMC methods is to construct a Markov chain whose stationary distribution is the target distribution we want to sample from. We are in effect asking for given a target distribution $$\pi(x)$$, can we construct a transition density $$p(x,y)$$ such that $$\pi$$ satisfies global balance with respect to $$p$$? If we can do this, then we can simulate the Markov chain and after a long enough time, the samples we obtain will be approximately distributed according to $$\pi(x)$$. 

### Designing a Transition Density with Metropolis-Hastings

To find a transition density $$p(x,y)$$ that satisfies global balance with respect to a target distribution $$\pi(x)$$, we can use the Metropolis-Hastings algorithm. The idea is to propose a new state $$y$$ given the current state $$x$$ using a proposal distribution $$q(y\vert x)$$, and then accept or reject this proposal based on an acceptance probability that ensures the chain has the desired stationary distribution.

Metropolis-Hastings turns out to be a sort of rejection sampling algorithm, where we propose a new state and then accept or reject it based on how well it fits the target distribution. The acceptance probability is given by:

$$
\alpha(x,y) = \min\left(1, \frac{\pi(y)}{\pi(x)} \frac{q(x|y)}{q(y|x)}\right)
$$

The Metropolis-Hastings algorithm works as follows:

1. Start with an initial random state $$x_0$$.
2. For each iteration $$t$$:
   - Propose a new state $$y$$ from the proposal distribution $$q(y\vert x_t)$$.
   - Compute the acceptance probability $$\alpha(x_t, y)$$.
   - Generate a uniform random number $$u \sim U(0,1)$$.
   - If $$u < \alpha(x_t, y)$$, accept the proposal and set $$x_{t+1} = y$$. Otherwise, reject the proposal and set $$x_{t+1} = x_t$$.

The proposal in step 2 is analogous in the discrete time case to sampling from the transition matrix $$P$$ - i.e. for $$X_t = x$$, we sample $$X_{t+1}$$ from the distribution $$P(x, \cdot)$$.

If the proposal distribution $$q(y\vert x)$$ is symmetric, meaning $$q(y\vert x) = q(x\vert y)$$, then the acceptance probability simplifies to:

$$
\alpha(x,y) = \min\left(1, \frac{\pi(y)}{\pi(x)}\right)
$$

#### Example: random complicated density

Let's try to sample from the density

$$
q(x) = \frac{1}{Z_q} \exp(-x^2) (2 + \sin(5x) + \sin(2x))
$$

Below we plot what this looks like:

```r
target <- function(x) {
  exp(-x^2) * (2 + sin(5 * x) + sin(2 * x))
}
normalizing_constant <- integrate(target, lower = -Inf, upper = Inf)$value 

plot(function(x) target(x) / normalizing_constant, from = -4, to = 4, n = 1000, main = "Target Density", ylab = "Density", xlab = "x")
```

![Plot from the R code above](/images/stats-102c/disc08-unnamed-chunk-1-1.png)

Let's use a normal proposal distribution with mean equal to the current state and standard deviation 1. This means that we propose new states that are close to the current state, which is a common choice in Metropolis-Hastings. Note that because the proposal distribution is symmetric, this simplifies to Metropolis sampling.

```r
target <- function(x) {
  exp(-x^2) * (2 + sin(5 * x) + sin(2 * x))
}
x_0 <- 0
n_samples <- 10000
samples <- list()
samples[[1]] <- list(x_0,TRUE)

for(t in 2:n_samples) {
  x_curr <- samples[[t - 1]][[1]]
  y_proposed <- rnorm(1, mean = x_curr, sd = 1.0)
  
  # Compute acceptance probability
  alpha <- min(1, target(y_proposed) / target(x_curr))
  
  # Accept or reject the proposal
  if (runif(1) < alpha) {
    samples[[t]] <- list(y_proposed,TRUE)
  } else {
    samples[[t]] <- list(x_curr,FALSE)
  }
}

samples_df <- data.frame(x = sapply(samples, function(s) s[[1]]), accepted = sapply(samples, function(s) s[[2]]))
samples_df$accepted <- as.factor(samples_df$accepted)
samples_df[1:10, ]
```

```
##             x accepted
## 1   0.0000000     TRUE
## 2   0.1805229     TRUE
## 3   0.2818150     TRUE
## 4   0.2818150    FALSE
## 5   0.0745640     TRUE
## 6   0.0745640    FALSE
## 7   0.0745640    FALSE
## 8   0.0745640    FALSE
## 9   0.3625993     TRUE
## 10 -0.2646548     TRUE
```

```r
plot(samples_df$x, type = "l", main = "Metropolis-Hastings Samples", xlab = "Iteration", ylab = "Sample Value")
```

![Plot from the R code above](/images/stats-102c/disc08-unnamed-chunk-2-1.png)

```r
plot(density(samples_df$x), main = "Density of Samples", xlab = "x", ylab = "Density")
```

![Plot from the R code above](/images/stats-102c/disc08-unnamed-chunk-2-2.png)

### Detailed Balance Implies Global Balance

Metropolis-Hastings is a bit mysterious in that it works, but why does it work? The key is that the acceptance probability is specifically chosen.

For a general transition kernel it can be the case that $$\pi(y) p(y,x) > \pi(x) p(x,y)$$ --- that is, flows out of $$y$$ to $$x$$ are greater than flows out of $$x$$ to $$y$$. However, if we choose the acceptance probability carefully, then we should be able to balance the flows out of $$y$$ to $$x$$ and out of $$x$$ to $$y$$. Call the change we make to the transition kernel $$r(x,y)$$ --- then we need to choose $$r(x,y)$$ such that

$$
\pi(y) p(y,x) r(y,x) = \pi(x) p(x,y) r(x,y)
$$

This condition, that flows between any two states are balanced, is called *detailed balance*.

It is a critical theorem in the study of Markov chains that **detailed balance implies global balance**. The proof is quick: by detailed balance, we have for any state $$y$$ that

$$
\pi(x)K(x,y) = \pi(y)K(y,x) \\
\int \pi(x)K(x,y) dx = \int \pi(y)K(y,x) dx = \pi(y) \int K(y,x) dx = \pi(y).
$$

### Metropolis-Hastings vs Other Sampling Methods

Key thing to understand about M-H is that because the samples arise from a Markov chain, they are not independent. Let's see how this turns out in sampling $$\text{Exp}(4.4)$$.

Recall that we learned how to sample from $$\text{Exp}(\lambda)$$ using the inverse CDF method. Then we have

```r
n_samples <- 5000
U <- runif(n_samples)
exp_samples <- -log(1 - U) / 4.4
hist(exp_samples, breaks = 50, main = "Histogram of Exp(4.4) Samples", xlab = "x", ylab = "Frequency", freq = FALSE)
# add density curve on top
lines(density(exp_samples), col = "blue", lwd = 2)
```

![Plot from the R code above](/images/stats-102c/disc08-unnamed-chunk-3-1.png)

In M-H we can sample from $$\text{Exp}(4.4)$$ using a normal proposal distribution with mean equal to the current state and standard deviation 0.5. Note that because the proposal distribution is symmetric, this simplifies to Metropolis sampling.

```r
target <- function(x) {
  if (x < 0) return(0)
  4.4 * exp(-4.4 * x)
}
x_0 <- 0
n_samples <- 5000
samples <- list()
samples[[1]] <- list(x_0,TRUE)
for(t in 2:n_samples) {
  x_curr <- samples[[t - 1]][[1]]
  y_proposed <- rnorm(1, mean = x_curr, sd = 0.5)
  
  # Compute acceptance probability
  alpha <- min(1, target(y_proposed) / target(x_curr))
  
  # Accept or reject the proposal
  if (runif(1) < alpha) {
    samples[[t]] <- list(y_proposed,TRUE)
  } else {
    samples[[t]] <- list(x_curr,FALSE)
  }
}

samples_df <- data.frame(x = sapply(samples, function(s) s[[1]]), accepted = sapply(samples, function(s) s[[2]]))
samples_df$accepted <- as.factor(samples_df$accepted)

hist(samples_df$x, breaks = 50, main = "Histogram of M-H Samples", xlab = "x", ylab = "Frequency", freq = FALSE)
lines(density(samples_df$x), col = "blue", lwd = 2)
```

![Plot from the R code above](/images/stats-102c/disc08-unnamed-chunk-4-1.png)

M-H is clearly worse!

We can quantify this by looking at the autocorrelation of the samples. The lag-k autocorrelation of a sequence of samples $$X_1, X_2, \ldots, X_n$$ is defined as

$$
\rho_k = \frac{\text{Cov}(X_t, X_{t+k})}{\text{Var}(X_t)}
$$

The integrated autocorrelation time is defined as

$$
\tau_{\text{int}} = 1 + 2 \sum_{k=1}^{\infty} \rho_k
$$

In general, for a sequence of samples from a Markov chain, the effective sample size is given by $$N_{\text{eff}} = \frac{N}{\tau_{\text{int}}}$$, where $$N$$ is the total number of samples. This means that if the autocorrelation is high, the effective sample size is much smaller than the total number of samples, which can lead to less accurate estimates.

In our example, we estimate the autocorrelation and effective sample size as follows:

```r
# Estimate effective sample size
n_samples <- nrow(samples_df)
rho_k <- acf(samples_df$x, plot = FALSE)$acf[-1]
tau_int <- 1 + 2 * sum(rho_k)
N_eff <- n_samples / tau_int
cat("Estimated effective sample size:", N_eff, "\n")
```

```
## Estimated effective sample size: 437.3603
```
