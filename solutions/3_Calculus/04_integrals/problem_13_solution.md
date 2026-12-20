# Problem 13 Solution

## Question

Let

$$
F(x) = \int_0^x \left(t^2 + 1\right) dt.
$$

Determine $F(x)$, compute $F'(x)$, and compare the result with the integrand. Explain why the height of the function describes the local rate of increase of the accumulated area.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: separate display-math blocks, `\left[ \dots \right]_{0}^{x}` evaluation brackets, `aligned` equations, and neutral academic wording. Mathematically, the solution evaluates an integral with a variable upper limit and connects differentiation and integration through the First Fundamental Theorem of Calculus.

## Solution

### Step 1: Determining $F(x)$

Since the integrand $f(t) = t^2 + 1$ is continuous for all $t \in \mathbb{R}$, the integral function $F(x)$ is defined for every $x \in \mathbb{R}$. An antiderivative with respect to the dummy variable $t$ is $\frac{t^3}{3} + t$. Evaluating between $t = 0$ and $t = x$ gives

$$
\begin{aligned}
F(x) &= \int_0^x \left(t^2 + 1\right) dt \\
&= \left[ \frac{t^3}{3} + t \right]_{0}^{x} \\
&= \left(\frac{x^3}{3} + x\right) - \left(\frac{0^3}{3} + 0\right) \\
&= \frac{x^3}{3} + x, \quad x \in \mathbb{R}.
\end{aligned}
$$

### Step 2: Computing $F'(x)$

Differentiating $F(x)$ with respect to $x$ yields

$$
\begin{aligned}
F'(x) &= \frac{d}{dx}\left(\frac{x^3}{3} + x\right) \\
&= \frac{3x^2}{3} + 1 \\
&= x^2 + 1.
\end{aligned}
$$

### Step 3: Comparison with the Integrand

The derivative $F'(x) = x^2 + 1$ equals the integrand $f(t) = t^2 + 1$ evaluated at the upper limit $t = x$:

$$
F'(x) = f(x).
$$

This directly verifies the First Fundamental Theorem of Calculus: for any continuous function $f$, differentiating the accumulation function $F(x) = \int_a^x f(t) \, dt$ recovers $f(x)$. Notice that the dummy variable $t$ disappears after integration and is replaced by the upper-limit variable $x$.

### Step 4: Geometric Explanation of the Rate of Area Accumulation

Because $f(t) = t^2 + 1 > 0$ for all $t \in \mathbb{R}$, for $x > 0$ the value $F(x)$ is the area under the curve $y = t^2 + 1$ from $t = 0$ to $t = x$.

![Accumulated area F(x) and incremental strip delta F under f(t) = t squared plus 1](images/problem_13_accumulation.png)

When the upper limit increases by a small positive amount $\Delta x$ from $x$ to $x + \Delta x$, the accumulated area increases by a narrow vertical strip:

$$
\Delta F = F(x + \Delta x) - F(x) = \int_x^{x + \Delta x} \left(t^2 + 1\right) dt.
$$

Over a very short interval $[x, x + \Delta x]$, the curve height stays nearly constant and close to $f(x) = x^2 + 1$. Thus, the strip is closely approximated by a rectangle of width $\Delta x$ and height $f(x)$:

$$
\Delta F \approx f(x)\,\Delta x.
$$

Dividing both sides by $\Delta x$ gives the average rate of area accumulation per unit increase in $x$:

$$
\frac{\Delta F}{\Delta x} \approx f(x).
$$

Taking the limit as $\Delta x \to 0$ eliminates the tiny curved discrepancy at the top of the strip, yielding

$$
F'(x) = \lim_{\Delta x \to 0} \frac{\Delta F}{\Delta x} = f(x) = x^2 + 1.
$$

Therefore, the height $f(x)$ governs how rapidly area accumulates as the right boundary sweeps past $x$: a taller curve produces a taller strip for the same step $\Delta x$, so $F(x)$ grows faster where $f(x)$ is larger (and slower where $f(x)$ is smaller).

## Final Answer

$$
F(x) = \frac{x^3}{3} + x, \qquad F'(x) = x^2 + 1 = f(x) \quad (x \in \mathbb{R})
$$
