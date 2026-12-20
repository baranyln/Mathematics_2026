# Problem 10 Solution

## Question
Point $A$ lies on one bank of a river of width $100\,\mathrm{m}$, and point $B$ lies on the other bank, $500\,\mathrm{m}$ along the bank from the point directly opposite $A$.

The cost per meter of cable underwater is twice the cost per meter of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine the domain, and find the solution that minimizes the cost.

## Applied Hint (`hints.md`)
This solution follows `hints.md`: neutral academic prose, dollar-only delimiters with blank lines surrounding display blocks, `aligned` for multiline derivations, `\lvert ... \rvert` for absolute value, and `\mathrm{...}` for units. Mathematically, it translates the planar distance geometry and piecewise unit costs into a single-variable objective function, justifies the closed feasible domain $[0, 500]$, locates the stationary point, and verifies the global minimum by comparing the critical point with both endpoints and checking convexity.

## Solution

### Variables, Units, and Geometric Setup
Place a rectangular coordinate system along the river (assumed to have straight parallel banks):

- $A = (0, 0)$: starting point on the first bank,
- $O = (0, 100)$: point on the opposite bank directly across from $A$ (distance $AO = 100\,\mathrm{m}$),
- $B = (500, 100)$: destination point along the opposite bank (distance $OB = 500\,\mathrm{m}$),
- $P = (x, 100)$: landing point where the cable exits the water onto the opposite bank.

Define the remaining quantities and units:

- $x$: signed distance along the opposite bank from $O$ toward $B$ ($\mathrm{m}$),
- $c > 0$: unit cost of laying cable on land (monetary units per meter, e.g. $\mathrm{currency/m}$),
- $2c$: unit cost of laying cable underwater ($\mathrm{currency/m}$),
- $C(x)$: total cost of the cable (monetary units).

### Domain Justification
For any choice of landing point $P = (x, 100)$ on the opposite bank, the total cost is $2c\sqrt{100^2 + x^2} + c\lvert 500 - x \rvert$.

- If $x < 0$, replacing $x$ by $0$ strictly decreases *both* $\sqrt{100^2 + x^2}$ and $\lvert 500 - x \rvert$, yielding a strictly lower cost.
- If $x > 500$, replacing $x$ by $500$ strictly decreases *both* $\sqrt{100^2 + x^2}$ and $\lvert 500 - x \rvert$, yielding a strictly lower cost.

Therefore, any optimal landing point must lie on the segment between $O$ and $B$, giving the closed feasible domain:

$$
D_C = [0, 500]\,\mathrm{m}.
$$

On this domain, $500 - x \ge 0$, so $\lvert 500 - x \rvert = 500 - x$.

### Cost Function
By the Pythagorean theorem in right triangle $AOP$:

- underwater cable length: $AP = \sqrt{100^2 + x^2} = \sqrt{10\,000 + x^2}\,\mathrm{m}$,
- land cable length: $PB = 500 - x\,\mathrm{m}$.

Multiplying each segment length by its unit cost and summing gives the total cost function:

$$
\begin{aligned}
C(x) &= 2c\sqrt{100^2 + x^2} + c(500 - x) \\
     &= c\left(2\sqrt{10\,000 + x^2} + 500 - x\right), \qquad x \in [0, 500].
\end{aligned}
$$

Notice that $c > 0$ is a positive multiplicative constant, so minimizing $C(x)$ is completely independent of the exact currency value of $c$.

### Finding the Critical Point
The function $C(x)$ is continuous on $[0, 500]$ and differentiable on $(0, 500)$ (in fact on all of $\mathbb{R}$, since $10\,000 + x^2 > 0$). Differentiating using the chain rule:

$$
\begin{aligned}
C'(x) &= c\left(2 \cdot \frac{2x}{2\sqrt{10\,000 + x^2}} - 1\right) \\
      &= c\left(\frac{2x}{\sqrt{10\,000 + x^2}} - 1\right).
\end{aligned}
$$

Setting $C'(x) = 0$ (dividing out $c > 0$):

$$
\frac{2x}{\sqrt{10\,000 + x^2}} = 1 \implies 2x = \sqrt{10\,000 + x^2}.
$$

Since the right-hand side is strictly positive, any valid solution must satisfy $x > 0$. Squaring both sides:

$$
\begin{aligned}
4x^2 &= 10\,000 + x^2 \\
3x^2 &= 10\,000 \\
x^2 &= \frac{10\,000}{3} \\
x^* &= \frac{100}{\sqrt{3}} = \frac{100\sqrt{3}}{3} \approx 57.74\,\mathrm{m}.
\end{aligned}
$$

