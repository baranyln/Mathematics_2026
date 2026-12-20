# Problem 12 Solution

## Question
A museum wants to create a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built. The remaining three sides are to be constructed to two different standards: the two sides perpendicular to the wall cost $300\,\mathrm{PLN/m}$ each, while the side parallel to the wall costs $500\,\mathrm{PLN/m}$. The budget is $30\,000\,\mathrm{PLN}$.

Build a model that maximizes the area of the room and prepare a complete analysis containing:

- definition of variables and units,
- mathematical model,
- domain resulting from the problem statement,
- computation of the derivative,
- determination and verification of the optimum,
- interpretation of the result,
- graph of the objective function,
- numerical verification of several values near the optimum found.

Finally, indicate which part of the solution required modeling the problem and which part was only the execution of the calculation. Produce the graph and computer calculations only after completing the mathematical solution, and treat them as verification.

## Applied Hint (`hints.md`)
This solution follows `hints.md`: neutral academic prose, dollar-only delimiters with blank lines surrounding display blocks, `aligned` for multiline derivations, `\mathrm{...}` for currency and length units, and no prohibited macros (`\text`, `\boxed`, `\operatorname`). It executes the complete optimization pipeline from real-world constraint modeling to calculus verification and independent numerical/graphical confirmation.

## Solution

### 1. Definition of Variables and Units
- $x$: length of each of the two walls perpendicular to the existing wall, measured in meters ($\mathrm{m}$).
- $y$: length of the single wall parallel to the existing wall, measured in meters ($\mathrm{m}$).
- $C(x, y)$: total construction cost, measured in Polish zloty ($\mathrm{PLN}$).
- $A$: floor area of the rectangular exhibition room, measured in square meters ($\mathrm{m}^2$).

### 2. Mathematical Model
The three new walls consist of:

- two perpendicular walls of length $x$ each, at $300\,\mathrm{PLN/m}$: cost $2 \cdot 300x = 600x\,\mathrm{PLN}$,
- one parallel wall of length $y$, at $500\,\mathrm{PLN/m}$: cost $500y\,\mathrm{PLN}$.

The budget constraint requires:

$$
600x + 500y \le 30\,000.
$$

Because the objective function $A = xy$ is strictly increasing in $y$ for any fixed $x > 0$, spending strictly less than the full budget can never maximize the area (any leftover funds could enlarge $y$ and strictly increase $A$). Thus the maximum is achieved along the active budget equality:

$$
600x + 500y = 30\,000.
$$

Dividing both sides by $100$ simplifies the constraint to $6x + 5y = 300$. Solving for $y$:

$$
5y = 300 - 6x \implies y = 60 - \frac{6}{5}x = 60 - 1.2x.
$$

Substituting $y$ into $A = xy$ yields the single-variable objective function:

$$
\begin{aligned}
A(x) &= x\left(60 - 1.2x\right) \\
     &= 60x - 1.2x^2 \\
     &= 60x - \frac{6}{5}x^2.
\end{aligned}
$$

### 3. Domain Resulting from the Problem Statement
For a physically realizable (non-degenerate) rectangular exhibition room, both side lengths must be strictly positive:

$$
x > 0 \qquad \mathrm{and} \qquad y = 60 - 1.2x > 0.
$$

Solving the second inequality:

$$
60 - 1.2x > 0 \implies 1.2x < 60 \implies x < \frac{60}{1.2} = 50.
$$

Combining both conditions yields the feasible domain:

$$
D_A = (0, 50)\,\mathrm{m}.
$$

(On the closed extension $[0, 50]$, the endpoints correspond to degenerate zero-area layouts: $A(0) = 0\,\mathrm{m}^2$ and $A(50) = 0\,\mathrm{m}^2$.)

### 4. Computation of the Derivative
Since $A(x) = 60x - 1.2x^2$ is a polynomial, it is continuous on $[0, 50]$ and differentiable on $(0, 50)$. Differentiating term by term with respect to $x$:

$$
\begin{aligned}
A'(x) &= \frac{d}{dx}\left(60x - 1.2x^2\right) \\
      &= 60 - 2.4x.
\end{aligned}
$$

### 5. Determination and Verification of the Optimum
Setting the first derivative equal to zero locates the stationary points:

$$
60 - 2.4x = 0 \implies 2.4x = 60 \implies x^* = \frac{60}{2.4} = 25\,\mathrm{m}.
$$

The value $x^* = 25\,\mathrm{m}$ lies strictly inside $(0, 50)$. The corresponding parallel wall length and maximum area are:

$$
\begin{aligned}
y^* &= 60 - 1.2(25) = 60 - 30 = 30\,\mathrm{m}, \\
A_{\max} &= A(25) = 25 \cdot 30 = 750\,\mathrm{m}^2.
\end{aligned}
$$

**Budget check:**

$$
C(25, 30) = 2(300)(25) + 500(30) = 15\,000 + 15\,000 = 30\,000\,\mathrm{PLN}.
$$

