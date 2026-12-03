# Problem 02 Solution

## Question
For

$$
f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}
$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Exponent Conversion Identities: Rewrite roots and reciprocals as fractional or negative powers before differentiating:

$$
\sqrt{x} = x^{1/2}, \qquad \frac{1}{x^k} = x^{-k}
$$

- General Power Rule: Valid for any real exponent $r \in \mathbb{R}$ on the open interval where the expression and resulting power are defined:

$$
\frac{d}{dx}(x^r) = r x^{r-1}
$$

- Domain Tracking: Identify all constraints imposed by even roots (radicand $\ge 0$) and denominators (denominator $\neq 0$) both before and after differentiation.
- Formatting Standards: Display math blocks (`$$ ... $$`) separated by blank lines, multiline derivations in `aligned`, and no `\text` macros.

## Solution
1. **Part 1: Rewrite the Function Using Powers:**
Convert the square root $\sqrt{x}$ to $x^{1/2}$ and the reciprocal $\frac{1}{x^2}$ to $x^{-2}$:

$$
\begin{aligned}
f(x) &= 2\sqrt{x} - \frac{3}{x^2} + x^{3/2} \\
     &= 2x^{1/2} - 3x^{-2} + x^{3/2}
\end{aligned}
$$

2. **Part 2: Determine the Domain of $f$:**
Analyze the domain requirements of each term in $f(x)$:
- The term $2\sqrt{x} = 2x^{1/2}$ requires $x \ge 0$.
- The term $-\frac{3}{x^2}$ requires $x^2 \neq 0$, which means $x \neq 0$.
- The term $x^{3/2} = (\sqrt{x})^3$ requires $x \ge 0$.

Taking the intersection of $\{x \in \mathbb{R} : x \ge 0\}$ and $\{x \in \mathbb{R} : x \neq 0\}$ strictly excludes $0$, leaving all strictly positive real numbers:

$$
D_f = \{x \in \mathbb{R} : x > 0\} = (0, \infty)
$$

3. **Part 3: Compute the Derivative $f'(x)$:**
Apply the sum, difference, constant multiple, and power rules for $x \in (0, \infty)$:

$$
\begin{aligned}
f'(x) &= \frac{d}{dx}\left(2x^{1/2} - 3x^{-2} + x^{3/2}\right) \\
      &= 2\left(\frac{1}{2} x^{\frac{1}{2} - 1}\right) - 3\left(-2 x^{-2 - 1}\right) + \frac{3}{2} x^{\frac{3}{2} - 1} \\
      &= \left(2 \cdot \frac{1}{2}\right) x^{-1/2} + (-3)(-2) x^{-3} + \frac{3}{2} x^{1/2} \\
      &= x^{-1/2} + 6x^{-3} + \frac{3}{2} x^{1/2}
\end{aligned}
$$

Rewriting back in root and fraction form:

$$
f'(x) = \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}
$$

4. **Part 4: Compare the Domain of $f$ with the Domain of $f'$:**
Analyze the domain requirements of each term in $f'(x)$:
- The term $\frac{1}{\sqrt{x}}$ requires $x > 0$ (both non-negative for the square root and non-zero for the denominator).
- The term $\frac{6}{x^3}$ requires $x \neq 0$.
- The term $\frac{3}{2}\sqrt{x}$ requires $x \ge 0$.

Intersecting these requirements gives:

$$
D_{f'} = (0, \infty)
$$

- **Comparison:** The domain of the derivative $D_{f'} = (0, \infty)$ is **identical** to the domain of the original function $D_f = (0, \infty)$.
Notice that differentiating $\sqrt{x}$ turns $x^{1/2}$ (defined for $x \ge 0$) into $\frac{1}{2\sqrt{x}}$ (defined only for $x > 0$), which would normally remove the endpoint $x = 0$; however, because $x = 0$ was already excluded from $D_f$ by the fraction $-\frac{3}{x^2}$, no extra boundary point is lost here.

## Final Answer

$$
\mathrm{Power\ form:} \quad f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}
$$

$$
\mathrm{Domain\ of\ } f: \quad D_f = (0, \infty)
$$

$$
\mathrm{Derivative:} \quad f'(x) = x^{-1/2} + 6x^{-3} + \frac{3}{2}x^{1/2} = \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}
$$

$$
\mathrm{Domain\ comparison:} \quad D_{f'} = (0, \infty) = D_f
$$
