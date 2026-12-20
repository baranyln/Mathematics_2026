# Problem 07 Solution

## Question

On $[0, 2\pi]$, find the intervals of monotonicity and the extrema of

$$
f(x) = \sin x + \cos x.
$$

Include the endpoints of the interval and compare the function values at the critical points and at the endpoints.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, only `$...$` and `$$...$$` delimiters, blank lines surrounding every display block, `aligned` for multiline derivations, and no GitHub-incompatible macros (`\text`, `\boxed`, `\operatorname`, `\color`). Mathematically, the solution applies the Extreme Value Theorem and the Closed-Interval Method by evaluating and comparing $f$ at all interior critical points and both endpoints.

## Solution

### 1. Domain, Regularity, and Asymptotes

The function $f(x) = \sin x + \cos x$ is restricted to the compact interval

$$
D = [0, 2\pi].
$$

It is continuous on $[0, 2\pi]$ and infinitely differentiable on $\mathbb{R}$ (hence on $(0, 2\pi)$, with well-defined one-sided derivatives at $x = 0$ and $x = 2\pi$). By the Extreme Value Theorem, $f$ attains both a global maximum and a global minimum on $[0, 2\pi]$. Being continuous and bounded on a closed interval, it has no asymptotes.

For verification and geometric insight, $f$ can also be written in harmonic form:

$$
f(x) = \sqrt{2}\left(\frac{\sqrt{2}}{2}\sin x + \frac{\sqrt{2}}{2}\cos x\right) = \sqrt{2}\sin\left(x + \frac{\pi}{4}\right).
$$

Because $f$ is restricted to $[0, 2\pi]$, parity is not applicable as symmetry about the origin (though on $\mathbb{R}$ it is $2\pi$-periodic and neither even nor odd).

### 2. Intercepts on $[0, 2\pi]$

The $y$-intercept occurs at $x = 0$:

$$
f(0) = \sin 0 + \cos 0 = 0 + 1 = 1,
$$

giving $(0, 1)$.

The $x$-intercepts satisfy $\sin x + \cos x = 0$, i.e., $\sin x = -\cos x$. Since $\cos x = 0$ gives $\sin x = \pm 1 \neq 0$, dividing by $\cos x$ yields $\tan x = -1$. In $[0, 2\pi]$, the solutions are

$$
x = \frac{3\pi}{4} \quad \mathrm{and} \quad x = \frac{7\pi}{4},
$$

giving $\left(\frac{3\pi}{4}, 0\right)$ and $\left(\frac{7\pi}{4}, 0\right)$.

### 3. First Derivative and Critical Points

Differentiating gives

$$
f'(x) = \cos x - \sin x.
$$

Setting $f'(x) = 0$ yields $\cos x = \sin x$. Again $\cos x \neq 0$ at any solution, so dividing by $\cos x$ gives $\tan x = 1$. On $[0, 2\pi]$, the critical points are

$$
x = \frac{\pi}{4} \quad \mathrm{and} \quad x = \frac{5\pi}{4}.
$$

Both lie strictly inside $(0, 2\pi)$. Notice also from the harmonic form that

$$
f'(x) = \sqrt{2}\cos\left(x + \frac{\pi}{4}\right),
$$

which makes the sign analysis across $[0, 2\pi]$ immediate:

- On $\left(0, \frac{\pi}{4}\right)$: $x + \frac{\pi}{4} \in \left(\frac{\pi}{4}, \frac{\pi}{2}\right)$, where $\cos > 0$, so $f'(x) > 0$. Test point: $f'(0) = 1 > 0$. Hence $f$ is strictly increasing on $\left[0, \frac{\pi}{4}\right]$.
- On $\left(\frac{\pi}{4}, \frac{5\pi}{4}\right)$: $x + \frac{\pi}{4} \in \left(\frac{\pi}{2}, \frac{3\pi}{2}\right)$, where $\cos < 0$, so $f'(x) < 0$. Test point: $f'\left(\frac{\pi}{2}\right) = -1 < 0$. Hence $f$ is strictly decreasing on $\left[\frac{\pi}{4}, \frac{5\pi}{4}\right]$.
- On $\left(\frac{5\pi}{4}, 2\pi\right)$: $x + \frac{\pi}{4} \in \left(\frac{3\pi}{2}, \frac{9\pi}{4}\right)$, where $\cos > 0$, so $f'(x) > 0$. Test point: $f'\left(\frac{3\pi}{2}\right) = 1 > 0$. Hence $f$ is strictly increasing on $\left[\frac{5\pi}{4}, 2\pi\right]$.

### 4. Evaluation and Comparison at Critical Points and Endpoints

Computing $f$ at both endpoints and both critical points:

$$
\begin{aligned}
f(0) &= \sin 0 + \cos 0 = 1, \\
f\left(\frac{\pi}{4}\right) &= \frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2} = \sqrt{2} \approx 1.414, \\
f\left(\frac{5\pi}{4}\right) &= -\frac{\sqrt{2}}{2} - \frac{\sqrt{2}}{2} = -\sqrt{2} \approx -1.414, \\
f(2\pi) &= \sin(2\pi) + \cos(2\pi) = 1.
\end{aligned}
$$

