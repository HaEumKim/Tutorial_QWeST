# 1. Computational Characteristics of Quantum Algorithms

## 1.1. Quantum Computing as a Mathematical Model

We begin with a mathematical description of quantum computing. At this stage, we do not need to know how a quantum computer is physically implemented. We can describe a basic quantum computation using three rules of linear algebra and probability: represent information as a vector, transform the vector by a matrix, and obtain an output by sampling from a probability distribution.

![Two quantum computations separated by a reset yield individual measurement outcomes, which are collected over repeated runs to estimate a probability distribution.](figures/Figure1.svg)

**Figure 1.** *A high-level mathematical model of quantum computation over time.* In each run, a normalized state vector $\mathbf{x}$ is transformed by a unitary matrix $U$ into $\mathbf{y}=U\mathbf{x}$ inside the computer, where neither vector is directly observable. Measurement reveals only a single basis index $i$, sampled with probability $p(i)=|y_i|^2$. The computer is then reset, and the same computation is repeated. The recorded indices are collected to estimate the probability distribution.

### Rule 1. Input: A normalized vector

The computation starts with a prepared vector

$$
\mathbf{x} =
\begin{pmatrix}
x_1 \\
x_2 \\
\vdots \\
x_N
\end{pmatrix}
\in \mathbb{C}^{N},
\qquad
\|\mathbf{x}\|_2^2 =
\sum_{i=1}^{N}|x_i|^2=1.
$$

This vector is called a quantum state. For now, $N$ denotes the dimension of the vector.

### Rule 2. Computation: A unitary transformation

The computation transforms the input vector into another vector,

$$
\mathbf{y}=U\mathbf{x},
$$

where $U$ is an $N\times N$ unitary matrix, satisfying

$$
U^\dagger U=I.
$$

Here, $U^\dagger$ denotes the conjugate transpose of $U$. This condition ensures that the transformation preserves the norm:

$$
\|\mathbf{y}\|_2^2
=\mathbf{x}^\dagger U^\dagger U\mathbf{x}
=\mathbf{x}^\dagger\mathbf{x}
=1.
$$

### Rule 3. Output: A random sample

The final step, called measurement, returns an index $i\in\{1,\ldots,N\}$ with probability

$$
p(i)=|y_i|^2.
$$

Since $\mathbf{y}$ is normalized, these probabilities satisfy

$$
\sum_{i=1}^{N}p(i)=1.
$$

The output of a single run is therefore an index sampled from this probability distribution, rather than the vector $\mathbf{y}$ itself.

To estimate the probability distribution, we reset the computer, prepare the same input vector $\mathbf{x}$, and apply the same transformation $U$ in each run. Even though the transformed vector $\mathbf{y}$ is the same, the measurement outcome can differ from one run to the next, as illustrated in Figure 1.

After $M$ independent runs, let $n_i$ be the number of times index $i$ is recorded. Its relative frequency

```math
\hat{p}(i)=\frac{n_i}{M}
```

provides an estimate of $p(i)=|y_i|^2$. For example, in Figure 1, index 2 is recorded 62 times in 100 runs, giving $\hat{p}(2)=0.62$.

Together, these three rules describe the basic computational model that we will use throughout this tutorial:

```math
\underbrace{
\mathbf{x}
\xrightarrow{U}
\mathbf{y}
\xrightarrow{\mathrm{readout}}
i
}_{\text{single run}}
\xrightarrow{\mathrm{repeat\ runs}}
\hat{\mathbf{p}}\approx\mathbf{p}.
```

Here, $\mathbf{p}=(p(1),\ldots,p(N))^{\mathsf{T}}$ is the probability distribution, and $\hat{\mathbf{p}}=(\hat{p}(1),\ldots,\hat{p}(N))^{\mathsf{T}}$ is its estimate obtained from repeated runs.

In the following subsections, we will build upon this model by examining the structure of the vectors and transformations in more detail.
