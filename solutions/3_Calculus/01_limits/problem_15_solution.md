# Problem 15 Solution

## Problem Statement
Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Empirical Numerical Observation vs. Formal Mathematical Proof:
  - Numerical tables evaluate an object at a finite set of sample arguments to build intuitive and qualitative hypotheses.
  - A formal proof requires an analytical deduction holding universally across all elements of the domain (via the $\varepsilon$-$N$ definition for sequences or the $\varepsilon$-$\delta$ definition for functions).
- Selected Sequence: $a_n = \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}$ from Exercise 1 (analytical limit $L = 2$).
- Selected Function: $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ from Exercise 7 (analytical limit $L = 2$ as $x \to 3$).
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all comparisons explained explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Selection:**
We choose:
1. **Sequence:** $a_n = \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}$ as $n \to \infty$ (from Exercise 1).
2. **Function:** $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ as $x \to 3$ (from Exercise 7).

We will construct empirical numerical tables, describe qualitative sketches for both objects, compare the observations with the analytical limit $L = 2$, and discuss the epistemological limitations of numerical observation.

2. **Intermediate Calculations & Empirical Observations:**

### Part 1: Sequence Analysis ($a_n$)
Compute terms for increasing values of $n \ge 2$ (at $n=1$, the denominator is $2(1)^2 + 5(1) - 7 = 0$):

| $n$ | Numerator $4n^2 - 3n + 1$ | Denominator $2n^2 + 5n - 7$ | Exact Fraction | Decimal Approximation |
|:---|:---|:---|:---|:---|
| $2$ | $4(4) - 6 + 1 = 11$ | $2(4) + 10 - 7 = 11$ | $\frac{11}{11}$ | $1.000000$ |
| $5$ | $4(25) - 15 + 1 = 86$ | $2(25) + 25 - 7 = 68$ | $\frac{86}{68} = \frac{43}{34}$ | $1.264706$ |
| $10$ | $4(100) - 30 + 1 = 371$ | $2(100) + 50 - 7 = 243$ | $\frac{371}{243}$ | $1.526749$ |
| $50$ | $4(2500) - 150 + 1 = 9851$ | $2(2500) + 250 - 7 = 5243$ | $\frac{9851}{5243}$ | $1.878886$ |
| $100$ | $4(10000) - 300 + 1 = 39701$ | $2(10000) + 500 - 7 = 20493$ | $\frac{39701}{20493}$ | $1.937296$ |
| $1000$ | $4(10^6) - 3000 + 1 = 3997001$ | $2(10^6) + 5000 - 7 = 2004993$ | $\frac{3997001}{2004993}$ | $1.993524$ |
| $10000$ | $399970001$ | $200049993$ | $\frac{399970001}{200049993}$ | $1.999350$ |

- **Observation for Sequence:** The sequence values increase steadily: $1.0 \to 1.26 \to 1.53 \to 1.88 \to 1.94 \to 1.994 \to 1.9994$. The terms visibly accumulate towards $2$.
- **Sketch Description for Sequence:** In the $(n, y)$-plane, plot discrete points $(2, 1)$, $(5, 1.26)$, $(10, 1.53)$, etc. Draw a horizontal dashed line at $y = 2$. The points form a concave-down discrete trajectory rising monotonically and leveling off asymptotically against the horizontal asymptote $y = 2$ from below.

---

### Part 2: Function Analysis ($f(x)$ near $x = 3$)
Compute values of $f(x) = \frac{x^2 - 4x + 3}{x - 3} = x - 1$ for arguments approaching $3$ from both sides:

