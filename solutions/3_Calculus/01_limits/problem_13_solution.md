# Problem 13 Solution

## Problem Statement
Using

$$
\lim_{x\to0}\frac{\sin x}{x}=1,
$$

compute

$$
\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.
$$

In each case, show how you reduce the expression to the fundamental limit.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- The Fundamental Trigonometric Limit:

$$
\lim_{u\to0} \frac{\sin u}{u} = 1
$$

- Scaling Transformation:
  To apply the fundamental limit to $\sin(kx)$, multiply and divide by the constant $k \neq 0$ so that the denominator matches the inner argument of the sine function:

$$
\frac{\sin(kx)}{x} = k \cdot \frac{\sin(kx)}{kx}
$$

  By the substitution $u = kx$, as $x \to 0$ we have $u \to 0$, giving:

$$
\lim_{x\to0} \frac{\sin(kx)}{x} = k \cdot \lim_{u\to0} \frac{\sin u}{u} = k \cdot 1 = k
$$

- Quotient of Sine Functions:
  Divide both numerator and denominator by $x$ to decompose the ratio into two independent standard limits:

$$
\frac{\sin(ax)}{\sin(bx)} = \frac{\frac{\sin(ax)}{x}}{\frac{\sin(bx)}{x}} = \frac{a \cdot \frac{\sin(ax)}{ax}}{b \cdot \frac{\sin(bx)}{bx}}
$$

- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Initial Substitution & Form Check:**
We examine two trigonometric limits as $x \to 0$:
- For $\frac{\sin 5x}{x}$: As $x \to 0$, $\sin(5 \cdot 0) = \sin 0 = 0$ and $x = 0$. Indeterminate form $\frac{0}{0}$.
- For $\frac{\sin 2x}{\sin 3x}$: As $x \to 0$, $\sin(2 \cdot 0) = 0$ and $\sin(3 \cdot 0) = 0$. Indeterminate form $\frac{0}{0}$.

Both limits are of indeterminate type $\frac{0}{0}$ and will be resolved by reduction to the reference limit $\lim_{u\to0} \frac{\sin u}{u} = 1$.

2. **Intermediate Calculations & Reductions:**

### Limit 1: $\lim_{x\to0}\frac{\sin5x}{x}$
- **Step 1: Match the argument:**
The argument of the sine function is $5x$. To form the ratio $\frac{\sin(5x)}{5x}$, multiply and divide the fraction by $5$:

$$
\frac{\sin 5x}{x} = 5 \cdot \frac{\sin 5x}{5x}
$$

- **Step 2: Change of variable:**
Let $u = 5x$.
As $x \to 0$, the new variable $u \to 0$.
Rewrite the limit:

$$
\begin{aligned}
\lim_{x\to0} \frac{\sin 5x}{x} &= \lim_{x\to0} \left[5 \cdot \frac{\sin 5x}{5x}\right] \\
&= 5 \cdot \lim_{u\to0} \frac{\sin u}{u}
\end{aligned}
$$

- **Step 3: Evaluate:**
Using the fundamental limit $\lim_{u\to0} \frac{\sin u}{u} = 1$:

$$
5 \cdot \lim_{u\to0} \frac{\sin u}{u} = 5 \cdot 1 = 5
$$

---

### Limit 2: $\lim_{x\to0}\frac{\sin2x}{\sin3x}$
- **Step 1: Divide numerator and denominator by $x$:**
Divide both the top and bottom of the fraction by $x$ (for $x \neq 0$):

$$
\frac{\sin 2x}{\sin 3x} = \frac{\frac{\sin 2x}{x}}{\frac{\sin 3x}{x}}
$$

- **Step 2: Introduce scaling constants to match arguments:**
In the numerator, multiply and divide by $2$:

$$
\frac{\sin 2x}{x} = 2 \cdot \frac{\sin 2x}{2x}
$$

In the denominator, multiply and divide by $3$:

$$
\frac{\sin 3x}{x} = 3 \cdot \frac{\sin 3x}{3x}
$$

The full expression becomes:

$$
\frac{\sin 2x}{\sin 3x} = \frac{2 \cdot \frac{\sin 2x}{2x}}{3 \cdot \frac{\sin 3x}{3x}} = \frac{2}{3} \cdot \frac{\frac{\sin 2x}{2x}}{\frac{\sin 3x}{3x}}
$$

- **Step 3: Evaluate using fundamental limits:**
Let $u = 2x$ (so $u \to 0$ as $x \to 0$) and $v = 3x$ (so $v \to 0$ as $x \to 0$):

$$
\lim_{x\to0} \frac{\sin 2x}{2x} = \lim_{u\to0} \frac{\sin u}{u} = 1
$$

$$
\lim_{x\to0} \frac{\sin 3x}{3x} = \lim_{v\to0} \frac{\sin v}{v} = 1
$$

By the quotient limit law:

$$
\begin{aligned}
\lim_{x\to0} \frac{\sin 2x}{\sin 3x} &= \frac{2 \cdot \lim_{u\to0} \frac{\sin u}{u}}{3 \cdot \lim_{v\to0} \frac{\sin v}{v}} \\
&= \frac{2 \cdot 1}{3 \cdot 1} \\
&= \frac{2}{3}
\end{aligned}
$$

3. **Final Evaluation:**
- For small $x$, the first-order Taylor approximation gives $\sin(kx) \approx kx$.
- Thus $\frac{\sin 5x}{x} \approx \frac{5x}{x} = 5$, and $\frac{\sin 2x}{\sin 3x} \approx \frac{2x}{3x} = \frac{2}{3}$.
- The rigorous reduction verifies that the ratio of sines of linear multiples asymptotically equals the ratio of their coefficients.

## Final Answer

$$
\lim_{x\to0}\frac{\sin5x}{x} = 5
$$

$$
\lim_{x\to0}\frac{\sin2x}{\sin3x} = \frac{2}{3}
$$
