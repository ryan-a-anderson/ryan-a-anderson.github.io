---
title: "Convergence of Markov Chains and PageRank"
collection: teaching
permalink: /teaching/stats-102c/disc-7/
date: 2026-11-12
month_only: false
course: "STATS 102C"
discussion: 7
source: /files/stats-102c/stats102c_disc07.Rmd
description: "Discussion notes for STATS 102C at UCLA: Convergence of Markov Chains and PageRank."
---

*STATS 102C, Discussion 7.* [Download the R Markdown file](/files/stats-102c/stats102c_disc07.Rmd)

## Proof of the Convergence of Markov Chains

In this note we'll prove the main limit theorem of Markov chains, namely that under certain conditions, there exists a unique stationary distribution which is also the limiting distribution of the chain.

To start, let's talk about the conditions under which this theorem holds. 

### Properties of Markov Chains 

A Markov chain is said to be **irreducible** if it is possible to get from any state to any other state in a finite number of steps. It is **aperiodic** if the greatest common divisor of the lengths of all possible cycles in the chain is 1. It is **recurrent** if the chain returns to every state with probability 1. In a finite chain, the expected return times are then also finite.

There are lots of asides to consider regarding these properties of Markov chains. Some of them can end up teaching you about the transition matrices associated to these chains. 

#### Detour: Perron-Frobenius and its consequences

For example, take periodicity --- we can use the Perron-Frobenius theorem from linear algebra to understand the relationship between the periodicity of a Markov chain and the eigenvalues of its transition matrix.

Irreducibility of a Markov chain is equivalent to irreducibility of its transition matrix. For any real square nonnegative matrix, we can define irreducibility as the property that, for any pair of indices $$i,j$$, there exists a positive integer $$n$$ such that $$(A^n)_{ij} > 0$$.

A nonnegative square irreducible matrix is periodic with period $$c > 1$$ if there exists some $$k \in [1,n]$$ such that $$\gcd \{ n : (A^n)_{kk} > 0 \} = c$$. If $$c = 1$$, then the matrix is aperiodic.

**Theorem (Perron-Frobenius)**: Let $$A$$ be a nonnegative, irreducible square matrix. Then there exists a unique largest positive eigenvalue $$\lambda^*$$ of $$A$$, called the *Perron-Frobenius eigenvalue*, such that: 

$$
\lambda^* \geq |\lambda_i| \text{ for all other eigenvalues } \lambda_i \text{ of } A.
$$

This Perron-Frobenius eigenvalue satisfies the following properties:

1. &#8203;$$\min_{i} \sum_j A_{ij} \leq \lambda^* \leq \max_{i} \sum_j A_{ij}$$
2. The left and right eigenvectors $$v,w^\top$$ of $$\lambda^*$$ are positive and $$\lambda^*$$ is the only eigenvalue with strictly positive eigenvectors.
3. &#8203;$$\lambda^*$$ has algebraic multiplicity 1.
4. If A is periodic with period $$c > 1$$, then the eigenvalues of $$A$$ which are just as large as $$\lambda^*$$ are given by $$\lambda^*$$ rotated by the $$c$$ roots of unity: $$e^{2\pi i k / c}\lambda^*$$ for $$k = 0,1,\ldots,c-1$$.

*Proof:* We can prove the main idea of Perron-Frobenius by a pretty simple geometric argument. We assume that all entries of $$A$$ are strictly positive: 

1. Consider the unit sphere in $$n$$ dimensions, $$S^{n-1} = \{(x_1, \dots, x_n): \sum_i^n x_i^2 = 1\}$$. 
2. Take the portion of the sphere which has all nonnegative coordinates, so we have $$X = S^{n-1} \cap \mathbb{R}^n_+$$. This set $$X$$ is closed and bounded. 
3. Now take a positive $$n \times n$$ matrix $$A$$ --- since $$A$$ is positive, it defines a continuous map from $$X$$ to itself by $$T(v) = Av/\vert Av\vert $$. 
4. By Brouwer's fixed point theorem, there exists a fixed point $$v^*$$ such that $$T(v^*) = v^*$$. This means that $$Av^* = \lambda^* v^*$$ for some $$\lambda^* > 0$$, which turns out to be the Perron-Frobenius eigenvalue we were looking for. 
5. It remains to be shown that no other eigenvalue is larger in absolute value. Let $$Aw = \mu w$$ be any other eigenvalue and eigenvector. 
6. If we take the absolute value of that equation componentwise, we get

   $$
   |\mu| |w|_i = |\mu w|_i = |\sum_j A_{ij}w_j| \leq \sum_j |A_{ij}||w_j| = \sum_j A_{ij}|w_j| = (A|w|)_j
   $$

