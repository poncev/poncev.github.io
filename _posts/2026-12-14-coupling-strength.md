---
layout: post
title: "A practical test of coupling strength between vibrating modes"
author: "Felipe Ponce-Vanegas"
categories: engineering
tags: [modal analysis, vibrations, structural dynamics]
description: "An upper bound for the coupling strength between modes."
---

Suppose you are analyzing data from a modal test, and
you fit $n$ modes with frequencies $\Lambda = (\lambda_1, \ldots, \lambda_n)$ to the response function,
where $\lambda = \omega (-\zeta + \ii \sqrt{1 - \zeta^2})$.
You would like to assume that the modes can be totally decoupled
to simplify the analysis of the system,
however, when can we assume that the coupling between two modes is negligible?

Let the mode shapes matrix be

$$
\bold{\Phi} = (\bold{\varphi}_1, \ldots, \bold{\varphi}_n),
$$

where each column $\bold{\varphi}_j \in \C^n$ is a mode shape.
Under the assumption that the mode shapes are normalized, for example,

$$
\begin{equation*}
    \lambda_k^2\bold{\varphi}^t_k \bold{M} \bold{\varphi}_k - \bold{\varphi}^t_k \bold{K} \bold{\varphi}_k = 2i\lambda_k,
\end{equation*}
$$

then the mode shapes must satisfy the following compatibility conditions

$$
\begin{align}
    &\im\Big(\bold{\Phi}\Lambda\bold{\Phi}^t\Big) > 0, \quad\text{and} \label{eq:cc:mass} \\
    -&\im\Big(\bold{\Phi}\Lambda^2\bold{\Phi}^t\Big) > 0, \label{eq:cc:damping}\\
    &\im\Big(\bold{\Phi}\bold{\Phi}^t\Big) = \bold{0}, \label{eq:cc:identity}
\end{align}
$$

where $\Lambda$ is a diagonal matrix with the natural complex frequencies as entries; see {% cite Ponce-Vanegas_2026 %}.
We may write the mode shapes as

$$
\bold{\Phi} = \bold{X}(\bold{I} + \ii \bold{Z})
$$

where $\bold{X}$ and $\bold{Z}$ are real matrices.

From the condition \eqref{eq:cc:identity} we get that $\bold{Z}$ is antisymmetric, that is, $\bold{Z} =- \bold{Z}^t$.
The entries $z_{ij}$ are a measure of the degree of coupling between modes $i$ and $j$.
The inequalities \eqref{eq:cc:mass} and \eqref{eq:cc:damping} can be more compactly written in terms of $\bold{X}$ and $\bold{Z}$ as

$$
\begin{equation}
\langle \bold{D}\bold{v}, \bold{v} \rangle > \langle \bold{DZ}\bold{v}, \bold{Zv} \rangle + \langle \bold{G}\bold{v}, \bold{Zv} \rangle,
\quad\text{for all } \bold{v} \in \R^n, \label{eq:general_positivity}
\end{equation}
$$

where $\langle \rangle$ is the standard Euclidean metric, and
$\bold{D}$ and $\bold{G}$ are diagonal matrices whose entries depend on \eqref{eq:cc:mass} and \eqref{eq:cc:damping}.
For \eqref{eq:cc:mass} we have

$$
\begin{equation}
\bold{D} = \im\Lambda \quad\text{and}\quad \bold{G} = 2\re\Lambda, \label{eq:cc:mass_diag}
\end{equation}
$$

while for \eqref{eq:cc:damping} we have

$$
\begin{equation}
\bold{D} = -(\re\Lambda)(\im\Lambda) \quad\text{and}\quad \bold{G} = -2((\re\Lambda)^2 - (\im\Lambda)^2) \label{eq:cc:damp_diag}.
\end{equation}
$$

If a matrix $\bold{Z}$ satisfies \eqref{eq:general_positivity}, then
for $i,j$ with $d_i \ge d_j$ it holds

$$
\begin{equation}
\begin{gathered}
\lvert z _{ij}\rvert < \frac{1}{\sqrt{a/2 + \sqrt{(a/2)^2 - 1}}} \\
a := \frac{d_i}{d_j} + \frac{d_j}{d_i} + \frac{1}{d_id_j}\Big(\frac{g_i - g_j}{2}\Big)^2;
\end{gathered}
\label{eq:central}
\end{equation}
$$

see Appendix A.4 of {% cite Ponce-Vanegas_2026_EMA %} for details.

Notice that $a \ge d_i/d_j + d_j/d_i \ge 2$, which implies that

$$
\lvert z_{ij} \rvert < 1,
$$

so we can think of the elements $z_{ij}$ as the proportion of coupling between two modes.
However, the upper bound \eqref{eq:central} is very useful for determining the maximum proportion of coupling between two modes.
In general, the coupling between well separated modes is negligible, and
if all the modes are well separated, then
the damping of the system can safely be assumed as proportional,
which allows many simplifications.

## Practical example

Suppose you find experimentally two modes

$$
\lambda_1 \approx 140 (-0.01 + \ii)\quad\text{and}\quad
\lambda_2 \approx 220 (-0.02 + \ii),
$$

and you wonder how large the coupling could be.
Using \eqref{eq:central} with \eqref{eq:cc:mass_diag} we get

$$
\lvert z_{12} \rvert  < 0.798,
$$

and with \eqref{eq:cc:damp_diag} we get

$$
\lvert z_{12} \rvert  < 0.015
$$

so the the second upper bound is the binding one:
the coupling between these two modes cannot exceed $1.5\%$,
which in many practical situations imply that the coupling between the modes can be neglected.

## References

{% bibliography --cited %}
