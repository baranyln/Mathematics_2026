# Problem 04 Solution

## Problem Statement
Analyze

$$
\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify your answer.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Geometric Sequences $q^n$:
  - If $|q| < 1$, $\lim_{n\to\infty} q^n = 0$ (exponential decay to zero).
  - If $q > 1$, $\lim_{n\to\infty} q^n = +\infty$ (exponential growth to infinity).
  - If $q = -1$, $(-1)^n$ oscillates indefinitely between $-1$ and $+1$ without approaching any single limit (divergence by oscillation).
- Squeeze Theorem / Bounded Times Null Sequence:
  If a sequence $a_n$ is the product of a bounded sequence $b_n$ and a null sequence $c_n \to 0$, then:

$$
\lim_{n\to\infty} (b_n c_n) = 0
$$

- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all justifications stated explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Method Selection:**
We analyze the asymptotic behavior of four sequences as $n \to \infty$:
1. $a_n = \left(\frac{2}{3}\right)^n$
2. $b_n = \left(\frac{3}{2}\right)^n$
3. $c_n = (-1)^n$
4. $d_n = \frac{(-1)^n}{n}$

For each sequence, we classify its behavior (convergent, divergent to infinity, or oscillating), compute the limit if it exists, and provide rigorous mathematical justification.

2. **Intermediate Calculations & Analysis for Each Sequence:**

### Sequence 1: $a_n = \left(\frac{2}{3}\right)^n$
- **Classification:** Convergent to $0$ (monotonically decreasing).
- **Justification:**
This is a standard geometric sequence $q^n$ with base:

$$
q = \frac{2}{3}
$$

Since $0 < q = \frac{2}{3} < 1$, successive terms decrease strictly monotonically:

$$
a_1 = \frac{2}{3} \approx 0.667, \quad a_2 = \frac{4}{9} \approx 0.444, \quad a_3 = \frac{8}{27} \approx 0.296, \quad \dots
$$

By Bernoulli's inequality, for any $\varepsilon > 0$, choosing $n > \frac{\ln \varepsilon}{\ln(2/3)}$ ensures $|a_n| < \varepsilon$. Therefore:

$$
\lim_{n\to\infty} \left(\frac{2}{3}\right)^n = 0
$$

---

### Sequence 2: $b_n = \left(\frac{3}{2}\right)^n$
- **Classification:** Divergent to $+\infty$ (monotonically increasing).
- **Justification:**
This is a geometric sequence $q^n$ with base:

$$
q = \frac{3}{2} = 1 + \frac{1}{2} > 1
$$

By Bernoulli's inequality:

$$
\left(\frac{3}{2}\right)^n = \left(1 + \frac{1}{2}\right)^n \ge 1 + \frac{n}{2}
$$

As $n \to \infty$, $1 + \frac{n}{2} \to +\infty$. Since $b_n \ge 1 + \frac{n}{2}$, the sequence is unbounded above. Therefore:

$$
\lim_{n\to\infty} \left(\frac{3}{2}\right)^n = +\infty
$$

---

### Sequence 3: $c_n = (-1)^n$
- **Classification:** Divergent by bounded oscillation (limit does not exist).
- **Justification:**
The terms of the sequence alternate indefinitely between $-1$ and $+1$:

$$
c_n = \begin{cases} -1, & \mathrm{if\ } n \mathrm{\ is\ odd}, \\ +1, & \mathrm{if\ } n \mathrm{\ is\ even}. \end{cases}
$$

Consider two subsequences:
- The even subsequence: $c_{2k} = (-1)^{2k} = 1 \implies \lim_{k\to\infty} c_{2k} = 1$.
- The odd subsequence: $c_{2k-1} = (-1)^{2k-1} = -1 \implies \lim_{k\to\infty} c_{2k-1} = -1$.

Since two subsequences converge to different limits ($1 \neq -1$), the sequence cannot have a single limit. The limit does not exist:

$$
\lim_{n\to\infty} (-1)^n \quad \mathrm{does\ not\ exist}
$$

---

### Sequence 4: $d_n = \frac{(-1)^n}{n}$
- **Classification:** Convergent to $0$ (damped alternating oscillation).
- **Justification:**
The terms of the sequence alternate in sign:

$$
d_1 = -1, \quad d_2 = \frac{1}{2}, \quad d_3 = -\frac{1}{3}, \quad d_4 = \frac{1}{4}, \quad \dots
$$

Take the absolute value of the general term:

$$
|d_n| = \left|\frac{(-1)^n}{n}\right| = \frac{|(-1)^n|}{n} = \frac{1}{n}
$$

For all $n \ge 1$, we have the bounding inequalities:

$$
-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}
$$

Evaluating the outer limits:

$$
\lim_{n\to\infty} \left(-\frac{1}{n}\right) = 0, \qquad \lim_{n\to\infty} \frac{1}{n} = 0
$$

By the Squeeze Theorem (Sandwich Theorem), the bounded sequence between them must also converge to $0$:

$$
\lim_{n\to\infty} \frac{(-1)^n}{n} = 0
$$

3. **Evaluation & Conceptual Takeaway:**
- Oscillation by itself does not prevent convergence.
- In $(-1)^n$, the amplitude of oscillation remains constant at $1$, so the sequence diverges.
- In $\frac{(-1)^n}{n}$, the alternating sign $(-1)^n$ provides oscillation, but the denominator $n$ provides strong damping ($\frac{1}{n} \to 0$). The damping compresses the oscillation amplitude to zero, resulting in convergence.

## Final Answer

$$
\lim_{n\to\infty}\left(\frac23\right)^n = 0 \quad (\mathrm{converges\ to\ } 0,\ |q| < 1)
$$

$$
\lim_{n\to\infty}\left(\frac32\right)^n = +\infty \quad (\mathrm{diverges\ to\ } +\infty,\ q > 1)
$$

$$
\lim_{n\to\infty}(-1)^n \quad \mathrm{does\ not\ exist} \quad (\mathrm{diverges\ by\ undamped\ oscillation})
$$

$$
\lim_{n\to\infty}\frac{(-1)^n}{n} = 0 \quad (\mathrm{converges\ to\ } 0\ \mathrm{by\ the\ Squeeze\ Theorem})
$$
