# Problem 12 Solution

## Question
For

$$
f(x)=(x^2+1)^3e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Hierarchical Rule Selection (Outer Structure First):
  Identify the top-level algebraic operation linking the major components (here, multiplication between $(x^2+1)^3$ and $e^x$), then apply the inner rule (Chain Rule) to differentiate each composite factor.
- Product Rule & Chain Rule:

$$
[u(x) v(x)]' = u'(x)v(x) + u(x)v'(x), \qquad \frac{d}{dx}[g(w(x))] = g'(w(x)) w'(x)
$$

- Factoring Common Terms: Factor out the lowest power of common binomial expressions and shared exponential factors to express $f'(x)$ in clean factored form.
- Formatting Standards: Display math blocks (`$$ ... $$`) separated by blank lines, multiline derivations in `aligned`, and no `\text` macros.

## Solution
1. **Domain and Differentiation Plan:**
Both $(x^2 + 1)^3$ and $e^x$ are defined and differentiable for all $x \in \mathbb{R}$, so $f(x) = (x^2 + 1)^3 e^x$ has domain and differentiability domain $\mathbb{R}$.

**Differentiation Plan:**
1. **Rule for the whole expression (Top-Level):** The overall expression is a product $f(x) = u(x) \cdot v(x)$, where $u(x) = (x^2 + 1)^3$ and $v(x) = e^x$. Therefore, the **Product Rule** applies first to the whole function:

$$
f'(x) = u'(x)v(x) + u(x)v'(x)
$$

2. **Rule for the first factor $u(x) = (x^2 + 1)^3$:** Because $u(x)$ is a composite power of a quadratic polynomial (outer function $w^3$, inner function $w(x) = x^2 + 1$), the **Chain Rule** applies to compute $u'(x)$.
3. **Rule for the second factor $v(x) = e^x$:** The basic natural exponential rule gives $v'(x) = e^x$.
4. **Algebraic Organization:** Factor out the shared expressions $(x^2 + 1)^2$ and $e^x$ from the resulting sum.

2. **Step-by-Step Computation of Factor Derivatives:**
- Differentiate $u(x) = (x^2 + 1)^3$ via the Chain Rule:

$$
\begin{aligned}
u'(x) &= 3(x^2 + 1)^{3-1} \cdot \frac{d}{dx}(x^2 + 1) \\
      &= 3(x^2 + 1)^2 \cdot (2x) \\
      &= 6x(x^2 + 1)^2
\end{aligned}
$$

- Differentiate $v(x) = e^x$:

$$
v'(x) = e^x
$$

3. **Combine via the Product Rule and Factor Common Terms:**
Substitute $u, u', v, v'$ into the Product Rule:

$$
\begin{aligned}
f'(x) &= u'(x)v(x) + u(x)v'(x) \\
      &= 6x(x^2 + 1)^2 e^x + (x^2 + 1)^3 e^x
\end{aligned}
$$

Identify the common factors in both terms: $(x^2 + 1)^2$ (lowest power of $x^2+1$) and $e^x$. Factoring them out:

$$
\begin{aligned}
f'(x) &= (x^2 + 1)^2 e^x \left[6x + (x^2 + 1)\right] \\
      &= (x^2 + 1)^2 (x^2 + 6x + 1) e^x, \qquad x \in \mathbb{R}
\end{aligned}
$$

## Final Answer

$$
f'(x) = (x^2 + 1)^2 (x^2 + 6x + 1) e^x \quad (x \in \mathbb{R})
$$