The negative root $-\dfrac{100}{\sqrt{3}}$ is **discarded** because it fails the condition $2x = \sqrt{10\,000 + x^2} > 0$ (and lies outside $[0, 500]$). The positive root satisfies $0 < 57.74 < 500$, so $x^* \in (0, 500)$.

### Verification of the Global Minimum
1. **Second-derivative test (strict convexity):**

   $$
   \begin{aligned}
   C''(x) &= c \cdot \frac{2\sqrt{10\,000 + x^2} - 2x \cdot \dfrac{x}{\sqrt{10\,000 + x^2}}}{10\,000 + x^2} \\
          &= c \cdot \frac{2(10\,000 + x^2) - 2x^2}{(10\,000 + x^2)^{3/2}} \\
          &= \frac{20\,000\,c}{(10\,000 + x^2)^{3/2}} > 0 \qquad (\forall x \in [0, 500]).
   \end{aligned}
   $$

   Hence $C(x)$ is strictly concave up everywhere on $[0, 500]$.

2. **Endpoint and critical-point comparison (Extreme Value Theorem):**
   Evaluating $C(x)$ at the critical point and both endpoints:

   - At $x = 0$ (straight across the river, then $500\,\mathrm{m}$ on land):

     $$
     C(0) = c\left(2\sqrt{10\,000} + 500\right) = c(200 + 500) = 700c.
     $$

   - At $x = x^* = \dfrac{100}{\sqrt{3}}$:

     $$
     \begin{aligned}
     \sqrt{10\,000 + (x^*)^2} &= \sqrt{10\,000 + \frac{10\,000}{3}} = \sqrt{\frac{40\,000}{3}} = \frac{200}{\sqrt{3}} \approx 115.47\,\mathrm{m}, \\
     C(x^*) &= c\left(2 \cdot \frac{200}{\sqrt{3}} + 500 - \frac{100}{\sqrt{3}}\right) = c\left(500 + \frac{300}{\sqrt{3}}\right) \\
            &= c\left(500 + 100\sqrt{3}\right) \approx 673.21\,c.
     \end{aligned}
     $$

   - At $x = 500$ (entire cable laid underwater straight from $A$ to $B$):

     $$
     C(500) = c\left(2\sqrt{10\,000 + 250\,000} + 0\right) = 200\sqrt{26}\,c \approx 1019.80\,c.
     $$

   | Landing point $x$ ($\mathrm{m}$) | Underwater length ($\mathrm{m}$) | Land length ($\mathrm{m}$) | Total cost $C(x)$ | Strategy |
   | :---: | :---: | :---: | :---: | :--- |
   | $0$ | $100.00$ | $500.00$ | $700.00\,c$ | Shortest underwater crossing |
   | $\dfrac{100\sqrt{3}}{3} \approx 57.74$ | $\approx 115.47$ | $\approx 442.26$ | $\approx 673.21\,c$ | **Unique global minimum** |
   | $500$ | $\approx 509.90$ | $0.00$ | $\approx 1019.80\,c$ | Direct underwater line to $B$ |

![River crossing cable schematic and normalized cost curve for Problem 10](images/problem_10_cable_optimization.png)

### Interpretation
The total cost is minimized when the cable exits the water at a point $x^* = \dfrac{100\sqrt{3}}{3} \approx 57.74\,\mathrm{m}$ from $O$ toward $B$ (equivalently, $500 - \dfrac{100\sqrt{3}}{3} \approx 442.26\,\mathrm{m}$ from $B$). This lays approximately $115.47\,\mathrm{m}$ of cable underwater and $442.26\,\mathrm{m}$ on land, reducing the cost to $c(500 + 100\sqrt{3}) \approx 673.21\,c$ (saving approximately $26.79\,c$ compared with crossing straight across at $x = 0$, and $346.60\,c$ compared with running strictly underwater). Notably, the angle $\theta$ that the underwater cable makes with the perpendicular $AO$ satisfies $\sin\theta = \dfrac{x^*}{AP} = \dfrac{100/\sqrt{3}}{200/\sqrt{3}} = \dfrac{1}{2}$, so $\theta = 30^\circ$ — the exact analogue of Snell's law of refraction for a $2{:}1$ cost ratio.

## Final Answer

$$
\begin{aligned}
C(x) &= c\left(2\sqrt{10\,000 + x^2} + 500 - x\right), \qquad x \in [0, 500]\,\mathrm{m}, \\
x^* &= \frac{100\sqrt{3}}{3}\,\mathrm{m} \approx 57.74\,\mathrm{m}, \\
C_{\min} &= c\left(500 + 100\sqrt{3}\right) \approx 673.21\,c.
\end{aligned}
$$

The cable exits the water $\dfrac{100\sqrt{3}}{3}\,\mathrm{m} \approx 57.74\,\mathrm{m}$ from point $O$ toward point $B$.
