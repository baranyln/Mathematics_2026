# Problem 02 Solution

## Problem Statement
Compute

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Growth Rate Comparison for Rational Sequences:
  For a rational sequence $\frac{P(n)}{Q(n)}$ where $P(n)$ is a polynomial of degree $p$ with leading coefficient $a_p$ and $Q(n)$ is a polynomial of degree $q$ with leading coefficient $b_q$:
  1. Divide both numerator and denominator by the highest power of $n$ present in the denominator ($n^q$).
  2. Alternatively, factor out $n^p$ from the numerator and $n^q$ from the denominator:

$$
\frac{P(n)}{Q(n)} = n^{p-q} \cdot \frac{a_p + \frac{a_{p-1}}{n} + \dots + \frac{a_0}{n^p}}{b_q + \frac{b_{q-1}}{n} + \dots + \frac{b_0}{n^q}}
$$

- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Initial Substitution & Form Check:**
We examine two limits of rational sequences as $n \to \infty$:
- For $\frac{3n+1}{n^2+4}$: Numerator $3n+1 \to \infty$, denominator $n^2+4 \to \infty$. Indeterminate form $\frac{\infty}{\infty}$.
- For $\frac{2n^3-n}{5n^2+1}$: Numerator $2n^3-n \to \infty$, denominator $5n^2+1 \to \infty$. Indeterminate form $\frac{\infty}{\infty}$.

2. **Algebraic Manipulation & Limit Laws:**

### Limit 1: $\lim_{n\to\infty} \frac{3n+1}{n^2+4}$
Divide numerator and denominator by the highest denominator power $n^2$:

$$
\begin{aligned}
\lim_{n\to\infty} \frac{3n+1}{n^2+4} &= \lim_{n\to\infty} \frac{\frac{3n+1}{n^2}}{\frac{n^2+4}{n^2}} \\
&= \lim_{n\to\infty} \frac{\frac{3}{n} + \frac{1}{n^2}}{1 + \frac{4}{n^2}}
\end{aligned}
$$

Apply limit laws as $n \to \infty$:

$$
\lim_{n\to\infty} \left(\frac{3}{n} + \frac{1}{n^2}\right) = 0 + 0 = 0
$$

$$
\lim_{n\to\infty} \left(1 + \frac{4}{n^2}\right) = 1 + 0 = 1 \neq 0
$$

By the quotient limit law:

$$
\lim_{n\to\infty} \frac{3n+1}{n^2+4} = \frac{0}{1} = 0
$$

---

### Limit 2: $\lim_{n\to\infty} \frac{2n^3-n}{5n^2+1}$
Factor out the leading powers $n^3$ from the numerator and $n^2$ from the denominator:

$$
\begin{aligned}
\lim_{n\to\infty} \frac{2n^3-n}{5n^2+1} &= \lim_{n\to\infty} \frac{n^3\left(2 - \frac{1}{n^2}\right)}{n^2\left(5 + \frac{1}{n^2}\right)} \\
&= \lim_{n\to\infty} \left[n \cdot \frac{2 - \frac{1}{n^2}}{5 + \frac{1}{n^2}}\right]
\end{aligned}
$$

Evaluate the limits of the individual factors:

$$
\lim_{n\to\infty} \frac{2 - \frac{1}{n^2}}{5 + \frac{1}{n^2}} = \frac{2 - 0}{5 + 0} = \frac{2}{5} > 0
$$

Since the fraction approaches a strictly positive constant $\frac{2}{5}$ while the prefactor $n \to +\infty$:

$$
\lim_{n\to\infty} \left[n \cdot \frac{2}{5}\right] = +\infty
$$

The sequence diverges to $+\infty$.

3. **Final Evaluation & General Degree Observation:**
- **Comparison of the Two Cases:**
  - In Limit 1, the numerator degree is $1$ while the denominator degree is $2$. The denominator grows quadratically faster than the linear numerator, pulling the fraction down to $0$.
  - In Limit 2, the numerator degree is $3$ while the denominator degree is $2$. The numerator grows cubically faster than the quadratic denominator, driving the quotient to $+\infty$.
- **General Observation on Polynomial Degrees:**
Let $P(n) = a_p n^p + \dots + a_0$ have degree $p$ and $Q(n) = b_q n^q + \dots + b_0$ have degree $q$ (with $a_p \neq 0$ and $b_q \neq 0$):

$$
\lim_{n\to\infty} \frac{P(n)}{Q(n)} =
\begin{cases}
0, & \mathrm{if\ } p < q \quad (\mathrm{denominator\ dominates}), \\
\frac{a_p}{b_q}, & \mathrm{if\ } p = q \quad (\mathrm{degrees\ are\ equal}), \\
\pm\infty, & \mathrm{if\ } p > q \quad (\mathrm{numerator\ dominates,\ sign\ is\ } \mathrm{sgn}(a_p / b_q)).
\end{cases}
$$

## Final Answer

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4} = 0
$$

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} = +\infty
$$
