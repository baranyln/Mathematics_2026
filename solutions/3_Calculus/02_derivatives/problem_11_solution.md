# Problem 11 Solution

## Question
Using only

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Limit Definition of the Derivative:

$$
f'(x) = \lim_{h\to0} \frac{f(x+h) - f(x)}{h}
$$

- Algebraic Simplification Before Taking the Limit: For $h \neq 0$, expand $f(x+h)$, cancel constant and lower terms, factor out $h$ in the numerator, and cancel $h$ from numerator and denominator to remove the $\frac{0}{0}$ indeterminate form before passing to $h \to 0$.
- Formatting Standards: Display math blocks (`$$ ... $$`) separated by blank lines, multiline derivations in `aligned`, and no `\text` macros.

## Solution
1. **Domain and Difference Quotient Setup:**
The function $f(x) = x^2$ is defined for all $x \in \mathbb{R}$.
For any non-zero increment $h \neq 0$, compute $f(x + h)$:

$$
f(x + h) = (x + h)^2 = x^2 + 2xh + h^2
$$

Substitute $f(x + h)$ and $f(x) = x^2$ into the difference quotient:

$$
\frac{f(x + h) - f(x)}{h} = \frac{(x + h)^2 - x^2}{h}
$$

Directly setting $h = 0$ would yield the indeterminate form $\frac{x^2 - x^2}{0} = \frac{0}{0}$, so we must simplify algebraically for $h \neq 0$ before taking the limit.

2. **Step-by-Step Limit Derivation:**
Expand the numerator and simplify:

$$
\begin{aligned}
\frac{f(x + h) - f(x)}{h} &= \frac{(x^2 + 2xh + h^2) - x^2}{h} \\
                          &= \frac{2xh + h^2}{h} \\
                          &= \frac{h(2x + h)}{h}
\end{aligned}
$$

Since the limit as $h \to 0$ evaluates the quotient on a punctured neighborhood where $h \neq 0$, we may cancel the common non-zero factor $h$:

$$
\frac{h(2x + h)}{h} = 2x + h, \qquad h \neq 0
$$

Now take the limit as $h \to 0$:

$$
\begin{aligned}
f'(x) &= \lim_{h\to0} \frac{f(x + h) - f(x)}{h} \\
      &= \lim_{h\to0} (2x + h) \\
      &= 2x + 0 \\
      &= 2x
\end{aligned}
$$

This limit exists for every $x \in \mathbb{R}$, so $f'(x) = 2x$ with domain $\mathbb{R}$.

3. **Comparison with the Power Rule & Role of the Limit:**
- **Comparison with the Power Rule:**
Applying the power rule $\frac{d}{dx}(x^n) = n x^{n-1}$ for $n = 2$:

$$
\frac{d}{dx}(x^2) = 2x^{2-1} = 2x^1 = 2x
$$

The limit definition reproduces the exact same formula $2x$—indeed, the general power rule for integer exponents is proved precisely by this difference-quotient expansion (via the binomial theorem).
- **Where the limit is used in the calculation:**
The limit is actively used in two critical places:
1. **Before canceling $h$:** Because the limit $\lim_{h\to0}$ examines values strictly approaching $0$ ($h \neq 0$), we are legally allowed to cancel $h$ from $\frac{h(2x+h)}{h}$ to obtain $2x + h$.
2. **Final evaluation step ($\lim_{h\to0} (2x + h) = 2x$):** After cancellation, the expression $2x + h$ represents the slope of the secant line through $(x, x^2)$ and $(x+h, (x+h)^2)$. Passing to the limit $h \to 0$ drives the residual term $h$ to $0$, turning the average rate of change (secant slope) into the exact instantaneous rate of change (tangent slope) $2x$.

## Final Answer

$$
f'(x) = \lim_{h\to0} \frac{(x+h)^2 - x^2}{h} = \lim_{h\to0} (2x + h) = 2x \quad (x \in \mathbb{R})
$$
