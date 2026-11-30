# Problem 10 Solution

## Problem Statement
Find $a$ so that

$$
f(x)=
\begin{cases}
ax+1,&x<2, \\
x^2-1,&x\ge2
\end{cases}
$$

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Definition of Continuity at a Point:
  A function $f(x)$ is continuous at a point $x = c$ if and only if three conditions are simultaneously satisfied:
  1. The function is defined at $c$, so the function value $f(c)$ exists.
  2. The two-sided limit $\lim_{x\to c} f(x)$ exists, which requires:

$$
\lim_{x\to c^-} f(x) = \lim_{x\to c^+} f(x)
$$

  3. The limit equals the function value:

$$
\lim_{x\to c^-} f(x) = \lim_{x\to c^+} f(x) = f(c)
$$

- Formatting Standards: For piecewise `cases` environments, place every branch on its own source line ending with `\\` (Section 5 of `hints.md`). Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Initial Substitution & Form Check:**
We are given the piecewise-defined function:

$$
f(x)=
\begin{cases}
ax+1,&x<2, \\
x^2-1,&x\ge2.
\end{cases}
$$

To enforce continuity at the transition point $x = 2$, we must calculate three separate mathematical quantities and set them equal to each other:
1. The function value: $f(2)$
2. The right-hand limit: $\lim_{x\to2^+} f(x)$
3. The left-hand limit: $\lim_{x\to2^-} f(x)$

2. **Algebraic Manipulation & Limit Laws:**
- **Step 1: Compute the function value $f(2)$:**
Because $x = 2$ satisfies the condition $x \ge 2$, we evaluate using the second branch $f(x) = x^2 - 1$:

$$
\begin{aligned}
f(2) &= 2^2 - 1 \\
     &= 4 - 1 \\
     &= 3
\end{aligned}
$$

The function value is well-defined and equals $3$.

- **Step 2: Compute the right-hand limit $\lim_{x\to2^+} f(x)$:**
When $x \to 2$ from the right ($x > 2$), the function rule is governed by the second branch $f(x) = x^2 - 1$:

$$
\begin{aligned}
\lim_{x\to2^+} f(x) &= \lim_{x\to2^+} (x^2 - 1) \\
                    &= 2^2 - 1 \\
                    &= 4 - 1 \\
                    &= 3
\end{aligned}
$$

Notice that the right-hand limit automatically matches the function value: $\lim_{x\to2^+} f(x) = f(2) = 3$.

- **Step 3: Compute the left-hand limit $\lim_{x\to2^-} f(x)$:**
When $x \to 2$ from the left ($x < 2$), the function rule is governed by the first branch $f(x) = ax + 1$:

$$
\begin{aligned}
\lim_{x\to2^-} f(x) &= \lim_{x\to2^-} (ax + 1) \\
                    &= a(2) + 1 \\
                    &= 2a + 1
\end{aligned}
$$

- **Step 4: Equate all three quantities for continuity:**
By the three-part definition of continuity at $x = 2$:

$$
\lim_{x\to2^-} f(x) = \lim_{x\to2^+} f(x) = f(2)
$$

Substitute the evaluated expressions:

$$
2a + 1 = 3
$$

Solve the linear equation for $a$:

$$
\begin{aligned}
2a + 1 &= 3 \\
2a &= 3 - 1 \\
2a &= 2 \\
a &= \frac{2}{2} \\
a &= 1
\end{aligned}
$$

3. **Final Evaluation & Verification:**
- For $a = 1$, the function becomes:

$$
f(x)=
\begin{cases}
x+1,&x<2, \\
x^2-1,&x\ge2.
\end{cases}
$$

- **Verification of the Three Quantities:**
  1. Function value: $f(2) = 2^2 - 1 = 3$.
  2. Right-hand limit: $\lim_{x\to2^+} f(x) = 2^2 - 1 = 3$.
  3. Left-hand limit: $\lim_{x\to2^-} f(x) = (1)(2) + 1 = 3$.

All three quantities agree:

$$
\lim_{x\to2^-} f(x) = \lim_{x\to2^+} f(x) = f(2) = 3
$$

Geometrically, the straight line $y = x + 1$ connects seamlessly with the parabolic arc $y = x^2 - 1$ at the point $(2, 3)$ without any jump or hole.

## Final Answer

$$
f(2) = 3
$$

$$
\lim_{x\to2^+} f(x) = 3
$$

$$
\lim_{x\to2^-} f(x) = 2a + 1
$$

Setting $2a + 1 = 3$ yields:

$$
a = 1
$$
