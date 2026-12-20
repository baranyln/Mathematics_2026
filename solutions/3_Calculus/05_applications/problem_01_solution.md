# Problem 01 Solution

## Question
The position of a point moving along a coordinate axis is described by

$$
s(t) = t^3 - 6t^2 + 9t + 2, \qquad t \ge 0.
$$

1. Determine the velocity and acceleration.
2. Find the times at which the point stops.
3. Determine on which intervals the point moves in the positive direction of the axis and on which intervals it moves in the negative direction.

## Applied Hint (`hints.md`)
This solution follows the repository formatting conventions in `hints.md`: neutral academic prose, dollar-only math delimiters with blank lines around every display block, `aligned` environments for multiline derivations, `\mathrm{...}` instead of `\text{...}`, and no raw vertical bars or prohibited macros. Conceptually, the first derivative $v(t) = s'(t)$ represents instantaneous velocity (rate of change of position), the second derivative $a(t) = v'(t) = s''(t)$ represents instantaneous acceleration, and the sign of $v(t)$ determines the direction of motion.

## Solution

### Variables, Units, and Feasible Domain
- $t$: elapsed time, measured in generic time units ($\mathrm{u}_t$), with feasible domain $t \in [0, \infty)$.
- $s(t)$: signed position along the coordinate axis, measured in generic length units ($\mathrm{u}_s$).
- $v(t) = \dfrac{ds}{dt}$: instantaneous velocity ($\mathrm{u}_s / \mathrm{u}_t$).
- $a(t) = \dfrac{dv}{dt} = \dfrac{d^2 s}{dt^2}$: instantaneous acceleration ($\mathrm{u}_s / \mathrm{u}_t^2$).

Since $s(t)$ is a polynomial, it is continuous and infinitely differentiable on all of $\mathbb{R}$, and hence on $[0, \infty)$ (with right-hand derivatives at the initial instant $t = 0$).

### Part 1. Velocity and Acceleration
Velocity is obtained by differentiating the position function $s(t)$ term by term with respect to $t$:

$$
\begin{aligned}
v(t) &= s'(t) \\
     &= \frac{d}{dt}\left(t^3 - 6t^2 + 9t + 2\right) \\
     &= 3t^2 - 12t + 9.
\end{aligned}
$$

Factoring the quadratic expression prepares it directly for the sign analysis:

$$
\begin{aligned}
v(t) &= 3\left(t^2 - 4t + 3\right) \\
     &= 3(t - 1)(t - 3).
\end{aligned}
$$

Acceleration is obtained by differentiating the velocity function $v(t)$ with respect to $t$:

$$
\begin{aligned}
a(t) &= v'(t) = s''(t) \\
     &= \frac{d}{dt}\left(3t^2 - 12t + 9\right) \\
     &= 6t - 12 \\
     &= 6(t - 2).
\end{aligned}
$$

### Part 2. Times at Which the Point Stops
The point is instantaneously at rest (stops) precisely when its velocity vanishes, $v(t) = 0$, subject to $t \ge 0$:

$$
3(t - 1)(t - 3) = 0 \implies t = 1 \quad \mathrm{or} \quad t = 3.
$$

Both roots satisfy $t \ge 0$, so both are physically valid. Evaluating the position and acceleration at key instants provides a complete kinematic snapshot:

| Time $t$ | Position $s(t)$ | Velocity $v(t)$ | Acceleration $a(t)$ | Kinematic state |
| :---: | :---: | :---: | :---: | :--- |
| $0$ | $2$ | $9$ | $-12$ | Starts moving in positive direction |
| $1$ | $6$ | $0$ | $-6$ | Instantaneous stop (local maximum of $s$) |
| $2$ | $4$ | $-3$ | $0$ | Fastest negative velocity ($a$ changes sign) |
| $3$ | $2$ | $0$ | $6$ | Instantaneous stop (local minimum of $s$) |
| $4$ | $6$ | $9$ | $12$ | Moving in positive direction, accelerating |

### Part 3. Intervals of Positive and Negative Direction of Motion
Because $v(t) = 3(t - 1)(t - 3)$ is continuous on $[0, \infty)$ and vanishes only at $t = 1$ and $t = 3$, the Intermediate Value Theorem guarantees that $v(t)$ keeps a constant sign on each subinterval $[0, 1)$, $(1, 3)$, and $(3, \infty)$.

| Interval | Sign of $(t - 1)$ | Sign of $(t - 3)$ | Sign of $v(t) = 3(t-1)(t-3)$ | Test point check | Direction of motion |
| :---: | :---: | :---: | :---: | :---: | :--- |
| $[0, 1)$ | $-$ | $-$ | $+$ | $v(0) = 9 > 0$ | Positive direction |
| $(1, 3)$ | $+$ | $-$ | $-$ | $v(2) = -3 < 0$ | Negative direction |
| $(3, \infty)$ | $+$ | $+$ | $+$ | $v(4) = 9 > 0$ | Positive direction |

At $t = 1$ and $t = 3$, the velocity changes sign, so the point reverses direction at both turning points.

- **Positive direction:** on $[0, 1)$ and $(3, \infty)$ (where $v(t) > 0$).
- **Negative direction:** on $(1, 3)$ (where $v(t) < 0$).

![Motion graphs of position, velocity, and acceleration for Problem 1](images/problem_01_motion.png)

### Interpretation
The point starts at position $s(0) = 2$ moving in the positive direction with initial velocity $9$, slows down under negative acceleration until stopping at $s(1) = 6$ when $t = 1$, reverses direction to travel back to $s(3) = 2$ at $t = 3$, and then reverses again to move indefinitely in the positive direction with increasing speed.

## Final Answer

$$
\begin{aligned}
v(t) &= 3t^2 - 12t + 9 = 3(t - 1)(t - 3), \\
a(t) &= 6t - 12,
\end{aligned}
$$

- Stopping times: $t = 1$ and $t = 3$ (time units).
- Positive direction of motion: $t \in [0, 1) \cup (3, \infty)$.
- Negative direction of motion: $t \in (1, 3)$.
