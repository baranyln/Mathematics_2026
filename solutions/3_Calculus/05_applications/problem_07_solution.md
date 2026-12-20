# Problem 07 Solution

## Question
Assume the exponential growth model

$$
N(t) = N_0 e^{kt}, \qquad k > 0.
$$

1. Verify by differentiation that the model satisfies the relation $N'(t) = kN(t)$.
2. Find the population doubling time.
3. Explain why the doubling time does not depend on $N_0$.

## Applied Hint (`hints.md`)
This solution follows `hints.md`: neutral academic prose, dollar-only delimiters with blank lines surrounding display blocks, `aligned` for multiline derivations, and no `\text`, `\boxed`, or `\operatorname` macros. It applies the chain rule to the exponential function to verify the proportionality of growth rate to current size, then solves an exponential equation using the natural logarithm.

## Solution

### Variables, Parameters, and Domain
- $t$: elapsed time (generic time units, $\mathrm{u}_t$), with typical domain $t \in [0, \infty)$ (though the formula is smooth on all of $\mathbb{R}$).
- $N(t)$: population size at time $t$ (number of individuals or units).
- $N_0 = N(0)$: initial population size at $t = 0$. For a physical population and a meaningful doubling time, assume $N_0 > 0$.
- $k > 0$: constant relative (per-capita) growth rate (units: $\mathrm{u}_t^{-1}$).

(Note: if $N_0 = 0$, then $N(t) \equiv 0$ identically, so $N(t) = 2N_0$ holds for every $t$ and a unique doubling time is undefined. Hence $N_0 > 0$ is required for Part 2.)

### Part 1. Verification of $N'(t) = kN(t)$
Differentiating $N(t) = N_0 e^{kt}$ with respect to $t$ and applying the constant-multiple rule together with the chain rule (with inner function $u(t) = kt$, $u'(t) = k$) gives:

$$
\begin{aligned}
N'(t) &= \frac{d}{dt}\left(N_0 e^{kt}\right) \\
      &= N_0 \frac{d}{dt}\left(e^{kt}\right) \\
      &= N_0 \cdot e^{kt} \cdot \frac{d}{dt}(kt) \\
      &= N_0 \cdot k e^{kt} \\
      &= k\left(N_0 e^{kt}\right) \\
      &= kN(t).
\end{aligned}
$$

Thus the instantaneous rate of change $N'(t)$ is directly proportional to the current population size $N(t)$, with proportionality constant $k$. Equivalently, the relative growth rate $\dfrac{N'(t)}{N(t)} = k$ is constant for all $t$ (for $N_0 \neq 0$).

### Part 2. Finding the Doubling Time
Let $T_d$ denote the doubling time, defined as the time elapsed until the population reaches twice its initial value: $N(T_d) = 2N_0$. Assuming $N_0 > 0$:

$$
\begin{aligned}
N(T_d) &= 2N_0 \\
N_0 e^{kT_d} &= 2N_0 \\
e^{kT_d} &= 2 \\
\ln\left(e^{kT_d}\right) &= \ln 2 \\
kT_d &= \ln 2 \\
T_d &= \frac{\ln 2}{k}.
\end{aligned}
$$

Division by $k$ is valid because $k > 0$ is given, which also guarantees $T_d > 0$ (since $\ln 2 \approx 0.6931 > 0$).

More generally, starting from *any* reference time $t_0$, the time $\Delta t$ needed for the population to double from $N(t_0)$ to $2N(t_0)$ satisfies:

$$
\frac{N(t_0 + \Delta t)}{N(t_0)} = \frac{N_0 e^{k(t_0 + \Delta t)}}{N_0 e^{kt_0}} = e^{k\Delta t} = 2 \implies \Delta t = \frac{\ln 2}{k} = T_d.
$$

Thus the population doubles during every time interval of length $T_d = \dfrac{\ln 2}{k}$: at $t = 0, T_d, 2T_d, 3T_d$, its size is $N_0, 2N_0, 4N_0, 8N_0$, respectively.

![Exponential growth curve illustrating constant doubling time independent of initial population for Problem 7](images/problem_07_exponential_growth.png)

### Part 3. Why the Doubling Time Does Not Depend on $N_0$
- **Algebraic reason:** When setting $N_0 e^{kT_d} = 2N_0$, the positive factor $N_0$ appears linearly on both sides and cancels identically, leaving $e^{kT_d} = 2$.
- **Conceptual reason:** The condition $N'(t) = kN(t)$ means that the *percentage* (relative) growth rate is fixed at $k$ per unit time, rather than adding a fixed absolute number of individuals per unit time. A population that is twice as large grows twice as fast in absolute terms, so it requires the exact same duration to double itself as a smaller population governed by the same parameter $k$.

### Interpretation
Under exponential growth with rate constant $k > 0$ and positive initial size $N_0 > 0$, the population grows at a rate proportional to its current value and doubles every $T_d = \dfrac{\ln 2}{k} \approx \dfrac{0.6931}{k}$ time units, regardless of its starting size.

## Final Answer

$$
N'(t) = kN_0 e^{kt} = kN(t), \qquad T_d = \frac{\ln 2}{k} \approx \frac{0.6931}{k} \qquad (N_0 > 0,\ k > 0).
$$
