# Problem 13 Solution

## Question
For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Multi-Layer Chain Rule: For a three-layer composition $f(x) = h(g(u(x)))$:

$$
f'(x) = h'(g(u(x))) \cdot g'(u(x)) \cdot u'(x)
$$

  Equivalently, in Leibniz notation with $u = u(x)$, $v = g(u)$, and $w = h(v)$:

$$
\frac{df}{dx} = \frac{dw}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx}
$$

- Basic Derivatives Used: $\frac{d}{dv}(e^v) = e^v$, $\frac{d}{du}(\sin u) = \cos u$, and $\frac{d}{dx}(x^2) = 2x$.
- Formatting Standards: Display math blocks (`$$ ... $$`) separated by blank lines, multiline derivations in `aligned`, and no `\text` macros.

## Solution
1. **Domain and Composition Layers:**
Since $x^2$, $\sin u$, and $e^v$ are each defined and differentiable for all real inputs, $f(x) = e^{\sin(x^2)}$ is defined and differentiable on all of $\mathbb{R}$.

Represent the construction of $f(x)$ from input $x$ through intermediate variables $u, v, w$:

$$
x \xrightarrow{\;u = x^2\;} u \xrightarrow{\;v = \sin(u)\;} v \xrightarrow{\;w = e^v\;} w = e^{\sin(x^2)}
$$

Explicitly:
- Innermost layer: $u(x) = x^2$
- Middle layer: $v(u) = \sin u$
- Outermost layer: $w(v) = e^v$

2. **Compute Layer-by-Layer Derivatives (Outside-In):**
Compute the derivative of each layer with respect to its immediate argument:
- Outermost derivative:

$$
\frac{dw}{dv} = \frac{d}{dv}(e^v) = e^v = e^{\sin(x^2)}
$$

- Middle derivative:

$$
\frac{dv}{du} = \frac{d}{du}(\sin u) = \cos u = \cos(x^2)
$$

- Innermost derivative:

$$
\frac{du}{dx} = \frac{d}{dx}(x^2) = 2x
$$

Multiply the three rates together according to the multi-layer Chain Rule:

$$
\begin{aligned}
f'(x) &= \frac{dw}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx} \\
      &= e^{\sin(x^2)} \cdot \cos(x^2) \cdot 2x \\
      &= 2x \cos(x^2) e^{\sin(x^2)}, \qquad x \in \mathbb{R}
\end{aligned}
$$

3. **Why Differentiation Moves in the Reverse Order:**
- **Evaluation order (inside-out):** To evaluate $f(x)$ numerically at a point $x$, you must first square $x$ to get $u = x^2$, then take the sine to get $v = \sin(u)$, and finally exponentiate to get $w = e^v$.
- **Differentiation order (outside-in, reverse):** When differentiating $w = h(g(u(x)))$, the *outermost* function $h$ is the one directly enclosing the entire expression. To remove one layer at a time, you first differentiate the outer shell $h$ evaluated at its untouched interior $g(u(x))$, giving $h'(g(u(x)))$. That exposes the middle layer $g(u(x))$, whose derivative $g'(u(x))$ then exposes the innermost variable $u(x)$, ending with $u'(x)$ at $x$.
- By product commutativity of scalar multiplication, the order of factors in the final product ($e^{\sin(x^2)} \cdot \cos(x^2) \cdot 2x$) equals $2x\cos(x^2)e^{\sin(x^2)}$, matching the outside-in peel-off process.

## Final Answer

$$
x \longrightarrow x^2 \longrightarrow \sin(x^2) \longrightarrow e^{\sin(x^2)}
$$

$$
f'(x) = 2x\cos(x^2)e^{\sin(x^2)} \quad (x \in \mathbb{R})
$$
