# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Three-dimensional Navier–Stokes equations on the whole space with zero force and global smooth existence

## Original statement

    For every viscosity $\nu>0$ and every admissible initial velocity $u_0$, prove that for $f\equiv 0$ there is a global smooth whole-space solution with uniformly bounded kinetic energy.
    
    Write $u_0(x)$ for the initial velocity, $f(x,t)$ for the external force, $u(x,t)\in\mathbb{R}^3$ for the velocity and $p(x,t)\in\mathbb{R}$ for the pressure. For $x\in\mathbb{R}^3$ and $t\ge 0$, the equations and initial condition are
    
    $$
    \partial_t u+(u\cdot\nabla_x)u=\nu\Delta_x u-\nabla_x p+f,\qquad
    \nabla_x\cdot u=0,\qquad u(x,0)=u_0(x).
    $$
    
    Here $\Delta_x$ is the spatial Laplacian applied to each velocity component. A global smooth solution has $u,p\in C^\infty(\mathbb{R}^3\times[0,\infty))$, with smoothness up to $t=0$.
    
    The whole-space solution must also have uniformly bounded kinetic energy. There must be a finite constant $E$ with
    $$
    \int_{\mathbb{R}^3}\lvert u(x,t)\rvert^2\,dx<E \quad\text{for all }t\ge 0.
    $$
    
    This statement is alternative A of the four alternatives in the Clay problem.

## Source or original work

    Charles L. Fefferman, Existence and Smoothness of the Navier–Stokes Equation, Clay Mathematics Institute, official problem description, alternative A, page 2.

## Definitions and assumptions

    The viscosity $\nu$ is a positive real number.
    
    The initial velocity $u_0:\mathbb{R}^3\to\mathbb{R}^3$ is smooth and divergence-free. For every multi-index $\alpha$ and every nonnegative integer $K$, a constant $C_{\alpha,K}$ satisfies
    $$
    \lvert\partial_x^\alpha u_0(x)\rvert\le C_{\alpha,K}(1+\lvert x\rvert)^{-K}
    \quad\text{for all }x\in\mathbb{R}^3.
    $$
    
    The external force is identically zero, $f(x,t)=0$.

## Source attribution

Authors: Charles L. Fefferman

Location: Page 2, alternative A, equations 1–4 and 6–7.

Charles L. Fefferman prepared the official Clay problem description. The Formal Conjectures Authors supplied the corresponding formal statement.

Previous manuscript commit: `960475c9669d48739a95c4030bc57d1760c919a8`

## 中文题名

三维 Navier–Stokes 方程的全空间无外力全局光滑解

## 中文题面

证明对每个黏性系数 $\nu>0$ 和每个满足下述条件的初始速度 $u_0$，当 $f\equiv 0$ 时，全空间上存在动能一致有界的全局光滑解。

记 $u_0(x)$ 为初始速度，$f(x,t)$ 为外力，$u(x,t)\in\mathbb{R}^3$ 为速度，$p(x,t)\in\mathbb{R}$ 为压力。对 $x\in\mathbb{R}^3$ 和 $t\ge 0$，方程与初始条件为

$$
\partial_t u+(u\cdot\nabla_x)u=\nu\Delta_x u-\nabla_x p+f,\qquad
\nabla_x\cdot u=0,\qquad u(x,0)=u_0(x).
$$

其中 $\Delta_x$ 对速度的各分量施加空间拉普拉斯算子。全局光滑解满足 $u,p\in C^\infty(\mathbb{R}^3\times[0,\infty))$，光滑性包括 $t=0$。

全空间解还须满足动能一致有界。存在有限常数 $E$，使得
$$
\int_{\mathbb{R}^3}\lvert u(x,t)\rvert^2\,dx<E \quad(t\ge 0)
$$

这是克雷原题四个选项中的分支 A。

## 中文假设

黏性系数 $\nu$ 为正实数。

初始速度 $u_0:\mathbb{R}^3\to\mathbb{R}^3$ 光滑且无散。对每个多重指标 $\alpha$ 和每个非负整数 $K$，存在常数 $C_{\alpha,K}$，使得
$$
\lvert\partial_x^\alpha u_0(x)\rvert\le C_{\alpha,K}(1+\lvert x\rvert)^{-K}
\quad(x\in\mathbb{R}^3)
$$

外力恒为零，即 $f(x,t)=0$。

## 中文来源说明

Charles L. Fefferman，《Navier–Stokes 方程的存在性与光滑性》，克雷数学研究所正式题目说明，第 2 页分支 A。
