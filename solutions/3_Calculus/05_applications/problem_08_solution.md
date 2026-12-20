# Problem 08 Solution

## Question
The rate at which requests arrive at a server during the first $5$ minutes is described by the function

$$
r(t) = 100 + 20t \quad [\mathrm{requests/min}], \qquad 0 \le t \le 5.
$$

1. Compute the total number of requests that arrived during this time.
2. Compute the average rate of incoming requests over this interval.
3. Compare the average rate with the values $r(0)$ and $r(5)$.

## Applied Hint (`hints.md`)
This solution follows `hints.md`: neutral academic prose, dollar-only delimiters with blank lines around every display block, `aligned` for multiline derivations, `\left[ F(t) \right]_{a}^{b}` for evaluation brackets, and `\mathrm{...}` for units. Mathematically, integrating a varying arrival rate $r(t)$ accumulates the total quantity over $[0, 5]$, and dividing by the interval length gives the average arrival rate.

## Solution

### Variables, Units, and Feasible Domain
- $t$: elapsed time in minutes ($\mathrm{min}$), with closed domain $t \in [0, 5]$.
- $r(t) = 100 + 20t$: instantaneous request arrival rate in $\mathrm{requests/min}$. Since $r(t) \ge 100 > 0$ on $[0, 5]$, requests arrive continuously at a strictly positive, increasing rate.
- $Q$: total number of requests arriving during $[0, 5]$, measured in $\mathrm{requests}$.
- $r_{\mathrm{avg}}$: average arrival rate over $[0, 5]$, measured in $\mathrm{requests/min}$.

Because $r(t)$ is linear, it is continuous on $[0, 5]$ and integrable over the entire interval.

### Part 1. Total Number of Requests
By the net-change interpretation of the definite integral, accumulating the instantaneous arrival rate $r(t)$ over $[0, 5]$ yields the total count of incoming requests:

$$
\begin{aligned}
Q &= \int_{0}^{5} r(t)\,dt \\
  &= \int_{0}^{5} (100 + 20t)\,dt \\
  &= \left[ 100t + 10t^2 \right]_{0}^{5} \\
  &= \left(100 \cdot 5 + 10 \cdot 5^2\right) - \left(100 \cdot 0 + 10 \cdot 0^2\right) \\
  &= (500 + 250) - 0 \\
  &= 750\,\mathrm{requests}.
\end{aligned}
$$

**Geometric check:** The area under the straight line $r(t)$ on $[0, 5]$ is a trapezoid with bases $r(0) = 100$ and $r(5) = 200$ and height $\Delta t = 5$:

$$
Q = \frac{r(0) + r(5)}{2} \cdot 5 = \frac{100 + 200}{2} \cdot 5 = 150 \cdot 5 = 750\,\mathrm{requests}.
$$

### Part 2. Average Rate of Incoming Requests
The average value of $r(t)$ over $[0, 5]$ is the total number of requests divided by the duration of the interval:

$$
\begin{aligned}
r_{\mathrm{avg}} &= \frac{1}{5 - 0} \int_{0}^{5} r(t)\,dt \\
                 &= \frac{Q}{5} \\
                 &= \frac{750\,\mathrm{requests}}{5\,\mathrm{min}} \\
                 &= 150\,\mathrm{requests/min}.
\end{aligned}
$$

![Server request arrival rate, total shaded requests, and average rate line for Problem 8](images/problem_08_server_requests.png)

### Part 3. Comparison with $r(0)$ and $r(5)$
Evaluating the arrival rate at the two endpoints of $[0, 5]$:

$$
\begin{aligned}
r(0) &= 100 + 20(0) = 100\,\mathrm{requests/min}, \\
r(5) &= 100 + 20(5) = 200\,\mathrm{requests/min}.
\end{aligned}
$$

Comparing all three values:

| Quantity | Value ($\mathrm{requests/min}$) | Relation to $r_{\mathrm{avg}}$ |
| :---: | :---: | :--- |
| $r(0)$ | $100$ | $50\,\mathrm{requests/min}$ below average |
| $r_{\mathrm{avg}}$ | $150$ | Exact arithmetic mean of $r(0)$ and $r(5)$ |
| $r(5)$ | $200$ | $50\,\mathrm{requests/min}$ above average |

Hence:

$$
r(0) = 100 < r_{\mathrm{avg}} = 150 < r(5) = 200.
$$

Because $r(t)$ is a **linear** function, its average value over any closed interval $[a, b]$ equals the exact arithmetic mean of its endpoint values:

$$
r_{\mathrm{avg}} = \frac{r(0) + r(5)}{2} = \frac{100 + 200}{2} = 150\,\mathrm{requests/min},
$$

which is attained precisely at the midpoint $t = 2.5\,\mathrm{min}$ (since $r(2.5) = 100 + 20(2.5) = 150$). For a non-linear arrival rate, the average value would generally differ from the endpoint arithmetic mean.

### Interpretation
During the first $5$ minutes of operation, the server receives $750$ requests in total. A constant arrival rate of $150\,\mathrm{requests/min}$ would produce the exact same total traffic over those $5$ minutes as the linearly growing load from $100$ to $200\,\mathrm{requests/min}$.

## Final Answer

$$
Q = 750\,\mathrm{requests}, \qquad r_{\mathrm{avg}} = 150\,\mathrm{requests/min}, \qquad r(0) = 100 < r_{\mathrm{avg}} = 150 < r(5) = 200.
$$
