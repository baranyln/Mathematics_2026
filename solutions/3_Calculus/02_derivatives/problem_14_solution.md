# Problem 14 Solution

## Question
Investigate the behavior at $x=0$ of

$$
f(x)=
\begin{cases}
x^2,&x\ge0, \\
ax,&x<0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Continuity at a Point $x = 0$:

$$
\lim_{x\to0^-} f(x) = \lim_{x\to0^+} f(x) = f(0)
$$

- Differentiability at $x = 0$ via One-Sided Derivatives:
  The function $f$ is differentiable at $0$ if and only if both the right-hand derivative $f'_+(0)$ and left-hand derivative $f'_-(0)$ exist finitely and are equal:

$$
f'_+(0) = \lim_{h\to0^+} \frac{f(0+h) - f(0)}{h}, \qquad f'_-(0) = \lim_{h\to0^-} \frac{f(0+h) - f(0)}{h}
$$

- Piecewise Formatting: Place every branch of `cases` on its own source line ending in `\\`.
- Formatting Standards: Display math blocks (`$$ ... $$`) separated by blank lines, multiline derivations in `aligned`, and no `\text` macros.

## Solution
1. **Domain and Continuity Analysis at $x = 0$:**
The piecewise function $f(x)$ is defined for all $x \in \mathbb{R}$ and for every parameter $a \in \mathbb{R}$.
To test continuity at $x = 0$, compute the function value and both one-sided limits:
- Function value (using the $x \ge 0$ branch):

$$
f(0) = 0^2 = 0
$$

- Right-hand limit ($x > 0$ uses $x^2$):

$$
\lim_{x\to0^+} f(x) = \lim_{x\to0^+} x^2 = 0^2 = 0
$$

- Left-hand limit ($x < 0$ uses $ax$):

$$
\lim_{x\to0^-} f(x) = \lim_{x\to0^-} (ax) = a(0) = 0
$$

Since $\lim_{x\to0^-} f(x) = 0 = \lim_{x\to0^+} f(x) = f(0)$ regardless of the value of $a$, the function $f(x)$ is **continuous at $x = 0$ for all $a \in \mathbb{R}$**.

2. **One-Sided Derivatives at $x = 0$:**
Compute the right-hand and left-hand derivatives directly from the limit definitions at $x = 0$:

- **Right-hand derivative ($h > 0$, so $f(h) = h^2$):**

$$
\begin{aligned}
f'_+(0) &= \lim_{h\to0^+} \frac{f(0 + h) - f(0)}{h} \\
        &= \lim_{h\to0^+} \frac{h^2 - 0}{h} \\
        &= \lim_{h\to0^+} h \\
        &= 0
\end{aligned}
$$

Thus, $f'_+(0) = 0$ exists for all $a \in \mathbb{R}$.

- **Left-hand derivative ($h < 0$, so $f(h) = ah$):**

$$
\begin{aligned}
f'_-(0) &= \lim_{h\to0^-} \frac{f(0 + h) - f(0)}{h} \\
        &= \lim_{h\to0^-} \frac{ah - 0}{h} \\
        &= \lim_{h\to0^-} a \\
        &= a
\end{aligned}
$$

Thus, $f'_-(0) = a$ exists for all $a \in \mathbb{R}$.

- **Agreement of One-Sided Derivatives:**
Both one-sided derivatives exist finitely for **all $a \in \mathbb{R}$**. However, they agree if and only if:

$$
f'_-(0) = f'_+(0) \iff a = 0
$$

3. **Differentiability and Why Continuity Alone Is Not Sufficient:**
- **Differentiability at $x = 0$:**
A function is differentiable at $x = 0$ if and only if the two-sided limit $\lim_{h\to0} \frac{f(h) - f(0)}{h}$ exists finitely, which holds precisely when $f'_-(0) = f'_+(0)$. Therefore, $f$ is differentiable at $x = 0$ **if and only if $a = 0$** (in which case $f'(0) = 0$).
- **Why continuity alone is not sufficient:**
Continuity at $x = 0$ only guarantees that the left and right pieces meet at the exact same *height* $(0, 0)$ with no break or jump. Differentiability is a strictly stronger geometric condition requiring that the two pieces also meet with the same *slope* (smoothly, with a unique tangent line).
When $a \neq 0$, the graph is unbroken at $(0, 0)$, but the linear ray $y = ax$ arrives from the left with non-zero slope $a$, whereas the parabola $y = x^2$ departs to the right with horizontal slope $0$. This creates a **sharp corner** at $(0, 0)$ where no unique tangent line exists, so the function is continuous everywhere yet fails to be differentiable at $x = 0$.

![Comparison of piecewise function f(x) at x = 0 for a = 0 (smooth) vs a != 0 (corner)](images/problem_14_piecewise.png)

## Final Answer

$$
\mathrm{Continuous\ at\ } x = 0: \quad \mathrm{all\ } a \in \mathbb{R}
$$

$$
\mathrm{One-sided\ derivatives\ exist:} \quad \mathrm{all\ } a \in \mathbb{R} \quad \left(f'_+(0) = 0, \; f'_-(0) = a\right)
$$

$$
\mathrm{One-sided\ derivatives\ agree\ and\ } f \mathrm{\ is\ differentiable\ at\ } x = 0: \quad a = 0 \quad \left(f'(0) = 0\right)
$$
