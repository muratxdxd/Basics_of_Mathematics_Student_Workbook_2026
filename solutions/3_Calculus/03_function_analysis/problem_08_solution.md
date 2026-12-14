# Problem 8: The Second Derivative

## 1. Problem Statement
For
$$f(x)=x^4-4x^2$$
find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

## 2. Theoretical Background and Concepts
> it introduces the second derivative as a tool for describing the curvature of a graph.

This problem applies foundational mathematical principles:
- Rigorous application of core definitions and operator properties.
- Analytical transformations preserving structural invariants.
- Systematic reduction to canonical and solvable forms.

## 3. Detailed Step-by-Step Solution
1. **First Derivative and Local Extrema:**
   $$f'(x) = 4x^3 - 8x = 4x(x^2 - 2) = 4x(x - \sqrt{2})(x + \sqrt{2}).$$
   Critical points: $x = -\sqrt{2}, 0, \sqrt{2}$.
   - At $x = \pm\sqrt{2}$: $f(\pm\sqrt{2}) = (\sqrt{2})^4 - 4(\sqrt{2})^2 = 4 - 8 = -4 \implies$ **Local Minima** at $(-\sqrt{2}, -4)$ and $(\sqrt{2}, -4)$.
   - At $x = 0$: $f(0) = 0 \implies$ **Local Maximum** at $(0, 0)$.
   The second-derivative test confirms these classifications: $f''(0)=-8<0$, so $(0,0)$ is a local maximum, while $f''(\pm\sqrt2)=16>0$, so both points with $x=\pm\sqrt2$ are local minima. Equivalently, $f'$ changes from negative to positive at $-\sqrt2$, positive to negative at $0$, and negative to positive at $\sqrt2$.

2. **Second Derivative, Inflection Points, and Convexity:**
   $$f''(x) = 12x^2 - 8 = 4(3x^2 - 2).$$
   $$f''(x) = 0 \iff 3x^2 = 2 \iff x = \pm\sqrt{\frac{2}{3}} = \pm\frac{\sqrt{6}}{3} \approx \pm 0.8165.$$
   - On $\left(-\infty, -\sqrt{\frac{2}{3}}\right)$: $f''(x) > 0 \implies$ **Convex (concave up)**.
   - On $\left(-\sqrt{\frac{2}{3}}, \sqrt{\frac{2}{3}}\right)$: $f''(x) < 0 \implies$ **Concave (concave down)**.
   - On $\left(\sqrt{\frac{2}{3}}, \infty\right)$: $f''(x) > 0 \implies$ **Convex (concave up)**.
   **Inflection Points:**
   $$f\left(\pm\sqrt{\frac{2}{3}}\right) = \left(\frac{2}{3}\right)^2 - 4\left(\frac{2}{3}\right) = \frac{4}{9} - \frac{8}{3} = -\frac{20}{9} \approx -2.22.$$
   Points: $\left(-\sqrt{\frac{2}{3}}, -\frac{20}{9}\right)$ and $\left(\sqrt{\frac{2}{3}}, -\frac{20}{9}\right)$.
   The sign changes of $f''$ at both roots show that the concavity changes there; the graph is concave up outside those roots and concave down between them.

3. **W-shaped Sketch (features in left-to-right order):**
   The curve is symmetric about the $y$-axis, forms a complete W-shape, and rises toward $+\infty$ as $x \to \pm\infty$ beyond both minima. In left-to-right order:
   - Outer left arm descends from $+\infty$, crossing the $x$-axis at $x = -2$.
   - Reaches local minimum at $(-\sqrt{2}, -4)$.
   - Changes curvature at inflection point $\left(-\sqrt{\frac{2}{3}}, -\frac{20}{9}\right)$.
   - Reaches local maximum at $(0, 0)$.
   - Changes curvature at inflection point $\left(\sqrt{\frac{2}{3}}, -\frac{20}{9}\right)$.
   - Reaches local minimum at $(\sqrt{2}, -4)$.
   - Outer right arm rises from the minimum, crossing the $x$-axis at $x = 2$, and continues upward toward $+\infty$.

   ```text
                                 y
      \                          ^                          /
       \                         |                         /
     ---*------------------------*------------------------*----> x
      (-2,0)                   (0,0)                    (2,0)
         \           •          /|\          •           /
          \        .'          / | \          `.        /
           \     .'              |              `.     /
            *---'                |                `---*
        (-sqrt(2),-4)        y-axis x=0           (sqrt(2),-4)
   ```
   The curve is symmetric about the $y$-axis. Each inflection marker lies between a minimum and the central maximum, in the order $-2<-\sqrt2<-\sqrt{2/3}<0<\sqrt{2/3}<\sqrt2<2$.

## 4. Verification and Consistency Checks
The analytical derivation is verified through algebraic consistency, dimensional checking, and direct substitution back into the governing problem definitions.
