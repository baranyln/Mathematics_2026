# Problem 07 Solution

## Question
For

$$
f(x)=\sin(x^2+1)
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Chain Rule for Trigonometric Compositions: For $f(x) = g(u(x))$:

$$
f'(x) = g'(u(x)) \cdot u'(x)
$$

- Derivative of Sine:

$$
\frac{d}{du}(\sin u) = \cos u
$$

- Formatting Standards: Display math blocks (`$$ ... $$`) separated by blank lines, multiline derivations in `aligned`, and no `\text` macros.

## Solution
1. **Domain and Layer Identification:**
Both $u(x) = x^2 + 1$ and $g(u) = \sin u$ are defined and differentiable everywhere on $\mathbb{R}$, so $f(x) = \sin(x^2 + 1)$ is differentiable on all of $\mathbb{R}$.
Identify the layers of the composition $f(x) = g(u(x))$:
- **Outer function:** $g(u) = \sin u$
- **Inner function:** $u(x) = x^2 + 1$

2. **Compute Layer Derivatives and Apply the Chain Rule:**
- Derivative of the outer function:

$$
g'(u) = \frac{d}{du}(\sin u) = \cos u \implies g'(u(x)) = \cos(x^2 + 1)
$$

- Derivative of the inner function:

$$
u'(x) = \frac{d}{dx}(x^2 + 1) = 2x + 0 = 2x
$$

Combine via the Chain Rule $f'(x) = g'(u(x)) \cdot u'(x)$:

$$
\begin{aligned}
f'(x) &= \cos(x^2 + 1) \cdot (2x) \\
      &= 2x \cos(x^2 + 1)
\end{aligned}
$$

3. **Evaluate $f'(0)$ and Determine Its Sign:**
Substitute $x = 0$ into $f'(x)$:

$$
\begin{aligned}
f'(0) &= 2(0)\cos(0^2 + 1) \\
      &= 0 \cdot \cos(1) \\
      &= 0
\end{aligned}
$$

- **Sign Determination:**
Because $f'(0) = 0$, the value is **zero** (it is neither positive nor negative). Geometrically, the tangent line to the curve at $(0, \sin 1)$ is horizontal with slope $0$.

## Final Answer

$$
\mathrm{Outer\ function:} \quad g(u) = \sin u
$$

$$
\mathrm{Inner\ function:} \quad u(x) = x^2 + 1, \qquad u'(x) = 2x
$$

$$
f'(x) = 2x\cos(x^2 + 1) \quad (x \in \mathbb{R})
$$

$$
f'(0) = 0 \quad \mathrm{(zero;\ neither\ positive\ nor\ negative)}
$$
