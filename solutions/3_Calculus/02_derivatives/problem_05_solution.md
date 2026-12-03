# Problem 05 Solution

## Question
For

$$
f(x)=(3x^2-2x+1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Chain Rule for Function Compositions: If $f(x) = g(u(x))$ where $u$ is differentiable at $x$ and $g$ is differentiable at $u = u(x)$, then:

$$
f'(x) = g'(u(x)) \cdot u'(x) \qquad \left(\mathrm{or\ } \frac{df}{dx} = \frac{dg}{du} \cdot \frac{du}{dx}\right)
$$

- Differentiating the Outer Power Layer: Hold the inner polynomial fixed while applying the power rule to the outer exponent, then multiply by the derivative of the inner polynomial.
- Formatting Standards: Display math blocks (`$$ ... $$`) separated by blank lines, multiline derivations in `aligned`, and no `\text` macros.

## Solution
1. **Domain and Identification of Inner and Outer Functions:**
Since $3x^2 - 2x + 1$ is a polynomial, $f(x) = (3x^2 - 2x + 1)^5$ is defined and differentiable for all $x \in \mathbb{R}$.
Write $f(x) = g(u(x))$ as a composition of two functions:
- **Inner function:**

$$
u(x) = 3x^2 - 2x + 1
$$

- **Outer function:**

$$
g(u) = u^5
$$

2. **Compute Derivatives of the Inner and Outer Functions:**
- Derivative of the outer function with respect to $u$:

$$
g'(u) = \frac{d}{du}(u^5) = 5u^{5-1} = 5u^4
$$

Evaluating at $u = u(x) = 3x^2 - 2x + 1$:

$$
g'(u(x)) = 5(3x^2 - 2x + 1)^4
$$

- Derivative of the inner function with respect to $x$:

$$
\begin{aligned}
u'(x) &= \frac{d}{dx}(3x^2 - 2x + 1) \\
      &= 3(2x) - 2(1) + 0 \\
      &= 6x - 2
\end{aligned}
$$

3. **Combine Using the Chain Rule:**
Multiply the outer derivative (evaluated at the inner expression) by the inner derivative:

$$
\begin{aligned}
f'(x) &= g'(u(x)) \cdot u'(x) \\
      &= 5(3x^2 - 2x + 1)^4 \cdot (6x - 2)
\end{aligned}
$$

Factoring $2$ out of $(6x - 2) = 2(3x - 1)$ gives a clean factored form:

$$
\begin{aligned}
f'(x) &= 5 \cdot 2 (3x - 1)(3x^2 - 2x + 1)^4 \\
      &= 10(3x - 1)(3x^2 - 2x + 1)^4
\end{aligned}
$$

4. **Origin of the Additional Factor $(6x - 2)$:**
- Differentiating $u^5$ alone with respect to $u$ only measures how fast the fifth power changes relative to $u$ ($\frac{dg}{du} = 5u^4$).
- However, $u$ itself is not equal to $x$; $u(x) = 3x^2 - 2x + 1$ changes at its own rate $\frac{du}{dx} = 6x - 2$ whenever $x$ changes.
- By the Chain Rule, a small change $\Delta x$ produces $\Delta u \approx u'(x)\Delta x$, which in turn produces $\Delta f \approx g'(u)\Delta u \approx g'(u(x)) u'(x) \Delta x$. Dividing by $\Delta x$ yields the multiplicative factor $u'(x) = 6x - 2$.

## Final Answer

$$
\mathrm{Inner\ function:} \quad u(x) = 3x^2 - 2x + 1, \qquad u'(x) = 6x - 2
$$

$$
\mathrm{Outer\ function:} \quad g(u) = u^5, \qquad g'(u) = 5u^4
$$

$$
f'(x) = 5(3x^2 - 2x + 1)^4 (6x - 2) = 10(3x - 1)(3x^2 - 2x + 1)^4 \quad (x \in \mathbb{R})
$$
