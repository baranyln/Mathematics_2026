# Problem 05 Solution

## Problem Statement
For

$$
\frac{x^2}{16}-\frac{y^2}{9}=1,
$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Standard Hyperbola Centered at the Origin:

$$
\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1
$$

where $a > 0$ is the real semi-axis and $b > 0$ is the imaginary semi-axis.
- Vertices and $x$-Intercepts: Setting $y = 0$ yields $x^2 = a^2 \implies x = \pm a$, giving vertices at $(-a, 0)$ and $(a, 0)$.
- Equation of Asymptotes: Replacing the right-hand side constant $1$ by $0$ yields the equations of the pair of asymptotic guide lines:

$$
\frac{x^2}{a^2} - \frac{y^2}{b^2} = 0 \implies y = \pm \frac{b}{a} x
$$

- Asymptotic Behavior Far from the Center: Expressing $y$ explicitly in terms of $x$ and taking the limit as $|x| \to \infty$ shows that the vertical difference between the curve and the asymptotes approaches $0$.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Method Selection:**
We are given the canonical equation of a horizontal hyperbola:

$$
\frac{x^2}{16} - \frac{y^2}{9} = 1
$$

We will determine the parameters $a$ and $b$, calculate the $x$-intercepts, derive the linear equations of the asymptotes, provide detailed sketching instructions, and prove mathematically why the asymptotes govern the curve's geometry as $|x| \to \infty$.

2. **Intermediate Calculations:**
- **Step 1: Determine the semi-axis lengths:**
Compare with $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$:

$$
a^2 = 16 \implies a = \sqrt{16} = 4
$$

$$
b^2 = 9 \implies b = \sqrt{9} = 3
$$

- **Step 2: Find the intercepts with the $x$-axis:**
Set $y = 0$ in the hyperbola equation:

$$
\begin{aligned}
\frac{x^2}{16} - \frac{0^2}{9} &= 1 \\
\frac{x^2}{16} &= 1 \\
x^2 &= 16 \\
x &= \pm 4
\end{aligned}
$$

The $x$-intercepts (the two principal vertices) are:

$$
V_1 = (-4, 0), \qquad V_2 = (4, 0)
$$

(Note: setting $x = 0$ gives $-\frac{y^2}{9} = 1 \implies y^2 = -9$, which has no real solutions, confirming the curve does not cross the $y$-axis).

- **Step 3: Derive the equations of the asymptotes:**
Set the right-hand side equal to zero:

$$
\begin{aligned}
\frac{x^2}{16} - \frac{y^2}{9} &= 0 \\
\frac{y^2}{9} &= \frac{x^2}{16} \\
y^2 &= \frac{9}{16} x^2 \\
y &= \pm \sqrt{\frac{9}{16}} x \\
y &= \pm \frac{3}{4} x
\end{aligned}
$$

The two asymptotes are the straight lines:

$$
y = \frac{3}{4} x \quad \mathrm{and} \quad y = -\frac{3}{4} x
$$

- **Step 4: Description for Sketching:**
1. Draw the coordinate axes and plot the central reference rectangle centered at $(0,0)$ with horizontal bounds $x \in [-4, 4]$ and vertical bounds $y \in [-3, 3]$.
2. Draw the two diagonal lines extending through the opposite corners of this rectangle; these are the asymptotes $y = \pm \frac{3}{4} x$.
3. Mark the two vertices on the $x$-axis at $(-4, 0)$ and $(4, 0)$.
4. Sketch the right branch starting at vertex $(4, 0)$, curving smoothly outward into quadrants I and IV, approaching closer and closer to the lines $y = \frac{3}{4}x$ and $y = -\frac{3}{4}x$ as $x \to \infty$.
5. Sketch the left branch symmetrically starting at vertex $(-4, 0)$, curving outward into quadrants II and III towards the same asymptotic lines as $x \to -\infty$.

3. **Evaluation & Explanation of Asymptotic Behavior:**
- **Why the asymptotes describe behavior far from the center:**
Solve the hyperbola equation explicitly for $y$:

$$
\begin{aligned}
\frac{y^2}{9} &= \frac{x^2}{16} - 1 \\
y^2 &= \frac{9}{16} x^2 - 9 \\
y^2 &= \frac{9}{16} x^2 \left(1 - \frac{16}{x^2}\right) \\
|y| &= \frac{3}{4} |x| \sqrt{1 - \frac{16}{x^2}}
\end{aligned}
$$

Now examine the vertical distance between the hyperbola $|y_{\mathrm{curve}}|$ and the asymptote $|y_{\mathrm{asymp}}| = \frac{3}{4}|x|$ as $|x| \to \infty$:

$$
\begin{aligned}
|y_{\mathrm{asymp}}| - |y_{\mathrm{curve}}| &= \frac{3}{4}|x| - \frac{3}{4}|x|\sqrt{1 - \frac{16}{x^2}} \\
&= \frac{3}{4}|x| \left(1 - \sqrt{1 - \frac{16}{x^2}}\right)
\end{aligned}
$$

Multiply and divide by the conjugate $1 + \sqrt{1 - \frac{16}{x^2}}$:

$$
\begin{aligned}
|y_{\mathrm{asymp}}| - |y_{\mathrm{curve}}| &= \frac{3}{4}|x| \cdot \frac{1 - \left(1 - \frac{16}{x^2}\right)}{1 + \sqrt{1 - \frac{16}{x^2}}} \\
&= \frac{3}{4}|x| \cdot \frac{\frac{16}{x^2}}{1 + \sqrt{1 - \frac{16}{x^2}}} \\
&= \frac{12}{|x|\left(1 + \sqrt{1 - \frac{16}{x^2}}\right)}
\end{aligned}
$$

As $|x| \to \infty$:

$$
\lim_{|x| \to \infty} \left(|y_{\mathrm{asymp}}| - |y_{\mathrm{curve}}|\right) = \lim_{|x| \to \infty} \frac{12}{2|x|} = \lim_{|x| \to \infty} \frac{6}{|x|} = 0
$$

Far from the origin, the constant $1$ on the right-hand side of $\frac{x^2}{16} - \frac{y^2}{9} = 1$ becomes negligibly small compared to the very large magnitudes of $\frac{x^2}{16}$ and $\frac{y^2}{9}$. Thus, the equation becomes indistinguishable from $\frac{x^2}{16} - \frac{y^2}{9} = 0$, meaning the hyperbola asymptotically approaches its linear guide lines.

## Final Answer

$$
x\mathrm{-intercepts\ (vertices):} \quad (-4, 0) \quad \mathrm{and} \quad (4, 0)
$$

$$
\mathrm{Asymptotes:} \quad y = \pm \frac{3}{4} x
$$

As $|x| \to \infty$, the constant term $1$ becomes negligible relative to the quadratic terms, causing the vertical distance between the curve and the lines $y = \pm \frac{3}{4}x$ to approach zero.