Ordering these four values yields

$$
f\left(\frac{5\pi}{4}\right) = -\sqrt{2} < f(0) = f(2\pi) = 1 < f\left(\frac{\pi}{4}\right) = \sqrt{2}.
$$

Therefore, on $[0, 2\pi]$:

- **Global (and local) maximum:** $\left(\frac{\pi}{4}, \sqrt{2}\right)$.
- **Global (and local) minimum:** $\left(\frac{5\pi}{4}, -\sqrt{2}\right)$.
- **Endpoint local minimum:** $(0, 1)$, because $f$ is strictly increasing immediately to the right of $x = 0$.
- **Endpoint local maximum:** $(2\pi, 1)$, because $f$ is strictly increasing immediately to the left of $x = 2\pi$.

Notice that neither endpoint attains the global maximum or global minimum; both lie strictly between $-\sqrt{2}$ and $\sqrt{2}$.

### 5. Second Derivative, Concavity, and Inflection Points

Differentiating $f'(x) = \cos x - \sin x$ gives

$$
f''(x) = -\sin x - \cos x = -f(x).
$$

Thus $f''(x) = 0$ precisely at the zeros of $f$: $x = \frac{3\pi}{4}$ and $x = \frac{7\pi}{4}$.

- On $\left(0, \frac{3\pi}{4}\right)$: $f(x) > 0$, so $f''(x) < 0$ (concave down).
- On $\left(\frac{3\pi}{4}, \frac{7\pi}{4}\right)$: $f(x) < 0$, so $f''(x) > 0$ (concave up).
- On $\left(\frac{7\pi}{4}, 2\pi\right)$: $f(x) > 0$, so $f''(x) < 0$ (concave down).

The inflection points on $[0, 2\pi]$ are $\left(\frac{3\pi}{4}, 0\right)$ and $\left(\frac{7\pi}{4}, 0\right)$. Moreover, $f''\left(\frac{\pi}{4}\right) = -\sqrt{2} < 0$ and $f''\left(\frac{5\pi}{4}\right) = \sqrt{2} > 0$ independently confirm the maximum and minimum.

### 6. Variation and Concavity Summary Table

| Interval / Point | $f'(x)$ | $f''(x)$ | $f(x)$ | Classification |
| :--- | :---: | :---: | :---: | :--- |
| $x = 0$ | $1$ | $-1$ | $1$ | Endpoint local minimum |
| $\left(0, \frac{\pi}{4}\right)$ | $+$ | $-$ | $(1, \sqrt{2})$ | Strictly increasing, concave down |
| $x = \frac{\pi}{4}$ | $0$ | $-\sqrt{2} < 0$ | $\sqrt{2}$ | Local and global maximum |
| $\left(\frac{\pi}{4}, \frac{3\pi}{4}\right)$ | $-$ | $-$ | $(0, \sqrt{2})$ | Strictly decreasing, concave down |
| $x = \frac{3\pi}{4}$ | $-\sqrt{2}$ | $0$ | $0$ | Zero and inflection point |
| $\left(\frac{3\pi}{4}, \frac{5\pi}{4}\right)$ | $-$ | $+$ | $(-\sqrt{2}, 0)$ | Strictly decreasing, concave up |
| $x = \frac{5\pi}{4}$ | $0$ | $\sqrt{2} > 0$ | $-\sqrt{2}$ | Local and global minimum |
| $\left(\frac{5\pi}{4}, \frac{7\pi}{4}\right)$ | $+$ | $+$ | $(-\sqrt{2}, 0)$ | Strictly increasing, concave up |
| $x = \frac{7\pi}{4}$ | $\sqrt{2}$ | $0$ | $0$ | Zero and inflection point |
| $\left(\frac{7\pi}{4}, 2\pi\right)$ | $+$ | $-$ | $(0, 1)$ | Strictly increasing, concave down |
| $x = 2\pi$ | $1$ | $-1$ | $1$ | Endpoint local maximum |

### 7. Graph

![Graph of f(x) = sin(x) + cos(x) on 0 to 2pi showing endpoints, global maximum, global minimum, zeros, and inflection points](images/problem_07_graph.png)

## Final Answer

$$
\begin{aligned}
\mathrm{Increasing:} &\quad \left[0, \frac{\pi}{4}\right] \;\mathrm{and}\; \left[\frac{5\pi}{4}, 2\pi\right] \\
\mathrm{Decreasing:} &\quad \left[\frac{\pi}{4}, \frac{5\pi}{4}\right] \\
\mathrm{Global\;maximum:} &\quad f\left(\frac{\pi}{4}\right) = \sqrt{2} \\
\mathrm{Global\;minimum:} &\quad f\left(\frac{5\pi}{4}\right) = -\sqrt{2} \\
\mathrm{Endpoint\;values:} &\quad f(0) = f(2\pi) = 1 \;\mathrm{(endpoint\;min\;at}\; 0,\;\mathrm{endpoint\;max\;at}\; 2\pi\mathrm{)} \\
\mathrm{Value\;comparison:} &\quad -\sqrt{2} < 1 < \sqrt{2}
\end{aligned}
$$
