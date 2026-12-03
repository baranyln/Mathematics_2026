# Problem 03 Solution

## Question
For

$$
f(x)=(x^2+1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x)\stackrel{?}{=}(2x)e^x
$$

and explain which term is missing.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Product Rule: For two differentiable functions $u(x)$ and $v(x)$, the derivative of their product is NOT the product of their derivatives; instead:

$$
[u(x) v(x)]' = u'(x) v(x) + u(x) v'(x)
$$

- Derivative of the Natural Exponential Function:

$$
\frac{d}{dx}(e^x) = e^x
$$

- Error Analysis: Comparing $[u(x)v(x)]'$ against $u'(x)v'(x)$ highlights that multiplying the individual derivatives ignores the rate-of-change contribution from varying one factor while holding the other constant.
- Formatting Standards: Display math blocks (`$$ ... $$`) separated by blank lines, multiline derivations in `aligned`, and no `\text` macros.

## Solution
1. **Domain and Product Rule Setup:**
Both $u(x) = x^2 + 1$ and $v(x) = e^x$ are differentiable on the entire real line $\mathbb{R}$, so $f(x) = (x^2 + 1)e^x$ is differentiable on $\mathbb{R}$.
Because $f(x)$ is a product of two non-constant functions of $x$, we must apply the Product Rule:

$$
f'(x) = u'(x)v(x) + u(x)v'(x)
$$

Compute the individual factor derivatives:

$$
u(x) = x^2 + 1 \implies u'(x) = 2x + 0 = 2x
$$

$$
v(x) = e^x \implies v'(x) = e^x
$$

2. **Step-by-Step Computation of $f'(x)$:**
Substitute $u, u', v, v'$ into the Product Rule formula:

$$
\begin{aligned}
f'(x) &= (2x)e^x + (x^2 + 1)e^x \\
      &= \left(2x + x^2 + 1\right)e^x \\
      &= (x^2 + 2x + 1)e^x
\end{aligned}
$$

Recognizing the perfect square trinomial $x^2 + 2x + 1 = (x + 1)^2$:

$$
f'(x) = (x + 1)^2 e^x
$$

3. **Comparison with the Incorrect Formula:**
Consider the mistaken expression:

$$
f_{\mathrm{wrong}}'(x) = (2x)e^x
$$

Subtract this incorrect result from the true derivative:

$$
\begin{aligned}
f'(x) - f_{\mathrm{wrong}}'(x) &= \left[(2x)e^x + (x^2 + 1)e^x\right] - (2x)e^x \\
&= (x^2 + 1)e^x
\end{aligned}
$$

- **Which term is missing and why:**
1. The missing term is **$(x^2 + 1)e^x$**, which equals $u(x) v'(x)$.
2. The erroneous formula $(2x)e^x$ corresponds to mistakenly replacing the product derivative $[u(x)v(x)]'$ with the naive product $u'(x)v'(x) = (2x)(e^x)$, effectively treating $e^x$ as its own derivative without summing both parts of the Product Rule (or equivalently treating $e^x$ as if it were a constant when differentiating $x^2 + 1$).
3. Because $e^x$ is strictly positive ($e^x > 0$ for all $x$) and $x^2 + 1 \ge 1$, the missing term $(x^2 + 1)e^x$ is always strictly positive and never zero.

## Final Answer

$$
f'(x) = (x^2 + 2x + 1)e^x = (x + 1)^2 e^x \quad (x \in \mathbb{R})
$$

Compared with $(2x)e^x$, the missing term is $(x^2 + 1)e^x = u(x)v'(x)$, which is required by the Product Rule.