#### Rigorous Proof of Global Maximum
1. **First-derivative sign analysis:**

   | Interval | Sign of $A'(x) = 60 - 2.4x$ | Behavior of $A(x)$ |
   | :---: | :---: | :--- |
   | $(0, 25)$ | $+$ | Strictly increasing |
   | $x = 25$ | $0$ | Unique critical point (global maximum) |
   | $(25, 50)$ | $-$ | Strictly decreasing |

2. **Second-derivative test:**

   $$
   A''(x) = -2.4 < 0 \qquad (\forall x \in (0, 50)).
   $$

   The negative constant second derivative proves that $A(x)$ is strictly concave down everywhere on its domain, so $x^* = 25\,\mathrm{m}$ is the unique global maximum.

3. **Boundary comparison (Extreme Value Theorem on $[0, 50]$):**

   $$
   A(0) = 0\,\mathrm{m}^2, \qquad A(25) = 750\,\mathrm{m}^2, \qquad A(50) = 0\,\mathrm{m}^2.
   $$

   Clearly $A(25) = 750\,\mathrm{m}^2$ strictly dominates both boundary values.

### 6. Interpretation of the Result
To maximize exhibition space within the $30\,000\,\mathrm{PLN}$ budget, the museum should build two perpendicular walls of length $25\,\mathrm{m}$ each ($7\,500\,\mathrm{PLN}$ per wall, or $15\,000\,\mathrm{PLN}$ combined) and a front parallel wall of length $30\,\mathrm{m}$ ($15\,000\,\mathrm{PLN}$). This yields the maximum possible floor area of $750\,\mathrm{m}^2$. Notably, the optimal allocation splits the total budget **equally** between the two perpendicular walls combined ($15\,000\,\mathrm{PLN}$) and the single parallel wall ($15\,000\,\mathrm{PLN}$).

### 7. Graph of the Objective Function (Post-Solution Verification)
The diagram below illustrates both the optimal floor plan next to the existing wall and the graph of $A(x) = 60x - 1.2x^2$ over $(0, 50)$ with the numerically checked points plotted around $(25, 750)$.

![Optimal museum room floor plan and area objective graph with verification points for Problem 12](images/problem_12_museum_room.png)

### 8. Numerical Verification Near the Optimum
Evaluating $y = 60 - 1.2x$, $A(x) = xy$, and $C = 600x + 500y$ at points symmetric around $x^* = 25\,\mathrm{m}$ confirms that every deviation reduces the enclosed area while exhausting the exact same budget:

| Perpendicular side $x$ ($\mathrm{m}$) | Parallel side $y$ ($\mathrm{m}$) | Total cost $C$ ($\mathrm{PLN}$) | Area $A(x)$ ($\mathrm{m}^2$) | Difference $A(x) - 750$ ($\mathrm{m}^2$) |
| :---: | :---: | :---: | :---: | :---: |
| $20.0$ | $36.00$ | $30\,000.00$ | $720.00$ | $-30.00$ |
| $22.0$ | $33.60$ | $30\,000.00$ | $739.20$ | $-10.80$ |
| $24.0$ | $31.20$ | $30\,000.00$ | $748.80$ | $-1.20$ |
| $24.5$ | $30.60$ | $30\,000.00$ | $749.70$ | $-0.30$ |
| **$25.0$** | **$30.00$** | **$30\,000.00$** | **$750.00$** | **$0.00$** |
| $25.5$ | $29.40$ | $30\,000.00$ | $749.70$ | $-0.30$ |
| $26.0$ | $28.80$ | $30\,000.00$ | $748.80$ | $-1.20$ |
| $28.0$ | $26.40$ | $30\,000.00$ | $739.20$ | $-10.80$ |
| $30.0$ | $24.00$ | $30\,000.00$ | $720.00$ | $-30.00$ |

The symmetry $A(25 - \delta) = A(25 + \delta) = 750 - 1.2\delta^2$ reflects the exact quadratic structure centered at the vertex $x^* = 25\,\mathrm{m}$.

### 9. Modeling vs. Execution of Calculations
- **Modeling part (translating the real-world problem into mathematics):** choosing variables $x, y$ with units; recognizing that the existing wall has zero cost; formulating the inequality $600x + 500y \le 30\,000$ and proving why the optimum lies on the equality boundary; deriving the feasible domain $(0, 50)$ from physical positivity; recognizing that maximizing area means writing $A(x)$ as a single-variable function; interpreting the resulting equal budget split ($15\,000\,\mathrm{PLN}$ vs. $15\,000\,\mathrm{PLN}$) and room dimensions in context.
- **Calculation part (mechanical mathematical execution):** solving $6x + 5y = 300$ for $y$; expanding $A(x) = 60x - 1.2x^2$; differentiating to get $A'(x) = 60 - 2.4x$ and $A''(x) = -2.4$; solving $A'(x) = 0$; computing $y(25)$ and $A(25)$; generating the verification table and plotting the parabola.

## Final Answer

$$
\begin{aligned}
A(x) &= x(60 - 1.2x) = 60x - 1.2x^2, \qquad x \in (0, 50)\,\mathrm{m}, \\
x^* &= 25\,\mathrm{m}, \qquad y^* = 30\,\mathrm{m}, \qquad A_{\max} = 750\,\mathrm{m}^2.
\end{aligned}
$$
