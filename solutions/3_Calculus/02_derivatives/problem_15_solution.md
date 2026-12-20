# Problem 15 Solution

## Question
Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0+h)-f(x_0)}h
$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Selected Function and Point: From Problem 10, choose the polynomial $f(x) = x^2 - 3x + 1$ (differentiable on $\mathbb{R}$) and point $x_0 = 2$.
- Difference Quotient (Average Rate of Change):

$$
Q(h) = \frac{f(x_0 + h) - f(x_0)}{h} \quad (h \neq 0)
$$

  gives the slope of the secant line joining $(x_0, f(x_0))$ and $(x_0 + h, f(x_0 + h))$.
- Derivative as the Limit of Difference Quotients:

$$
f'(x_0) = \lim_{h\to0} \frac{f(x_0 + h) - f(x_0)}{h}
$$

- Formatting Standards: Display math blocks (`$$ ... $$`) separated by blank lines, multiline derivations in `aligned`, and no `\text` macros.

## Solution
1. **Exact Computation of $f'(x_0)$:**
Choose $f(x) = x^2 - 3x + 1$ (from Problem 10) and $x_0 = 2$. Since $f$ is a polynomial, it is differentiable at every $x \in \mathbb{R}$.
First compute $f(2)$ and the derivative $f'(x)$:

$$
f(2) = 2^2 - 3(2) + 1 = 4 - 6 + 1 = -1
$$

$$
f'(x) = 2x - 3
$$

Evaluating $f'(x)$ at $x_0 = 2$:

$$
f'(2) = 2(2) - 3 = 4 - 3 = 1
$$

2. **Compute the Difference Quotient for $h = 1, 0.1, 0.01$:**
We evaluate $Q(h) = \frac{f(2 + h) - f(2)}{h}$ for each requested step size $h$:

- **For $h = 1$:**

$$
\begin{aligned}
f(2 + 1) &= f(3) = 3^2 - 3(3) + 1 = 9 - 9 + 1 = 1 \\
Q(1) &= \frac{f(3) - f(2)}{1} = \frac{1 - (-1)}{1} = \frac{2}{1} = 2
\end{aligned}
$$

- **For $h = 0.1$:**

$$
\begin{aligned}
f(2 + 0.1) &= f(2.1) = (2.1)^2 - 3(2.1) + 1 = 4.41 - 6.30 + 1 = -0.89 \\
Q(0.1) &= \frac{f(2.1) - f(2)}{0.1} = \frac{-0.89 - (-1)}{0.1} = \frac{0.11}{0.1} = 1.1
\end{aligned}
$$

- **For $h = 0.01$:**

$$
\begin{aligned}
f(2 + 0.01) &= f(2.01) = (2.01)^2 - 3(2.01) + 1 = 4.0401 - 6.03 + 1 = -0.9899 \\
Q(0.01) &= \frac{f(2.01) - f(2)}{0.01} = \frac{-0.9899 - (-1)}{0.01} = \frac{0.0101}{0.01} = 1.01
\end{aligned}
$$

Summary table of secant slopes:

| Increment $h$ | $2 + h$ | $f(2 + h)$ | Difference $f(2 + h) - f(2)$ | Difference Quotient $Q(h)$ | Error $\lvert Q(h) - f'(2) \rvert$ |
|:---|:---|:---|:---|:---|:---|
| $1$ | $3$ | $1$ | $2$ | $2.00$ | $1.00$ |
| $0.1$ | $2.1$ | $-0.89$ | $0.11$ | $1.10$ | $0.10$ |
| $0.01$ | $2.01$ | $-0.9899$ | $0.0101$ | $1.01$ | $0.01$ |

![Secant line approaching tangent line at x_0 = 2 as h approaches 0](images/problem_15_secants.png)

