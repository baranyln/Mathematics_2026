# Problem 09 Solution

## Question
For

$$
f(x)=\ln(x^2+1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Domain Check for Logarithms: $\ln(u(x))$ requires $u(x) > 0$. Here $x^2 + 1 \ge 1 > 0$ for all $x \in \mathbb{R}$.
- Chain Rule for Natural Logarithm:

$$
\frac{d}{dx}\left[\ln(u(x))\right] = \frac{1}{u(x)} \cdot u'(x) = \frac{u'(x)}{u(x)}
$$

- First-Derivative Sign Test:
  - $f'(x) < 0$ on an interval $\implies$ $f$ is strictly decreasing on that interval.
  - $f'(x) > 0$ on an interval $\implies$ $f$ is strictly increasing on that interval.
  - $f'(c) = 0$ with a sign change from negative to positive $\implies$ $f$ has a local (and here global) minimum at $c$.
- Formatting Standards: Display math blocks (`$$ ... $$`) separated by blank lines, multiline derivations in `aligned`, and no `\text` macros.

## Solution
1. **Domain and Chain Rule Setup:**
Since $x^2 \ge 0$ for all $x \in \mathbb{R}$, we have $x^2 + 1 \ge 1 > 0$ everywhere. Therefore, $f(x) = \ln(x^2 + 1)$ is defined and differentiable for all $x \in \mathbb{R}$ ($D_f = \mathbb{R}$).
Let the inner function be $u(x) = x^2 + 1$, with $u'(x) = 2x$, and outer function $g(u) = \ln u$, with $g'(u) = \frac{1}{u}$.

2. **Compute the Derivative $f'(x)$:**
Apply the Chain Rule:

$$
\begin{aligned}
f'(x) &= \frac{1}{x^2 + 1} \cdot \frac{d}{dx}(x^2 + 1) \\
      &= \frac{1}{x^2 + 1} \cdot (2x) \\
      &= \frac{2x}{x^2 + 1}, \qquad x \in \mathbb{R}
\end{aligned}
$$

Because $x^2 + 1 \ge 1 > 0$, the denominator never vanishes, so $D_{f'} = \mathbb{R}$.

3. **Sign Analysis of $f'(x)$:**
Because the denominator $x^2 + 1$ is strictly positive for every real $x$, the sign of $f'(x) = \frac{2x}{x^2+1}$ is determined solely by the sign of the numerator $2x$:
- **For $x < 0$:** $2x < 0$ and $x^2 + 1 > 0$, so:

$$
f'(x) = \frac{2x}{x^2 + 1} < 0 \quad (\mathrm{negative})
$$

- **For $x = 0$:**

$$
f'(0) = \frac{2(0)}{0^2 + 1} = \frac{0}{1} = 0 \quad (\mathrm{zero})
$$

- **For $x > 0$:** $2x > 0$ and $x^2 + 1 > 0$, so:

$$
f'(x) = \frac{2x}{x^2 + 1} > 0 \quad (\mathrm{positive})
$$

4. **Qualitative Behavior Around Zero:**
- For $x < 0$, $f'(x) < 0$, meaning $f(x)$ is **strictly decreasing** as $x$ approaches $0$ from the left.
- At $x = 0$, $f'(0) = 0$ and $f(0) = \ln(0^2 + 1) = \ln(1) = 0$, giving a horizontal tangent line $y = 0$.
- For $x > 0$, $f'(x) > 0$, meaning $f(x)$ is **strictly increasing** as $x$ moves away from $0$ to the right.
- Because $f'(x)$ changes sign from negative to positive at $x = 0$ (and $f(-x) = f(x)$ is symmetric/even), the function achieves a **smooth local and global minimum** at $(0, 0)$, forming a symmetric valley around the $y$-axis.

![Graph of f(x) = ln(x^2 + 1) and f'(x) = 2x/(x^2 + 1)](images/problem_09_ln_and_deriv.png)

## Final Answer

$$
f'(x) = \frac{2x}{x^2 + 1} \quad (x \in \mathbb{R})
$$

$$
\mathrm{Sign\ of\ } f'(x): \quad
\begin{cases}
f'(x) < 0 & \mathrm{for\ } x < 0 \quad (f \mathrm{\ strictly\ decreasing}), \\
f'(0) = 0 & \mathrm{at\ } x = 0 \quad (\mathrm{global\ minimum\ at\ } (0, 0)), \\
f'(x) > 0 & \mathrm{for\ } x > 0 \quad (f \mathrm{\ strictly\ increasing}).
\end{cases}
$$