7. We also get this if we take $$A^\top$$ instead of $$A$$ --- therefore there's a left eigenvector $$u^*$$ with eigenvalue $$\gamma^*$$ which is strictly positive ($$A^\top u^* = \gamma^* u^*$$). But calculate $$u^{*\top} A v^* = \lambda^* u^{*\top} v^*$$ and $$u^{*\top} A v^* = \gamma^* u^{*\top} v^*$$, so $$\lambda^* = \gamma^*$$ - hence every positive eigenvector has the same eigenvalue.
8. Finally take any other eigenvalue $$\mu$$ with eigenvector $$w$$ and use our two eigenvectors $$v^*, u^*$$ to get

   $$
   |\mu| u^{*\top} |w| \leq u^{*\top} A |w| = (A^\top u^*)^\top|w| = \lambda^* u^{*\top} |w| \implies |\mu| \leq \lambda^*.
   $$

&#8203;$$\blacksquare$$.

So irreducibility and periodicity of a Markov chain can be checked by looking for the Perron-Frobenius eigenvalue of its transition matrix. If the transition matrix is irreducible and aperiodic, then the Perron-Frobenius eigenvalue is unique and strictly positive.

This teaches one fundamental lesson about Markov chains:

$$
\text{Markov chains} \leftrightarrow \text{transition matrices}
$$

#### Proof of Convergence of Markov Chains

One last property we didn't go over was recurrence. A state of a Markov chain is recurrent if the chain returns to that state with probability 1. A Markov chain is recurrent if all its states are recurrent.

**Theorem**: Any Markov chain which is irreducible and has finite state space is recurrent.

Finally we have the main convergence theorem of Markov chains.

**Theorem**: Let $$(X_n)_{n \geq 0}$$ be a Markov chain with finite state space $$S$$ and transition matrix $$P$$. If the chain is irreducible, aperiodic, and recurrent, then there exists a unique stationary distribution $$\pi$$ such that $$\pi P = \pi$$. $$\pi$$ is also the limiting distribution, i.e. 

$$
\lim_{n \to \infty} P^n_{xy} = \pi(y) \quad \forall x, y \in S
$$

Furthermore, for any initial distribution $$\mu$$, we have

$$
\lim_{n \to \infty} \mu P^n = \pi.
$$

*Proof*: The proof of this theorem is a bit long, but the main idea is to take two Markov chains on the same state space and couple them in a way that leads to the same limiting distribution. Take $$(X_n)_{n \geq 0}$$ and $$(Y_n)_{n \geq 0}$$ to be two Markov chains with the same transition matrix $$P$$ but different initial distributions $$\mu$$ and $$\nu$$. We can define a new Markov chain $$(X_n,Y_n)_{n \geq 0}$$ on the product space $$S \times S$$ with transition matrix $$Q$$ defined by

$$
Q((x,y),(x',y')) = P(x,x')P(y,y').
$$

Since the original chains are irreducible and aperiodic and recurrent, the product chain is also irreducible and aperiodic and recurrent.

Let $$\Delta = \{(x,x): x \in S\}$$ be the diagonal of the product space. Since the product chain is irreducible and recurrent, it will eventually hit $$\Delta$$ with probability 1. Let $$T = \inf\{n \geq 0: (X_n,Y_n) \in \Delta\}$$ be the hitting time of $$\Delta$$. Then given $$T \leq n$$, $$P(X_n = y)$$ and $$P(Y_n = y)$$ are equal for all $$y \in S$$ - as soon as we reach the diagonal, the chains will behave exactly the same.

So we have $$P(X_n = y \vert  T \leq n) = P(Y_n = y \vert  T \leq n)$$. Then by the law of total probability, 

$$
P(X_n = y) = P(X_n = y, T \leq n) + P(X_n = y, T > n), \\
P(Y_n = y) = P(Y_n = y, T \leq n) + P(Y_n = y, T > n)
$$

