# Problem 02 Solution

## Question
A rectangle has perimeter $40$.

1. Write its area as a function of the length of one side.
2. Determine the domain of this function resulting from the geometry of the problem.
3. Find the dimensions that give the maximum area.
4. Justify that the point found actually gives a maximum.

## Applied Hint (`hints.md`)
This solution follows `hints.md` formatting rules: neutral academic phrasing, dollar-only delimiters with blank lines surrounding every display block, `aligned` for multiline derivations, and `\mathrm{...}` for units. The problem applies the standard optimization workflow: define variables and constraint, reduce to a single-variable objective function on its geometric domain, locate critical points via the first derivative, and verify global optimality.

## Solution

### Variables, Units, and Constraint
Let the side lengths of the rectangle be:

- $x$: length of the first side (generic length units, $\mathrm{u}$),
- $y$: length of the adjacent side (generic length units, $\mathrm{u}$),
- $A$: area of the rectangle (square units, $\mathrm{u}^2$).

The perimeter constraint states that the sum of all four side lengths equals $40$:

$$
2x + 2y = 40.
$$

Dividing both sides by $2$ and solving for $y$ eliminates the second variable:

$$
x + y = 20 \implies y = 20 - x.
$$

### Part 1. Area as a Function of One Side
Substituting $y = 20 - x$ into the rectangle area formula $A = xy$ yields the single-variable objective function:

$$
\begin{aligned}
A(x) &= x(20 - x) \\
     &= 20x - x^2.
\end{aligned}
$$

### Part 2. Geometric Domain
For a non-degenerate rectangle, both side lengths must be strictly positive:

$$
x > 0 \qquad \mathrm{and} \qquad y = 20 - x > 0 \implies x < 20.
$$

Combining both inequalities gives the feasible geometric domain:

$$
D_A = (0, 20).
$$

(If degenerate zero-area segments are also admitted, the domain extends to the closed interval $[0, 20]$, where the boundary values are $A(0) = 0$ and $A(20) = 0$.)

### Part 3. Dimensions Giving the Maximum Area
The function $A(x) = 20x - x^2$ is a polynomial, hence continuous and differentiable everywhere on $(0, 20)$ (and continuous on $[0, 20]$). Differentiating with respect to $x$ gives:

$$
A'(x) = 20 - 2x.
$$

Setting the first derivative equal to zero to find stationary (critical) points:

$$
20 - 2x = 0 \implies 2x = 20 \implies x = 10.
$$

The value $x = 10$ lies strictly inside the domain $(0, 20)$. The corresponding adjacent side length and area are:

$$
y = 20 - 10 = 10, \qquad A(10) = 10 \cdot 10 = 100.
$$

### Part 4. Justification of the Global Maximum
Optimality is confirmed by two independent calculus arguments (plus boundary comparison):

1. **First-derivative sign analysis (monotonicity):**
   - For $x \in (0, 10)$, $A'(x) = 20 - 2x > 0$, so $A(x)$ is strictly increasing.
   - For $x \in (10, 20)$, $A'(x) = 20 - 2x < 0$, so $A(x)$ is strictly decreasing.

   | Interval | Sign of $A'(x) = 20 - 2x$ | Behavior of $A(x)$ |
   | :---: | :---: | :--- |
   | $(0, 10)$ | $+$ | Strictly increasing |
   | $x = 10$ | $0$ | Stationary point (unique global maximum) |
   | $(10, 20)$ | $-$ | Strictly decreasing |

   Because $A$ rises everywhere to the left of $x = 10$ and falls everywhere to the right of $x = 10$, $x = 10$ is the unique global maximum on $(0, 20)$.

2. **Second-derivative test (concavity):**

   $$
   A''(x) = -2 < 0 \quad (\forall x \in (0, 20)).
   $$

   The negative second derivative everywhere implies that $A(x)$ is strictly concave down on its entire domain, so the unique critical point $x = 10$ must be a strict global maximum.

3. **Boundary comparison (on the closure $[0, 20]$):**
   By the Extreme Value Theorem, $A$ achieves a global maximum on $[0, 20]$ either at the critical point $x = 10$ or at an endpoint. Since

   $$
   \lim_{x \to 0^+} A(x) = A(0) = 0, \qquad \lim_{x \to 20^-} A(x) = A(20) = 0, \qquad A(10) = 100,
   $$

   the global maximum is strictly attained at $x = 10$ with $A_{\max} = 100$.

![Rectangle geometry and area optimization curve for Problem 2](images/problem_02_rectangle_area.png)

### Interpretation
Among all rectangles with fixed perimeter $40$ length units, the square of side length $10$ by $10$ length units encloses the greatest possible area of $100$ square units.

## Final Answer

$$
A(x) = x(20 - x) = 20x - x^2, \qquad x \in (0, 20), \qquad x^* = 10, \qquad y^* = 10, \qquad A_{\max} = 100.
$$

The optimal rectangle is a $10 \times 10$ square (length units) with maximum area $100$ square units.
