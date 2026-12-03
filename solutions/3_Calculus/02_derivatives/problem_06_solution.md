# Problem 06 Solution

## Question
For

$$
f(x)=x\sin x+\cos x
$$

compute the derivative and simplify the result. Then compute $f'(0)$ and interpret the direction of the tangent line at that point.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Sum and Product Rules: Differentiate the first term $x \sin x$ via $[u(x)v(x)]' = u'(x)v(x) + u(x)v'(x)$, then add the derivative of $\cos x$.
- Basic Trigonometric Derivatives:

$$
\frac{d}{dx}(\sin x) = \cos x, \qquad \frac{d}{dx}(\cos x) = -\sin x
$$

- Horizontal Tangent Criterion: When $f'(a) = 0$, the tangent line at $(a, f(a))$ has zero slope and is strictly horizontal ($y = f(a)$).
- Formatting Standards: Display math blocks (`$$ ... $$`) separated by blank lines, multiline derivations in `aligned`, and no `\text` macros.

## Solution
1. **Domain and Differentiation Setup:**
Both $x$, $\sin x$, and $\cos x$ are defined and differentiable everywhere on $\mathbb{R}$, so $f(x) = x\sin x + \cos x$ has domain $\mathbb{R}$ and is differentiable on $\mathbb{R}$.
To differentiate the first term $x \sin x$, let $u(x) = x$ and $v(x) = \sin x$, with $u'(x) = 1$ and $v'(x) = \cos x$.

2. **Compute and Simplify $f'(x)$:**
Apply the sum rule, product rule, and trigonometric derivative formulas:

$$
\begin{aligned}
f'(x) &= \frac{d}{dx}(x \sin x) + \frac{d}{dx}(\cos x) \\
      &= \left[(1)\sin x + x(\cos x)\right] + (-\sin x) \\
      &= \sin x + x\cos x - \sin x \\
      &= (\sin x - \sin x) + x\cos x \\
      &= x \cos x
\end{aligned}
$$

The $\sin x$ and $-\sin x$ terms cancel completely, leaving the simplified derivative $f'(x) = x\cos x$ (defined for all $x \in \mathbb{R}$).

3. **Compute $f'(0)$ and Interpret the Tangent Direction:**
Substitute $x = 0$ into $f'(x) = x\cos x$:

$$
\begin{aligned}
f'(0) &= 0 \cdot \cos(0) \\
      &= 0 \cdot 1 \\
      &= 0
\end{aligned}
$$

Evaluate the point of tangency:

$$
f(0) = 0 \cdot \sin(0) + \cos(0) = 0 + 1 = 1
$$

- **Geometric Direction of the Tangent Line:**
Because $f'(0) = 0$, the tangent line to the graph at $(0, 1)$ has slope $m = 0$. Therefore, the tangent line is **horizontal** (parallel to the $x$-axis), with equation $y = 1$.

![Graph of f(x) = x sin x + cos x and horizontal tangent at x = 0](images/problem_06_tangent.png)

## Final Answer

$$
f'(x) = x\cos x \quad (x \in \mathbb{R})
$$

$$
f'(0) = 0
$$

At $(0, 1)$, the tangent line is horizontal (parallel to the $x$-axis) with equation $y = 1$.