The last thing to show is that $$P(T > n) \to 0$$ as $$n \to \infty$$. This is true because the product chain is irreducible and recurrent, so it will eventually hit $$\Delta$$ with probability 1. Hence, we have

$$
\lim_{n \to \infty} P(X_n = y) = \lim_{n \to \infty} P(Y_n = y) \quad \forall y \in S 
$$

&#8203;$$\blacksquare$$.

### PageRank

Perron-Frobenius and Markov chains intersect in the famous PageRank algorithm. Consider a directed graph with websites as nodes and edges as links between them - i.e. there's an arrow from website $$i$$ to website $$j$$ if there's a link on website $$i$$ which leads to website $$j$$. 

```r
# PageRank via Markov Chains & Eigenvectors in R

# 1. SETUP THE WEB GRAPH (4 Pages: A, B, C, D)
# Links:
# - Page A links to B and C
# - Page B links to C
# - Page C links to A
# - Page D is a "Dangling Node" (has NO outgoing links)

# Create the raw adjacency matrix (Columns = From Page, Rows = To Page)
# Entry (i, j) = 1 if Page j links to Page i
A_raw <- matrix(c(
  0, 0, 1, 0,  # Links TO A (from C)
  1, 0, 0, 0,  # Links TO B (from A)
  1, 1, 0, 0,  # Links TO C (from A and B)
  0, 0, 0, 0   # Links TO D (none)
), nrow = 4, byrow = TRUE)

colnames(A_raw) <- rownames(A_raw) <- c("Page A", "Page B", "Page C", "Page D")
print("Raw Adjacency Matrix:")
```

```
## [1] "Raw Adjacency Matrix:"
```

```r
print(A_raw)
```

```
##        Page A Page B Page C Page D
## Page A      0      0      1      0
## Page B      1      0      0      0
## Page C      1      1      0      0
## Page D      0      0      0      0
```

```r
# 2. BUILD THE STOCHASTIC TRANSITION MATRIX (M)
# Normalize columns so each outgoing link has equal probability
col_sums <- colSums(A_raw)
M <- A_raw

for (j in 1:ncol(M)) {
  if (col_sums[j] == 0) {
    # Fix Dangling Node: Assume surfer jumps to any page with equal probability (1/N)
    M[, j] <- 1 / nrow(M)
  } else {
    M[, j] <- M[, j] / col_sums[j]
  }
}

print("Stochastic Transition Matrix (M):")
```

```
## [1] "Stochastic Transition Matrix (M):"
```

```r
print(round(M, 3))
```

```
##        Page A Page B Page C Page D
## Page A    0.0      0      1   0.25
## Page B    0.5      0      0   0.25
## Page C    0.5      1      0   0.25
## Page D    0.0      0      0   0.25
```

```r
# 3. APPLY THE DAMPING FACTOR (The "Google Matrix", G)
# d = 0.85 (85% chance to follow a link, 15% chance to teleport randomly)
d <- 0.85
N <- nrow(M)
E <- matrix(1 / N, nrow = N, ncol = N) # Teleportation matrix

G <- d * M + (1 - d) * E
print("Google Matrix (G):")
```

```
## [1] "Google Matrix (G):"
```

```r
print(round(G, 3))
```

```
##        Page A Page B Page C Page D
## Page A  0.038  0.038  0.887   0.25
## Page B  0.462  0.038  0.038   0.25
## Page C  0.462  0.887  0.038   0.25
## Page D  0.038  0.038  0.038   0.25
```

```r
# METHOD 1: Exact Eigenvector Decomposition using eigen()

eig <- eigen(G)

# The dominant eigenvector corresponds to eigenvalue = 1 (always the 1st column in R)
# Re() removes "+0i" imaginary parts resulting from floating-point math
pr_eigen <- Re(eig$vectors[, 1])

# Normalize the eigenvector so that the probabilities sum to 1
pr_eigen <- pr_eigen / sum(pr_eigen)
names(pr_eigen) <- rownames(G)

print("PageRank via eigen() function:")
```

```
## [1] "PageRank via eigen() function:"
```

```r
print(round(pr_eigen, 4))
```

```
## Page A Page B Page C Page D 
## 0.3693 0.2046 0.3785 0.0476
```

This eigenvector, which corresponds to the Perron-Frobenius eigenvalue of the matrix `G` we defined in the code above, gives the importance rankings of each website. It matches intuitively --- site C is most important, followed by sites A, B, and D.
