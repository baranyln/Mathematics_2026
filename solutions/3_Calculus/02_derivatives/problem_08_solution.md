# Problem 08 Solution

## Question
For

$$
f(x)=e^{2x-3}+5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln5$ appears in the second.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Chain Rule for Natural Exponential Composites:

$$
\frac{d}{dx}\left(e^{u(x)}\right) = e^{u(x)} \cdot u'(x)
$$

- General Base Exponential Derivative: Rewrite $a^x = e^{x \ln a}$ ($a > 0$) and apply the chain rule:

$$
\frac{d}{dx}(a^x) = \frac{d}{dx}\left(e^{x \ln a}\right) = e^{x \ln a} \cdot \ln a = a^x \ln a
$$

- Formatting Standards: Display math blocks (`$$ ... $$`) separated by blank lines, multiline derivations in `aligned`, and no `\text` macros.

## Solution
1. **Domain and Sum Rule Setup:**
Both $e^{2x-3}$ and $5^x$ are exponential functions defined and differentiable on the entire real line $\mathbb{R}$, so $D_f = D_{f'} = \mathbb{R}$.
By the sum rule:

$$
f'(x) = \frac{d}{dx}\left(e^{2x - 3}\right) + \frac{d}{dx}\left(5^x\right)
$$

2. **Step-by-Step Differentiation of Both Terms:**
- **First term ($e^{2x - 3}$):**
Let $u(x) = 2x - 3$, so $u'(x) = 2$. Apply the Chain Rule to $e^{u(x)}$:

$$
\begin{aligned}
\frac{d}{dx}\left(e^{2x - 3}\right) &= e^{2x - 3} \cdot \frac{d}{dx}(2x - 3) \\
&= e^{2x - 3} \cdot 2 \\
&= 2e^{2x - 3}
\end{aligned}
$$

- **Second term ($5^x$):**
Using the identity $5 = e^{\ln 5}$, rewrite $5^x$ in natural base $e$:

$$
5^x = \left(e^{\ln 5}\right)^x = e^{x \ln 5}
$$

Now differentiate via the Chain Rule with inner function $v(x) = (\ln 5) x$ and $v'(x) = \ln 5$:

$$
\begin{aligned}
\frac{d}{dx}\left(5^x\right) &= \frac{d}{dx}\left(e^{x \ln 5}\right) \\
&= e^{x \ln 5} \cdot \frac{d}{dx}(x \ln 5) \\
&= e^{x \ln 5} \cdot \ln 5 \\
&= 5^x \ln 5
\end{aligned}
$$

- **Combine both terms:**

$$
f'(x) = 2e^{2x - 3} + 5^x \ln 5, \qquad x \in \mathbb{R}
$$

3. **Explanation of the Additional Factors ($2$ and $\ln 5$):**
- **Why $2$ appears in the first term:**
  In $e^{2x-3}$, the exponent is not simply $x$ but the linear composition $u(x) = 2x - 3$, which changes twice as fast as $x$ ($u'(x) = 2$). Differentiating by the Chain Rule multiplies $e^{2x-3}$ by this inner derivative $2$.
- **Why $\ln 5$ appears in the second term:**
  Only the natural base $e$ satisfies $\frac{d}{dx}(e^x) = e^x$ with a scaling factor of $\ln e = 1$. To express $5^x$ in base $e$, we write $5^x = e^{(\ln 5)x}$. Applying the Chain Rule brings down the constant exponent coefficient $\frac{d}{dx}((\ln 5)x) = \ln 5$, which converts the natural growth rate to the base-$5$ growth rate.

## Final Answer

$$
f'(x) = 2e^{2x-3} + 5^x \ln 5 \quad (x \in \mathbb{R})
$$
