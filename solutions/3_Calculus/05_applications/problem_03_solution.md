# Problem 03 Solution

## Question
From a $30\,\mathrm{cm} \times 40\,\mathrm{cm}$ sheet of cardboard, squares of side length $x$ are cut from the four corners and the edges are folded up to form an open box.

Write the volume as a function of $x$, determine the physically meaningful domain, and find the value of $x$ for which the volume is greatest.

## Applied Hint (`hints.md`)
This solution conforms to `hints.md`: neutral academic prose, dollar-only math delimiters with blank lines before and after every display block, `aligned` for multiline derivations, and `\mathrm{...}` for units. Mathematically, it constructs the cubic volume objective from the folded geometry, restricts to the physically feasible interval, locates critical points via the quadratic formula, discards the non-physical root, and rigorously proves global optimality.

## Solution

### Variables, Units, and Geometric Model
Let $x$ denote the side length of each square cut from the four corners, measured in centimeters ($\mathrm{cm}$). After folding up the four flaps:

- height of the box: $h(x) = x\ (\mathrm{cm})$,
- width of the base (from the $30\,\mathrm{cm}$ edge): $w(x) = 30 - 2x\ (\mathrm{cm})$,
- length of the base (from the $40\,\mathrm{cm}$ edge): $\ell(x) = 40 - 2x\ (\mathrm{cm})$,
- volume of the open box: $V(x)$ in cubic centimeters ($\mathrm{cm}^3$).

### Volume Function
Multiplying the three perpendicular dimensions gives the volume as a function of $x$:

$$
\begin{aligned}
V(x) &= x(30 - 2x)(40 - 2x) \\
     &= x\left(1200 - 60x - 80x + 4x^2\right) \\
     &= x\left(4x^2 - 140x + 1200\right) \\
     &= 4x^3 - 140x^2 + 1200x.
\end{aligned}
$$

### Physically Meaningful Domain
Every dimension of the physical open box must be strictly positive:

$$
\begin{cases}
x > 0, \\
30 - 2x > 0 \implies x < 15, \\
40 - 2x > 0 \implies x < 20.
\end{cases}
$$

The intersection of these three conditions is governed by the shorter side:

$$
D_V = (0, 15)\ \mathrm{cm}.
$$

At the boundary points of the closure $[0, 15]$, the box degenerates to a flat sheet ($x = 0$) or a strip of zero width ($x = 15$), giving $V(0) = 0$ and $V(15) = 0$.

### Finding Critical Points
Because $V(x)$ is a polynomial, it is continuous on $[0, 15]$ and differentiable on $(0, 15)$. Differentiating term by term yields:

$$
\begin{aligned}
V'(x) &= 12x^2 - 280x + 1200 \\
      &= 4\left(3x^2 - 70x + 300\right).
\end{aligned}
$$

Setting $V'(x) = 0$ reduces to solving the quadratic equation $3x^2 - 70x + 300 = 0$. Computing the discriminant:

$$
\begin{aligned}
\Delta &= (-70)^2 - 4(3)(300) \\
       &= 4900 - 3600 \\
       &= 1300 = 100 \cdot 13,
\end{aligned}
$$

so $\sqrt{\Delta} = 10\sqrt{13}$. The two roots are:

$$
x = \frac{70 \pm 10\sqrt{13}}{6} = \frac{35 \pm 5\sqrt{13}}{3}.
$$

Evaluating both roots numerically (using $\sqrt{13} \approx 3.605551$):

- $x_1 = \dfrac{35 - 5\sqrt{13}}{3} \approx \dfrac{35 - 18.027756}{3} \approx 5.6574\,\mathrm{cm}$. This satisfies $0 < x_1 < 15$, so it lies inside the feasible domain.
- $x_2 = \dfrac{35 + 5\sqrt{13}}{3} \approx \dfrac{35 + 18.027756}{3} \approx 17.6759\,\mathrm{cm}$. Since $x_2 > 15$, cutting squares of side $x_2$ would make $30 - 2x_2 < 0$, which is physically impossible; therefore $x_2$ is **discarded**.

