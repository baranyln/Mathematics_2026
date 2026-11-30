# Problem 06 Solution

## Problem Statement
Reduce

$$
4x^2+9y^2-16x+18y-11=0
$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Completing the Square with Leading Coefficients: Factor out the leading coefficients of $x^2$ and $y^2$ before completing the square:

$$
A x^2 + B x = A\left(x^2 + \frac{B}{A}x\right) = A\left[\left(x + \frac{B}{2A}\right)^2 - \left(\frac{B}{2A}\right)^2\right]
$$

- Canonical Form of a Shifted Ellipse:

$$
\frac{(x - x_0)^2}{a^2} + \frac{(y - y_0)^2}{b^2} = 1
$$

where $(x_0, y_0)$ is the center, $a > 0$ is the horizontal semi-axis, and $b > 0$ is the vertical semi-axis.
- Center Evaluation Check: Substituting $(x, y) = (x_0, y_0)$ into the expression $4(x - x_0)^2 + 9(y - y_0)^2 - K$ must yield $-K$, which directly matches the evaluation of the original polynomial at $(x_0, y_0)$.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Method Selection:**
We are given the general second-degree polynomial equation:

$$
4x^2 + 9y^2 - 16x + 18y - 11 = 0
$$

We will group the terms in $x$ and $y$, factor out the leading coefficients, complete the squares to reach canonical form, identify the center $(x_0, y_0)$ and semiaxes $a, b$, and verify algebraic consistency by evaluating the left-hand side at the center.

2. **Intermediate Calculations:**
- **Step 1: Group terms and factor out coefficients:**
Group the $x$-terms and $y$-terms:

$$
(4x^2 - 16x) + (9y^2 + 18y) - 11 = 0
$$

Factor $4$ from the $x$-group and $9$ from the $y$-group:

$$
4(x^2 - 4x) + 9(y^2 + 2y) - 11 = 0
$$

- **Step 2: Complete the square inside each parenthesis:**
For the $x$-group:

$$
x^2 - 4x = (x - 2)^2 - 2^2 = (x - 2)^2 - 4
$$

For the $y$-group:

$$
y^2 + 2y = (y + 1)^2 - 1^2 = (y + 1)^2 - 1
$$

Substitute these into the equation:

$$
\begin{aligned}
4[(x - 2)^2 - 4] + 9[(y + 1)^2 - 1] - 11 &= 0 \\
4(x - 2)^2 - 16 + 9(y + 1)^2 - 9 - 11 &= 0 \\
4(x - 2)^2 + 9(y + 1)^2 - (16 + 9 + 11) &= 0 \\
4(x - 2)^2 + 9(y + 1)^2 - 36 &= 0 \\
4(x - 2)^2 + 9(y + 1)^2 &= 36
\end{aligned}
$$

- **Step 3: Normalize to canonical form:**
Divide both sides by $36$:

$$
\begin{aligned}
\frac{4(x - 2)^2}{36} + \frac{9(y + 1)^2}{36} &= \frac{36}{36} \\
\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} &= 1
\end{aligned}
$$

Since $9 = 3^2$ and $4 = 2^2$, the canonical equation is:

$$
\frac{(x - 2)^2}{3^2} + \frac{(y + 1)^2}{2^2} = 1
$$

- **Step 4: Identify the center and semiaxis lengths:**
Comparing with $\frac{(x - x_0)^2}{a^2} + \frac{(y - y_0)^2}{b^2} = 1$:
- Center: $C = (x_0, y_0) = (2, -1)$
- Horizontal semi-axis: $a = \sqrt{9} = 3$
- Vertical semi-axis: $b = \sqrt{4} = 2$

- **Step 5: Check by substituting the center into the left-hand side:**
Substitute $x = 2$ and $y = -1$ into the original left-hand side:

$$
\begin{aligned}
\mathrm{LHS}(2, -1) &= 4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11 \\
                     &= 4(4) + 9(1) - 32 - 18 - 11 \\
                     &= 16 + 9 - 32 - 18 - 11 \\
                     &= 25 - 61 \\
                     &= -36
\end{aligned}
$$

Now compare this with the completed-square expression:

$$
\mathrm{LHS}(x, y) = 4(x - 2)^2 + 9(y + 1)^2 - 36
$$

Evaluating at the center $(2, -1)$:

$$
\mathrm{LHS}(2, -1) = 4(2 - 2)^2 + 9(-1 + 1)^2 - 36 = 4(0) + 9(0) - 36 = -36
$$

Both calculations give exactly $-36$, which proves that the constant shifted term is $-36$ and fully verifies the algebraic transformation.

3. **Evaluation:**
- The equation represents a shifted ellipse centered at $(2, -1)$.
- Its major axis is horizontal with length $2a = 6$, and its minor axis is vertical with length $2b = 4$.

## Final Answer

$$
\mathrm{Canonical\ form:} \quad \frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1
$$

$$
\mathrm{Center:} \quad C = (2, -1)
$$

$$
\mathrm{Semiaxis\ lengths:} \quad a = 3 \quad (\mathrm{horizontal}), \qquad b = 2 \quad (\mathrm{vertical})
$$

$$
\mathrm{Center\ check:} \quad 4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11 = -36 \quad (\mathrm{matches\ } -36)
$$