| Approach | $x$ | $x^2 - 4x + 3$ | $x - 3$ | $f(x) = x - 1$ |
|:---|:---|:---|:---|:---|
| Left ($x \to 3^-$) | $2.9$ | $-0.19$ | $-0.1$ | $1.9000$ |
| Left ($x \to 3^-$) | $2.99$ | $-0.0199$ | $-0.01$ | $1.9900$ |
| Left ($x \to 3^-$) | $2.999$ | $-0.001999$ | $-0.001$ | $1.9990$ |
| **Center** | **$3.0$** | **$0$** | **$0$** | **Undefined ($\frac{0}{0}$)** |
| Right ($x \to 3^+$) | $3.001$ | $0.002001$ | $0.001$ | $2.0010$ |
| Right ($x \to 3^+$) | $3.01$ | $0.0201$ | $0.01$ | $2.0100$ |
| Right ($x \to 3^+$) | $3.1$ | $0.21$ | $0.1$ | $2.1000$ |

- **Observation for Function:** As $x$ approaches $3$ from the left, $f(x)$ rises through $1.9, 1.99, 1.999$. As $x$ approaches $3$ from the right, $f(x)$ descends through $2.1, 2.01, 2.001$. Both one-sided branches converge smoothly towards the target value $2$, despite the function being undefined at $x = 3$.
- **Sketch Description for Function:** Draw Cartesian coordinate axes. The graph is the straight line $y = x - 1$ with slope $1$ and $y$-intercept $(0, -1)$. At the point $(3, 2)$, draw a distinct open hollow circle $\circ$ to signify the removable point discontinuity (hole).

---

3. **Comparison and Epistemological Analysis:**
- **Agreement with Analytical Results:**
Both numerical explorations strongly align with the exact analytical derivations from Exercises 1 and 7:

$$
\lim_{n\to\infty} a_n = 2, \qquad \lim_{x\to3} f(x) = 2
$$

- **Why a finite number of calculations or a sketch does NOT constitute a proof:**
1. **The Finiteness Problem:**
   A numerical table tests only a finite number of points (e.g., six values of $n$ or six values of $x$). Between any two calculated values, or beyond the largest tested $n$, there exist infinitely many uninspected real numbers. Numerical testing cannot verify that the sequence or function does not change behavior in the unexamined territory.
2. **Deceptive Pre-Asymptotic Behavior:**
   A sequence can mimic convergence for billions of terms and yet diverge. For example:

$$
b_n = \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} + \frac{1}{10^6} \sin\left(\frac{n}{1000}\right)
$$

   For $n \le 1000$, $\sin(n/1000)$ is nearly indistinguishable from $0$, leading an observer to believe the limit is $2$. Yet $b_n$ oscillates forever between $2 - 10^{-6}$ and $2 + 10^{-6}$ and has no limit.
3. **Severe Local Oscillations:**
   Consider the function $g(x) = (x - 1) + \sin\left(\frac{\pi}{x - 3}\right)$. Evaluating $g(x)$ at $x = 3 \pm 10^{-k}$ gives exactly $(x - 1)$ because $\sin(10^k \pi) = 0$. A table of powers of $10$ would mistakenly suggest that $\lim_{x\to3} g(x) = 2$, whereas in reality the function oscillates between $1$ and $3$ infinitely many times in every neighborhood of $3$, so the limit does not exist.
4. **Resolution Limits of Sketches:**
   Every physical or computer sketch has a finite pixel resolution and a non-zero line thickness. A graph cannot visually represent behavior at scales smaller than its line width, nor can it depict an isolated point hole of width zero.
5. **The Rigor of Analytical Proof:**
   A mathematical limit is an unconditional universal claim:

$$
\forall \varepsilon > 0 \quad \exists \delta > 0 \quad \mathrm{such\ that} \quad 0 < |x - c| < \delta \implies |f(x) - L| < \varepsilon
$$

   Proving this statement requires demonstrating that the bound holds for **all** infinitely many $\varepsilon > 0$ and **all** infinitely many $x$ in the interval, which can only be achieved through logical algebraic deductions, not finite sampling.

## Final Answer

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7} = 2
$$

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3} = 2
$$

Numerical tables and sketches provide intuitive hypotheses, but only analytical proofs (such as algebraic factoring or $\varepsilon$-$\delta$ arguments) establish universal truth across all infinitely many values.
