# Problem 14 Solution

## Problem Statement
Compute

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}.
$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Conjugation and Pythagorean Identity:
  Multiply numerator and denominator by $1 + \cos x$ and use the identity $\sin^2 x + \cos^2 x = 1 \implies 1 - \cos^2 x = \sin^2 x$:

$$
\frac{1 - \cos x}{x^2} \cdot \frac{1 + \cos x}{1 + \cos x} = \frac{\sin^2 x}{x^2(1 + \cos x)} = \left(\frac{\sin x}{x}\right)^2 \cdot \frac{1}{1 + \cos x}
$$

- Alternatively, the Half-Angle Trigonometric Identity:

$$
1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)
$$

- The Fundamental Trigonometric Limit:

$$
\lim_{u\to0} \frac{\sin u}{u} = 1
$$

- Avoidance of L'Hôpital's Rule:
  The problem explicitly requires algebraic reduction via trigonometric identities and limit laws without derivative-based rules.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Initial Substitution & Form Check:**
We examine the limit:

$$
\lim_{x\to0} \frac{1 - \cos x}{x^2}
$$

Direct substitution of $x = 0$:
- Numerator: $1 - \cos 0 = 1 - 1 = 0$
- Denominator: $0^2 = 0$

This yields the indeterminate form:

$$
\frac{0}{0}
$$

2. **Algebraic Manipulation & Trigonometric Reduction:**

### Method 1: Multiplication by the Conjugate
- **Step 1: Multiply numerator and denominator by $1 + \cos x$:**
For $x \neq 0$:

$$
\frac{1 - \cos x}{x^2} = \frac{(1 - \cos x)(1 + \cos x)}{x^2 (1 + \cos x)}
$$

- **Step 2: Apply the Pythagorean identity:**
Using the difference of squares and $1 - \cos^2 x = \sin^2 x$:

$$
\begin{aligned}
\frac{(1 - \cos x)(1 + \cos x)}{x^2 (1 + \cos x)} &= \frac{1 - \cos^2 x}{x^2 (1 + \cos x)} \\
&= \frac{\sin^2 x}{x^2 (1 + \cos x)}
\end{aligned}
$$

- **Step 3: Separate into known product limits:**
Decompose into the square of the fundamental ratio and a non-vanishing fraction:

$$
\frac{\sin^2 x}{x^2 (1 + \cos x)} = \left(\frac{\sin x}{x}\right)^2 \cdot \frac{1}{1 + \cos x}
$$

- **Step 4: Evaluate using limit laws:**
Apply the product and power limit laws as $x \to 0$:

$$
\lim_{x\to0} \frac{\sin x}{x} = 1 \implies \lim_{x\to0} \left(\frac{\sin x}{x}\right)^2 = 1^2 = 1
$$

Because the cosine function is continuous at $x = 0$:

$$
\lim_{x\to0} (1 + \cos x) = 1 + \cos 0 = 1 + 1 = 2 \neq 0
$$

By the quotient and product rules:

$$
\begin{aligned}
\lim_{x\to0} \frac{1 - \cos x}{x^2} &= \left(\lim_{x\to0} \frac{\sin x}{x}\right)^2 \cdot \left(\lim_{x\to0} \frac{1}{1 + \cos x}\right) \\
&= 1^2 \cdot \frac{1}{2} \\
&= \frac{1}{2}
\end{aligned}
$$

---

### Method 2: Verification via the Half-Angle Identity
- Using the half-angle identity $1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)$:

$$
\begin{aligned}
\frac{1 - \cos x}{x^2} &= \frac{2\sin^2\left(\frac{x}{2}\right)}{x^2} \\
&= \frac{2 \cdot \sin^2\left(\frac{x}{2}\right)}{4 \cdot \left(\frac{x}{2}\right)^2} \\
&= \frac{2}{4} \cdot \left(\frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}\right)^2 \\
&= \frac{1}{2} \cdot \left(\frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}\right)^2
\end{aligned}
$$

Let $u = \frac{x}{2}$. As $x \to 0$, $u \to 0$:

$$
\lim_{x\to0} \frac{1 - \cos x}{x^2} = \frac{1}{2} \cdot \left(\lim_{u\to0} \frac{\sin u}{u}\right)^2 = \frac{1}{2} \cdot 1^2 = \frac{1}{2}
$$

Both methods yield the exact same result.

3. **Final Evaluation:**
- For small $x$, the Taylor expansion of cosine is $\cos x = 1 - \frac{x^2}{2} + \mathcal{O}(x^4)$.
- Thus $1 - \cos x \approx \frac{x^2}{2}$, confirming that $\frac{1 - \cos x}{x^2} \to \frac{1}{2}$ as $x \to 0$.
- Both non-calculus derivations rigorously establish the limit without invoking l'Hôpital's rule.

## Final Answer

$$
\lim_{x\to0}\frac{1-\cos x}{x^2} = \frac{1}{2}
$$
