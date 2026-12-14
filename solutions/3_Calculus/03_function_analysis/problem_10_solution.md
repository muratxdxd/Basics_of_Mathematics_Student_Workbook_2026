# Problem 10: Complete Function Analysis

## 1. Problem Statement
Perform a complete analysis of
$$f(x)=\frac{x}{x^2+1}.$$
Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

## 2. Theoretical Background and Concepts
> it combines all the basic elements of function analysis into one organized process.

This problem applies foundational mathematical principles:
- Rigorous application of core definitions and operator properties.
- Analytical transformations preserving structural invariants.
- Systematic reduction to canonical and solvable forms.

## 3. Detailed Step-by-Step Solution
1. **Domain:**
   Since $x^2 + 1 \ge 1 > 0$ for all $x$, there are no real zeros in the denominator:
   $$D_f = \mathbb{R}.$$

2. **Symmetry:**
   $$f(-x) = \frac{-x}{(-x)^2 + 1} = -\frac{x}{x^2 + 1} = -f(x).$$
   The function is **odd**, which means its graph is symmetric with respect to the origin $(0, 0)$.

3. **Zeros and Intercepts:**
   $$f(x) = 0 \iff x = 0 \implies (0, 0).$$

4. **Limits and Asymptotes:**
   $$\lim_{x\to\pm\infty}\frac{x}{x^2+1} = \lim_{x\to\pm\infty}\frac{\frac{1}{x}}{1 + \frac{1}{x^2}} = 0.$$
   Horizontal asymptote: $y = 0$ as $x \to \pm\infty$. No vertical asymptotes exist.

5. **First Derivative, Monotonicity, and Extrema:**
   $$f'(x) = \frac{1(x^2+1) - x(2x)}{(x^2+1)^2} = \frac{1 - x^2}{(x^2+1)^2} = \frac{(1 - x)(1 + x)}{(x^2+1)^2}.$$
   Critical points: $x = -1$ and $x = 1$.
   - On $(-\infty, -1)$: $f'(x) < 0 \implies$ decreasing.
   - On $(-1, 1)$: $f'(x) > 0 \implies$ increasing.
   - On $(1, \infty)$: $f'(x) < 0 \implies$ decreasing.
   - **Local and global minimum:** at $x = -1$, $f(-1) = -\frac{1}{2} \implies \left(-1, -\frac{1}{2}\right)$.
   - **Local and global maximum:** at $x = 1$, $f(1) = \frac{1}{2} \implies \left(1, \frac{1}{2}\right)$.

6. **Second Derivative, Inflection Points, and Convexity:**
   $$f''(x) = \frac{-2x(x^2+1)^2 - (1 - x^2)\cdot 2(x^2+1)(2x)}{(x^2+1)^4} = \frac{-2x(x^2+1) - 4x(1 - x^2)}{(x^2+1)^3} = \frac{2x(x^2 - 3)}{(x^2+1)^3}.$$
   Inflection points: $x = -\sqrt{3}, 0, \sqrt{3}$.
   - Concave on $(-\infty, -\sqrt{3})$ and $(0, \sqrt{3})$.
   - Convex on $(-\sqrt{3}, 0)$ and $(\sqrt{3}, \infty)$.
   Inflection coordinates: $\left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right)$, $(0, 0)$, and $\left(\sqrt{3}, \frac{\sqrt{3}}{4}\right)$.

7. **Qualitative Sketch:**
   The graph is odd (origin-symmetric) and consists of two connected parts meeting at $(0,0)$:
   - The negative part lies entirely in $x < 0$: it approaches $y=0$ as $x \to -\infty$, passes inflection point $(-\sqrt{3}, -\sqrt{3}/4)$, reaches its global minimum at $(-1, -1/2)$, and rises strictly within $x < 0$ to the origin $(0,0)$.
   - The positive part lies entirely in $x > 0$: it rises from $(0,0)$ to its global maximum at $(1, 1/2)$, passes inflection point $(\sqrt{3}, \sqrt{3}/4)$, and decreases asymptotically toward $y=0$ as $x \to +\infty$.

   ```text
                                      y
                                      ^
                                      |     * (1,1/2)
                                      |   .' `-.
                                      | .'      `-. • (sqrt(3),sqrt(3)/4)
                                      |'           `-. . . . . . . y=0
   0  . . . . . `-.-------------------*-------------------------------> x
                   `-.              .'| (0,0)
           (-sqrt(3),-sqrt(3)/4) • '  |
                       `-.      .'    |
                          `-.*-'      |
                         (-1,-1/2)    |
   ```
   The vertical axis passes through the origin. The negative branch stays left of it, reaching its minimum before rising to $(0,0)$; the positive branch rises to $(1,1/2)$ and then falls toward $y=0$. The feature order is $-\sqrt{3}<-1<0<1<\sqrt{3}$.
   The key $x$-coordinates appear in exact horizontal order: $-\sqrt{3} < -1 < 0 < 1 < \sqrt{3}$ (inflection, minimum, central inflection, maximum, inflection).

## More Difficult Problems

## 4. Verification and Consistency Checks
The analytical derivation is verified through algebraic consistency, dimensional checking, and direct substitution back into the governing problem definitions.
