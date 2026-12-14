---
layout: post
title: "A practical test of coupling strength between vibrating modes"
author: "Felipe Ponce-Vanegas"
categories: engineering
tags: [modal analysis, vibrations, structural dynamics]
description: "An upper bound for the coupling strength between modes, computed from natural frequencies and damping ratios alone."
---

Suppose you are analyzing data from a modal test, and
you fit $n$ modes with complex natural frequencies $\Lambda = (\lambda_1, \ldots, \lambda_n)$ to the response function,
where $\lambda = \omega (-\zeta + \ii \sqrt{1 - \zeta^2})$, with $\omega$ the undamped natural frequency and $\zeta$ the damping ratio.
You would like to assume that the modes can be decoupled
to simplify the analysis of the system,
however, when can we assume that the coupling between two modes is negligible?

The short answer is in the box below. The rest of the post explains where it comes from and shows how to use it.

## The criterion

> **Coupling test.** For a pair of modes $i, j$, compute for each of the two sets of weights
> $(d, g)$ below the number
> $$
> a := \frac{d_i}{d_j} + \frac{d_j}{d_i} + \frac{1}{d_id_j}\Big(\frac{g_i - g_j}{2}\Big)^2,
> \qquad
> \lvert z_{ij}\rvert < \frac{1}{\sqrt{a/2 + \sqrt{(a/2)^2 - 1}}}.
> $$
>
> | | $d_k$ | $g_k$ |
> |---|---|---|
> | Set 1 | $\im\lambda_k$ | $2\re\lambda_k$ |
> | Set 2 | $-\re\lambda_k\,\im\lambda_k$ | $-2\big((\re\lambda_k)^2 - (\im\lambda_k)^2\big)$ |
>
> Both bounds hold at the same time, so **the upper bound on $\lvert z_{ij}\rvert$ is the smaller of the two.**
> If it is below the coupling you are willing to tolerate (say, a few percent), you can neglect the coupling between modes $i$ and $j$.

Two practical remarks:

- **You only need the identified poles.** The test uses $\omega_k$ and $\zeta_k$ (equivalently, $\lambda_k$) of the two modes. It needs neither mode shapes nor the mass, damping or stiffness matrices.
- **It is a worst case, so only a small bound is conclusive.** A small bound guarantees that the coupling is small. A large bound says nothing: the coupling could be large, but it need not be.

For lightly damped modes ($\zeta \ll 1$) the bound is approximately

$$
\lvert z_{ij}\rvert \lesssim \frac{\sqrt{\zeta_i\zeta_j}}{\lvert \omega_i/\omega_j - \omega_j/\omega_i\rvert}.
$$

In particular, if the frequencies differ by more than a factor of about $2$, then $\lvert z_{ij}\rvert \lesssim \sqrt{\zeta_i\zeta_j}$, which is easy to evaluate on a calculator.
Use the exact bound above for decisions; the approximation is only a quick estimate.

## Where the bound comes from

Let the mode shape matrix be

$$
\bold{\Phi} = (\bold{\varphi}_1, \ldots, \bold{\varphi}_n),
$$

where each column $\bold{\varphi}_j \in \C^n$ is a mode shape.
If the mode shapes are normalized so that, for each $k$,

$$
\begin{equation*}
    \lambda_k^2\bold{\varphi}^t_k \bold{M} \bold{\varphi}_k - \bold{\varphi}^t_k \bold{K} \bold{\varphi}_k = 2\ii\lambda_k,
\end{equation*}
$$

then they must satisfy the following compatibility conditions

$$
\begin{align}
    &\im\Big(\bold{\Phi}\Lambda\bold{\Phi}^t\Big) > 0, \quad\text{and} \label{eq:cc:mass} \\
    -&\im\Big(\bold{\Phi}\Lambda^2\bold{\Phi}^t\Big) > 0, \label{eq:cc:damping}\\
    &\im\Big(\bold{\Phi}\bold{\Phi}^t\Big) = \bold{0}, \label{eq:cc:identity}
\end{align}
$$

where $\Lambda$ is the diagonal matrix with the natural complex frequencies as entries; see {% cite Ponce-Vanegas_2026 %}.
We may write the mode shapes as

$$
\bold{\Phi} = \bold{X}(\bold{I} + \ii \bold{Z})
$$

where $\bold{X}$ and $\bold{Z}$ are real matrices.
Condition \eqref{eq:cc:identity} implies that $\bold{Z}$ is antisymmetric, that is, $\bold{Z} = -\bold{Z}^t$.
The entries $z_{ij}$ measure the degree of coupling between modes $i$ and $j$:
if $\bold{Z} = \bold{0}$, the mode shapes are real and the damping is proportional.

Inequalities \eqref{eq:cc:mass} and \eqref{eq:cc:damping} can be written more compactly in terms of $\bold{X}$ and $\bold{Z}$ as

