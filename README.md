# Successive colourability thresholds in a random graph process

**Hongyi Lyu**  
School of Mathematics  
Monash University  
Clayton, VIC, Australia  
[hongyi.lyu1@monash.edu](mailto:hongyi.lyu1@monash.edu)

Research draft dated 21 December 2026 · [Read the paper (PDF, 67 pages)](Successive.pdf)

## Main results

Add the edges of the complete graph on $n$ vertices in a uniformly random order. Let $\tau_q$ be the first step at which the graph requires more than $q$ colours, and let $a_q$ be the lower median of $\tau_q$. The chromatic number stays equal to $q+1$ for exactly $\tau_{q+1}-\tau_q$ steps.

**Theorem 1.1** gives a logistic limit for this gap. Suppose $q\to\infty$ and $q(\log q)^2\le n\le q^{11/5}$. Then $a_{q+1}-a_q\sim n\log q$ and, for each real $x$,

$$
\mathbb{P}\big(\tau_{q+1}-\tau_q\le a_{q+1}-a_q+xq\big)
\longrightarrow \frac{1}{1+e^{-x}}.
$$

An error of order $q$ in the centring can change the limit. We give a formula for the difference of the medians up to $o(q)$ edges. We do not require $q$ to divide $n$.

**Theorem 1.2** gives the joint limit for any fixed number $h\ge 1$ of successive gaps. Put $s=n/q$. As $q\to\infty$, we consider two ranges.

- **(A)** For some integer $k=k(n)$ and finite $c\ge 1/2$, we have $s/(\log q)^2\to c$ and $s+s/\log q-k\to\theta$, where $c-1<\theta\le c$ and $\theta\ge 1-c$.
- **(B)** We have $n(\log q)^2=o(q^{7/3})$ and $q\exp(-s/\log q)/\sqrt{\log q}=o(1)$.

In either range there are deterministic centres $\Delta_i\sim n\log q$ such that

$$
\left(\frac{\tau_{q+i}-\tau_{q+i-1}-\Delta_i}{q}\right)_{i=1}^h
\xrightarrow{d} (G_i-G_{i-1})_{i=1}^h,
$$

where $G_0,\ldots,G_h$ are independent standard Gumbel variables. Each difference has the standard logistic law. Two consecutive differences share one Gumbel with opposite signs.

In (B), which includes the range of Theorem 1.1, we may take $\Delta_i=a_{q+i}-a_{q+i-1}$. In (A), fluctuations in the numbers of large independent sets can displace several thresholds by much more than $q$ edges. The common displacement cancels in the gaps.

**Corollary 1.3** treats independent uniform edge arrival times on $[0,1]$. Under the hypotheses of Theorem 1.2, suppose $n\log q/q^2\to\rho$. After centring and scaling, each time gap has a logistic limit for $\rho=0$, a rescaled convolution of logistic and normal laws for $0<\rho<\infty$, and a standard normal limit for $\rho=\infty$.

## Suggested citation

Hongyi Lyu. *Successive colourability thresholds in a random graph process*. Research draft, 21 December 2026.

## Author’s disclosure

The author used AI tools in developing the mathematics and preparing this paper. The author takes responsibility for the content.

The author plans to formalise and verify the mathematical results of this paper in Lean after its initial public release on GitHub.
