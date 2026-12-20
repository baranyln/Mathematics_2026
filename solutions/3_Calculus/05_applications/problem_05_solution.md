# Problem 05 Solution

## Question
The velocity of a car during the first five seconds is described by the function

$$
v(t) = 4t + 2 \quad [\mathrm{m/s}].
$$

Compute the distance traveled and explain why the integral of velocity gives the change in position.

Then answer what would have to be changed in the reasoning if the velocity also took negative values.

## Applied Hint (`hints.md`)
This solution follows `hints.md`: neutral academic prose, dollar-only delimiters with blank lines surrounding display blocks, `aligned` for multiline derivations, `\left[ F(t) \right]_{a}^{b}` for evaluation limits, `\lvert ... \rvert` for absolute value, and `\mathrm{...}` for units. Mathematically, it applies the Fundamental Theorem of Calculus to relate the definite integral of velocity to net displacement and contrasts this with total distance traveled using speed $\lvert v(t) \rvert$.

## Solution

### Variables, Units, and Feasible Domain
- $t$: elapsed time in seconds ($\mathrm{s}$), with domain $t \in [0, 5]$.
- $v(t) = 4t + 2$: instantaneous velocity in meters per second ($\mathrm{m/s}$).
- $s(t)$: position of the car along its path in meters ($\mathrm{m}$), satisfying $s'(t) = v(t)$.
- $d$: total distance traveled over $[0, 5]$, in meters ($\mathrm{m}$).

The velocity function $v(t)$ is linear, hence continuous on $[0, 5]$. Moreover, since $t \ge 0$,

$$
v(t) = 4t + 2 \ge 2 > 0 \qquad (\forall t \in [0, 5]).
$$

Thus the car moves strictly in the positive direction throughout the entire five-second interval, meaning its speed equals its velocity: $\lvert v(t) \rvert = v(t)$.

### Step 1. Computing the Distance Traveled
Because $v(t) > 0$ on $[0, 5]$, the distance traveled coincides with the net displacement:

$$
\begin{aligned}
d &= \int_{0}^{5} \lvert v(t) \rvert\,dt = \int_{0}^{5} (4t + 2)\,dt \\
  &= \left[ 2t^2 + 2t \right]_{0}^{5} \\
  &= \left(2 \cdot 5^2 + 2 \cdot 5\right) - \left(2 \cdot 0^2 + 2 \cdot 0\right) \\
  &= (50 + 10) - 0 \\
  &= 60\,\mathrm{m}.
\end{aligned}
$$

**Geometric check:** The graph of $v(t) = 4t + 2$ over $[0, 5]$ forms a trapezoid with parallel vertical sides $v(0) = 2\,\mathrm{m/s}$ and $v(5) = 22\,\mathrm{m/s}$ and horizontal width $\Delta t = 5\,\mathrm{s}$. Its area is:

$$
\frac{v(0) + v(5)}{2} \cdot \Delta t = \frac{2 + 22}{2} \cdot 5 = 12 \cdot 5 = 60\,\mathrm{m}.
$$

![Area under the velocity graph and conceptual comparison with signed velocity for Problem 5](images/problem_05_velocity_distance.png)

### Step 2. Why the Integral of Velocity Gives the Change in Position
There are two complementary explanations:

1. **Riemann sum (accumulation) perspective:** Partition the interval $[a, b]$ into $n$ subintervals $[t_{k-1}, t_k]$ of width $\Delta t_k$. On a sufficiently short subinterval, the velocity is nearly constant, approximately $v(t_k^*)$, so the car's small change in position is approximately

   $$
   \Delta s_k \approx v(t_k^*)\,\Delta t_k.
   $$

   Summing these contributions gives an approximation to the total change in position:

   $$
   s(b) - s(a) = \sum_{k=1}^{n} \Delta s_k \approx \sum_{k=1}^{n} v(t_k^*)\,\Delta t_k.
   $$

   Taking the limit as the mesh size $\max \Delta t_k \to 0$ turns this Riemann sum into the definite integral $\int_{a}^{b} v(t)\,dt$.

2. **Fundamental Theorem of Calculus (antiderivative) perspective:** By definition, velocity is the derivative of position, $v(t) = s'(t)$, so $s(t)$ is an antiderivative of $v(t)$. Since $v$ is continuous on $[a, b]$, the Fundamental Theorem of Calculus states directly that

   $$
   \int_{a}^{b} v(t)\,dt = \int_{a}^{b} s'(t)\,dt = \left[ s(t) \right]_{a}^{b} = s(b) - s(a).
   $$

   Notice that the integration constant $s_0$ in any position formula $s(t) = 2t^2 + 2t + s_0$ cancels in the difference $s(b) - s(a)$: the integral recovers the *change* in position rather than the absolute starting coordinate.

### Step 3. What Changes If Velocity Also Takes Negative Values
If $v(t)$ takes negative values on part of $[a, b]$, the car moves in the opposite (negative) direction during those intervals. Then:

- **Displacement** is still given by the integral of velocity itself, because positive and negative areas partially cancel (signed area):

  $$
  \Delta s = s(b) - s(a) = \int_{a}^{b} v(t)\,dt.
  $$

  For example, if the car drives $10\,\mathrm{m}$ forward and $10\,\mathrm{m}$ backward, the displacement is $0\,\mathrm{m}$.

- **Total distance traveled** is always non-negative and accumulates every meter traveled regardless of direction. Therefore, one must integrate the **speed** $\lvert v(t) \rvert$ instead of the velocity $v(t)$:

  $$
  d = \int_{a}^{b} \lvert v(t) \rvert\,dt.
  $$

  In practice, one must first solve $v(t) = 0$ on $(a, b)$ to find all instants where the car stops and may reverse direction, split $[a, b]$ at those roots into subintervals where $v(t)$ has a constant sign, integrate $v(t)$ over each subinterval, and sum the absolute values of the resulting sub-integrals.

### Interpretation
During the first $5$ seconds, the car accelerates uniformly from $2\,\mathrm{m/s}$ to $22\,\mathrm{m/s}$ without reversing direction, covering a total distance (and net displacement) of $60\,\mathrm{m}$.

## Final Answer

$$
d = \int_{0}^{5} (4t + 2)\,dt = 60\,\mathrm{m}.
$$

In general, for any velocity function $v(t)$ on $[a, b]$, net displacement is $s(b) - s(a) = \int_{a}^{b} v(t)\,dt$, while total distance traveled is $d = \int_{a}^{b} \lvert v(t) \rvert\,dt$.