### Verification of the Global Maximum
Compute the second derivative:

$$
V''(x) = 24x - 280.
$$

Evaluating at $x_1 = \dfrac{35 - 5\sqrt{13}}{3}$:

$$
\begin{aligned}
V''(x_1) &= 24\left(\frac{35 - 5\sqrt{13}}{3}\right) - 280 \\
         &= 8(35 - 5\sqrt{13}) - 280 \\
         &= 280 - 40\sqrt{13} - 280 \\
         &= -40\sqrt{13} \approx -144.2221 < 0.
\end{aligned}
$$

In addition, analyzing the sign of the upward-opening quadratic $V'(x) = 12(x - x_1)(x - x_2)$ on $(0, 15)$ confirms:

| Interval | Sign of $V'(x)$ | Behavior of $V(x)$ |
| :---: | :---: | :--- |
| $(0, x_1)$ | $+$ | Strictly increasing |
| $x = x_1$ | $0$ | Unique critical point (global maximum) |
| $(x_1, 15)$ | $-$ | Strictly decreasing |

Together with the boundary values $V(0) = 0$ and $V(15) = 0$, the Extreme Value Theorem confirms that $x_1$ is the **unique global maximum** on $(0, 15)$ (and on $[0, 15]$).

### Optimal Box Dimensions and Maximum Volume
Substituting $x_1 = \dfrac{35 - 5\sqrt{13}}{3}$ into the side-length formulas gives:

$$
\begin{aligned}
w(x_1) &= 30 - 2x_1 = \frac{10(2 + \sqrt{13})}{3} \approx 18.6852\,\mathrm{cm}, \\
\ell(x_1) &= 40 - 2x_1 = \frac{10(5 + \sqrt{13})}{3} \approx 28.6852\,\mathrm{cm}.
\end{aligned}
$$

The exact maximum volume is:

$$
\begin{aligned}
V(x_1) &= \frac{5(7 - \sqrt{13})}{3} \cdot \frac{10(2 + \sqrt{13})}{3} \cdot \frac{10(5 + \sqrt{13})}{3} \\
       &= \frac{500}{27}(7 - \sqrt{13})(23 + 7\sqrt{13}) \\
       &= \frac{500}{27}(161 + 49\sqrt{13} - 23\sqrt{13} - 91) \\
       &= \frac{500}{27}(70 + 26\sqrt{13}) \\
       &= \frac{1000(35 + 13\sqrt{13})}{27} \approx 3032.30\,\mathrm{cm}^3.
\end{aligned}
$$

A quick check at neighboring values verifies the peak: $V(5) = 3000.00\,\mathrm{cm}^3$, $V(5.5) = 3030.50\,\mathrm{cm}^3$, $V(x_1) \approx 3032.30\,\mathrm{cm}^3$, $V(6) = 3024.00\,\mathrm{cm}^3$, and $V(7) = 2912.00\,\mathrm{cm}^3$.

![Cardboard cutout schematic and box volume curve for Problem 3](images/problem_03_cardboard_box.png)

### Interpretation
Cutting squares of side length $x = \dfrac{35 - 5\sqrt{13}}{3} \approx 5.66\,\mathrm{cm}$ from all four corners produces an open box measuring approximately $28.69\,\mathrm{cm} \times 18.69\,\mathrm{cm} \times 5.66\,\mathrm{cm}$, achieving the largest physically possible volume of approximately $3032.30\,\mathrm{cm}^3$.

## Final Answer

$$
\begin{aligned}
V(x) &= x(30 - 2x)(40 - 2x) = 4x^3 - 140x^2 + 1200x, \qquad x \in (0, 15)\,\mathrm{cm}, \\
x^* &= \frac{35 - 5\sqrt{13}}{3}\,\mathrm{cm} \approx 5.66\,\mathrm{cm}, \\
V_{\max} &= \frac{1000(35 + 13\sqrt{13})}{27}\,\mathrm{cm}^3 \approx 3032.30\,\mathrm{cm}^3.
\end{aligned}
$$
