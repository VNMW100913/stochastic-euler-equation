# Stochastic Isentropic Euler Equations on the Line

I came to this project through my work on decay and vacuum boundaries for the damped Euler equations. Even in the deterministic problem, moving the center of a Barenblatt profile can change the rate at which it approximates an expanding gas. Once I introduced random forcing, I wanted to know how much of the error would disappear if the gas and its diffusion approximation felt the same noise.

That question led me to compare two Euler flows driven by the same noise. Would they eventually follow one another? If several entropy solutions were possible, would they agree on when dissipation began?

These eight working manuscripts trace that progression.

## Series A · Entropy solutions and long-time behavior

### A1. Finite-mass martingale entropy solutions of the stochastic isentropic Euler equations on the line

[PDF](./pdf/A1-Euler.pdf) · [TeX](./tex/A1-Euler.tex)

This paper constructs global finite-mass martingale entropy solutions for every $\gamma>1$, with or without linear damping. It treats cylindrical Brownian and pure-jump Lévy forcing separately, establishes strong initial traces, and derives tail bounds for entropy at a fixed time under stable forcing.

### A2. Sharp Decay and Mass Tails for Stochastic Euler Flow Relative to Deterministic Porous Medium Diffusion

[PDF](./pdf/A2-Decay.pdf) · [TeX](./tex/A2-Decay.tex)

The paper compares $L^1$ decay at a prescribed center, the limiting center of mass, and an optimal translation. For the persistent forcing classes studied here, the supremal decay power after translation is $\min\{q/(\gamma+1),r,1\}$, where $q>2$ is the spatial moment order and $r>0$ the rescaled forcing exponent.

### A4. Heavy-Tailed Forcing and Sharp Density Asymptotics for Damped Euler Flow

[PDF](./pdf/A4-Jumps.pdf) · [TeX](./tex/A4-Jumps.tex)

An explicit example of infinite-rank stable forcing shows how rare jumps can slow the decay of the mean fitting error relative to the typical error. The paper determines all positive moment rates in this example and studies the joint limit as time tends to infinity and the stable index approaches two.

### A5. Synchronization of Stochastic Euler and Porous Medium Flows under Common Noise

[PDF](./pdf/A5-Sync.pdf) · [TeX](./tex/A5-Sync.tex)

Under the stated assumptions on the noise, the two densities synchronize almost surely in $L^1$, even when the limiting profile remains random. At critical forcing, the Brownian quantile equation in logarithmic time has a stationary solution and a singleton pullback attractor for its time-one map on classes with uniformly bounded support.

## Series B · Stationarity, synchronization and dissipation

### B1a. Mass Escape, Confining Strain and Stationary Entropy Solutions of the Stochastic Euler Equations on the Line

[PDF](./pdf/B1a-Stationarity.pdf) · [TeX](./tex/B1a-Stationarity.tex)

Under bounded energy input, the mass in any moving interval of fixed length vanishes in time average. Under linear strain, an affine gas admits an invariant probability exactly when the associated oscillator has a negative top Lyapunov exponent. The paper also constructs non-affine stationary laws with infinite mean kinetic energy.

### B1b. Recurrence and Loss of Synchronization for Stochastic Euler Flows under Common Strain

[PDF](./pdf/B1b-Synchrony.pdf) · [TeX](./tex/B1b-Synchrony.tex)

A unique invariant law for the width of a gas does not guarantee synchronization under common strain. At the critical acoustic exponent, under a joint return condition, the widths approach each other in probability yet separate repeatedly along almost every pair of paths.

### B2. Shocks, vacuum and entropy dissipation in the stochastic isentropic Euler equations

[PDF](./pdf/B2-Geometry.pdf) · [TeX](./tex/B2-Geometry.tex)

For cubic pressure, shock curves with traces carry the part of the mechanical loss measure with positive upper linear density. For every $\gamma>1$, the paper excludes loss at vacuum points satisfying a critical density bound. Whether diffuse dissipation can be ruled out in general remains open.

### B3. Branch comparison and the first dissipation time for the stochastic isentropic Euler equations

[PDF](./pdf/B3-FirstLoss.pdf) · [TeX](./tex/B3-FirstLoss.tex)

At cubic pressure, a single martingale law minimizes the probability of first loss before every time horizon. For general $\gamma>1$ and compactly supported data, a minimizer exists for each prescribed horizon and may depend on it. In a collision of two expanding gases with physical vacuum under affine forcing, all branches share the same first dissipation time.

---

## Use of AI

I used AI extensively to explore proof strategies, develop estimates and examples, draft and revise mathematical arguments, check calculations, identify references, and prepare the English text and LaTeX sources. I chose the research questions and directed the revisions. I take responsibility for the claims and citations in these drafts. These drafts remain open to independent review, and I welcome corrections.