3. **Comparison and Explanation (Observation vs. Limit Proof):**
- **Consistency with the Definition:**
As $h$ shrinks through $1 \to 0.1 \to 0.01$, the difference quotient values $2.00 \to 1.10 \to 1.01$ decrease steadily and close in on the exact derivative $f'(2) = 1$, with error decreasing proportionally to $h$. Geometrically, the secant lines through $(2, -1)$ and $(2+h, f(2+h))$ rotate progressively closer to the tangent line $y = x - 3$ of slope $1$.
- **Why a Few Computations Do Not Replace a Limit Argument:**
1. **Finite Sampling vs. Infinite Neighborhood:** Evaluating three discrete positive values ($h = 1, 0.1, 0.01$) leaves infinitely many values of $h$ uninspected between them and arbitrarily close to $0$.
2. **One-Sided vs. Two-Sided Approach:** Testing only $h > 0$ examines only the right-hand behavior ($h \to 0^+$). As demonstrated by piecewise corner functions (such as Problem 14 with $a \neq 0$), a function could exhibit clean convergence from $h > 0$ while approaching a completely different slope from $h < 0$, causing the two-sided derivative not to exist.
3. **Small Perturbations Can Hide Nondifferentiability (or Shift the Derivative):** Consider the perturbed function $g(x) = f(x) + 10^{-5}\lvert x - 2 \rvert$. Because $10^{-5}\lvert x - 2 \rvert$ is tiny near $x_0 = 2$ and $g(2) = f(2) = -1$, evaluating the difference quotient at $h = 1, 0.1, 0.01$ yields $2.00001$, $1.10001$, and $1.01001$, which closely resemble the values for $f$. However, $g$ is **not** differentiable at $x = 2$. Using $\lvert h \rvert = h$ for $h > 0$ and $\lvert h \rvert = -h$ for $h < 0$, the one-sided limits of the difference quotient are:

$$
\begin{aligned}
\lim_{h \to 0^+} \frac{g(2 + h) - g(2)}{h} &= \lim_{h \to 0^+} \frac{(f(2 + h) - f(2)) + 10^{-5}\lvert h \rvert}{h} \\
&= \lim_{h \to 0^+} \left(\frac{f(2 + h) - f(2)}{h} + 10^{-5}\right) \\
&= f'(2) + 10^{-5} = 1 + 10^{-5}
\end{aligned}
$$

$$
\begin{aligned}
\lim_{h \to 0^-} \frac{g(2 + h) - g(2)}{h} &= \lim_{h \to 0^-} \frac{(f(2 + h) - f(2)) + 10^{-5}\lvert h \rvert}{h} \\
&= \lim_{h \to 0^-} \left(\frac{f(2 + h) - f(2)}{h} - 10^{-5}\right) \\
&= f'(2) - 10^{-5} = 1 - 10^{-5}
\end{aligned}
$$

Since $1 + 10^{-5} \neq 1 - 10^{-5}$, the two-sided limit $\lim_{h \to 0} \frac{g(2 + h) - g(2)}{h}$ does not exist, so $g$ fails to be differentiable at $x = 2$. (By contrast, a rapid smooth perturbation such as $s(x) = f(x) + 10^{-5}\sin(100\pi(x - 2))$ *is* smooth and differentiable everywhere—its derivative at $x = 2$ is $s'(2) = 1 + 10^{-3}\pi$—even though the sine term vanishes at $h = 1, 0.1, 0.01$ and thus produces deceptive numerical approximations $2, 1.1, 1.01$.)
4. **Role of the Analytical Limit:** Only an algebraic limit derivation proves the statement for *all* $h \neq 0$ simultaneously:

$$
\frac{f(2 + h) - f(2)}{h} = \frac{[(2 + h)^2 - 3(2 + h) + 1] - (-1)}{h} = \frac{h + h^2}{h} = 1 + h \xrightarrow{\;h \to 0\;} 1
$$

## Final Answer

$$
\mathrm{Chosen\ function\ and\ point:} \quad f(x) = x^2 - 3x + 1, \quad x_0 = 2
$$

$$
f'(2) = 1
$$

$$
Q(1) = 2, \qquad Q(0.1) = 1.1, \qquad Q(0.01) = 1.01
$$

The sequence $2 \to 1.1 \to 1.01$ is consistent with $\lim_{h\to0} Q(h) = 1$, but a proof requires evaluating the two-sided limit across all $h \neq 0$ rather than finitely many positive steps.