$$
\begin{equation}
\langle \bold{D}\bold{v}, \bold{v} \rangle > \langle \bold{DZ}\bold{v}, \bold{Zv} \rangle + \langle \bold{G}\bold{v}, \bold{Zv} \rangle,
\quad\text{for all } \bold{v} \in \R^n, \label{eq:general_positivity}
\end{equation}
$$

where $\langle \cdot, \cdot \rangle$ is the Euclidean inner product, and
$\bold{D}$ and $\bold{G}$ are diagonal matrices with entries $d_k$ and $g_k$ that depend on which inequality we use.
For \eqref{eq:cc:mass} we have

$$
\begin{equation}
\bold{D} = \im\Lambda \quad\text{and}\quad \bold{G} = 2\re\Lambda, \label{eq:cc:mass_diag}
\end{equation}
$$

while for \eqref{eq:cc:damping} we have

$$
\begin{equation}
\bold{D} = -(\re\Lambda)(\im\Lambda) \quad\text{and}\quad \bold{G} = -2((\re\Lambda)^2 - (\im\Lambda)^2). \label{eq:cc:damp_diag}
\end{equation}
$$

These are the two sets of weights in the table above.
If a matrix $\bold{Z}$ satisfies \eqref{eq:general_positivity}, then
for any $i \ne j$ it holds

$$
\begin{equation}
\begin{gathered}
\lvert z _{ij}\rvert < \frac{1}{\sqrt{a/2 + \sqrt{(a/2)^2 - 1}}}, \\
a := \frac{d_i}{d_j} + \frac{d_j}{d_i} + \frac{1}{d_id_j}\Big(\frac{g_i - g_j}{2}\Big)^2;
\end{gathered}
\label{eq:central}
\end{equation}
$$

see Appendix A.4 of {% cite Ponce-Vanegas_2026_EMA %} for details.

Notice that $a \ge d_i/d_j + d_j/d_i \ge 2$, which implies that always

$$
\lvert z_{ij} \rvert < 1,
$$

so $\lvert z_{ij}\rvert$ can be read as the fraction of coupling between two modes.
The bound \eqref{eq:central} is much sharper than this trivial one:
the more the modes differ in frequency and damping, the larger $a$ is, and the smaller the admissible coupling.
In general, the coupling between well separated modes is negligible, and
if all the modes are well separated, then
the damping of the system can safely be assumed to be proportional,
which allows many simplifications.

## Practical example

Suppose you find experimentally two modes, in rad/s,

$$
\lambda_1 \approx 140 (-0.01 + \ii)\quad\text{and}\quad
\lambda_2 \approx 220 (-0.02 + \ii),
$$

that is, $\omega_1 = 140$ with $\zeta_1 = 1\%$, and $\omega_2 = 220$ with $\zeta_2 = 2\%$,
and you wonder how large the coupling could be.
Using \eqref{eq:central} with \eqref{eq:cc:mass_diag} (Set 1) we get

$$
\lvert z_{12} \rvert  < 0.798,
$$

and with \eqref{eq:cc:damp_diag} (Set 2) we get

$$
\lvert z_{12} \rvert  < 0.015.
$$

The second upper bound is the binding one:
the coupling between these two modes cannot exceed $1.5\%$,
which in many practical situations means that the coupling between the modes can be neglected.

Note that the first bound alone would have been useless. Always compute both.

## Code

A direct implementation of the test (Python with NumPy):

```python
import numpy as np

def coupling_bound(lam_i, lam_j):
    """Upper bound on |z_ij| for two complex natural frequencies (Im > 0).

    Returns (bound, [bound_set1, bound_set2]); `bound` is the smaller one.
    """
    re = np.array([lam_i.real, lam_j.real])
    im = np.array([lam_i.imag, lam_j.imag])
    bounds = []
    for d, g in ((im, 2 * re), (-re * im, -2 * (re**2 - im**2))):
        a = d[0] / d[1] + d[1] / d[0] + ((g[0] - g[1]) / 2) ** 2 / (d[0] * d[1])
        bounds.append(1 / np.sqrt(a / 2 + np.sqrt((a / 2) ** 2 - 1)))
    return min(bounds), bounds

lam = lambda w, z: w * (-z + 1j * np.sqrt(1 - z**2))
print(coupling_bound(lam(140, 0.01), lam(220, 0.02)))
# (0.0151, [0.7977, 0.0151])
```

## Using it with real data

- **Check every pair you care about.** For $n$ modes there are $n(n-1)/2$ pairs. The bound is most informative for neighbouring modes, which are the ones most likely to be coupled.
- **Choose the tolerance beforehand.** What counts as negligible depends on what you do next. The test only tells you the worst-case $\lvert z_{ij}\rvert$.
- **Mind the uncertainty of the damping.** In the example the binding bound is driven by the difference in damping between the modes, and damping ratios are the least accurately identified modal parameters. Recompute the bound at the ends of the confidence interval of $\zeta_k$ (or with a few perturbed values) and use the largest result.
- **Very close modes.** If $\lambda_i \approx \lambda_j$, then $a \approx 2$ and the bound approaches $1$: the test gives no information, and you should not neglect the coupling.

## References

{% bibliography --cited %}
