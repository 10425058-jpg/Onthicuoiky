# Chapter 5: Integration

> Calculus 1 — Computer Science and Engineering, VGU  
> Source: Lecture slides on Calculus 1, Chapter 5, Van Nguyen (September 9, 2026), slides 4–51.  
> Compact revision notes in Basic English. Each topic includes the main idea, formulas, conditions, an example and a method.

## 1. Indefinite Integration

### 1.1. Antiderivatives and Indefinite Integrals

> [!NOTE]
> A function $F$ is an **antiderivative** of $f$ on an interval $I$ if $F'(x)=f(x)$ for every $x$ in $I$. All antiderivatives on the same interval differ by a constant.
>
> $$\int f(x)\,dx=F(x)+C,\qquad F'(x)=f(x).$$
>
> $f(x)$ is the integrand, $x$ is the variable of integration, and $C$ is an arbitrary constant.
>
> **Example.** Since $(x^3/3)'=x^2$,
>
> $$\int x^2\,dx=\frac{x^3}{3}+C.$$
>
> **Method:** Reverse differentiation. Find a function whose derivative is the integrand. Always add $C$ for an indefinite integral.

### 1.2. Basic Integration Rules

> [!NOTE]
> **Power rule** (on an interval where the power is defined):
>
> $$\int x^p\,dx=\frac{x^{p+1}}{p+1}+C,\quad p\ne-1.$$
>
> **Constant and exponential rules:**
>
> $$\begin{aligned}\int k\,dx&=kx+C\\ \int e^x\,dx&=e^x+C\\ \int a^x\,dx&=\frac{a^x}{\ln a}+C\quad(a>0,\ a\ne1).\end{aligned}$$
>
> **Trigonometric rules:**
>
> $$\begin{aligned}\int\sin x\,dx&=-\cos x+C\\ \int\cos x\,dx&=\sin x+C\\ \int\frac{1}{\cos^2 x}\,dx&=\tan x+C\\ \int\frac{1}{\sin^2 x}\,dx&=-\cot x+C.\end{aligned}$$
>
> The last two integrands are also written as $\sec^2 x$ and $\csc^2 x$. Use intervals where the denominators are nonzero.
>
> **Logarithmic rule:**
>
> $$\int\frac1x\,dx=\ln|x|+C,\quad x\ne0.$$
>
> **Linearity:**
>
> $$\int(af(x)+bg(x))\,dx=aF(x)+bG(x)+C.$$
>
> Here $F'=f$ and $G'=g$.
>
> **Example.**
>
> $$\begin{aligned}\int(3x^2-2\sin x+1/x)\,dx&=x^3+2\cos x+\ln|x|+C.\end{aligned}$$
>
> **Method:** Split sums, move constants outside, and integrate each term. Do not use the power rule for $p=-1$; use the logarithmic rule instead.

### 1.3. Integration by Substitution

> [!NOTE]
> Substitution reverses the **Chain Rule**. It is useful when an integrand contains a function and its derivative.
>
> $$\int f(g(x))g'(x)\,dx=\int f(u)\,du,\quad u=g(x),\quad du=g'(x)\,dx.$$
>
> **Example.** Evaluate $\int x\cos(x^2)\,dx$.
>
> Let $u=x^2$, so $du=2x\,dx$.
>
> $$\int x\cos(x^2)\,dx=\frac12\int\cos u\,du=\frac12\sin(x^2)+C.$$
>
> **Method:** Choose the inner function as $u$, calculate $du$, rewrite the whole integral in $u$, integrate, then replace $u$ by the original expression. Adjust constant factors if necessary.

### 1.4. Integration by Parts

> [!NOTE]
> Integration by parts reverses the **Product Rule**, $(uv)'=u'v+uv'$.
>
> $$\int u\,dv=uv-\int v\,du.$$
>
> It is useful when differentiating one part simplifies a product, such as $xe^x$ or $x\ln x$.
>
> **Example.** Evaluate $\int xe^x\,dx$.
>
> Choose $u=x$, $dv=e^x\,dx$. Then $du=dx$ and $v=e^x$.
>
> $$\int xe^x\,dx=xe^x-\int e^x\,dx=e^x(x-1)+C.$$
>
> **Method:** Choose $u$ to become simpler after differentiation and $dv$ to be easy to integrate. Apply the formula, then solve the remaining integral.

---

## 2. Definite Integration

### 2.1. Area and Riemann Sums

> [!NOTE]
> Divide an interval $[a,b]$ into $n$ equal pieces.
>
> $$\Delta x=\frac{b-a}{n},\qquad x_i=a+i\Delta x.$$
>
> A **Riemann sum** adds the areas of rectangles with width $\Delta x$ and height $f(x_i^*)$, where $x_i^*$ belongs to the $i$-th subinterval.
>
> $$S_n=\sum_{i=1}^n f(x_i^*)\Delta x.$$
>
> **Left endpoint:** $x_i^*=a+(i-1)\Delta x$.  
> **Right endpoint:** $x_i^*=a+i\Delta x$.  
> **Midpoint:** $x_i^*=a+(i-\tfrac12)\Delta x$.
>
> The exact integral of an integrable function is
>
> $$\int_a^b f(x)\,dx=\lim_{n\to\infty}S_n.$$
>
> **Example.** Find the area under $y=x^2$ on $[0,1]$ using right endpoints.
>
> $$\Delta x=\frac1n,\qquad x_i^*=\frac in.$$
>
> $$S_n=\frac{1}{n^3}\sum_{i=1}^n i^2=\frac{(n+1)(2n+1)}{6n^2}.$$
>
> $$\lim_{n\to\infty}S_n=\frac13.$$
>
> **Method:** Find the width and sample points, form the sum, simplify using summation formulas, then take the limit. Here $\sum_{i=1}^n i^2=n(n+1)(2n+1)/6$.

### 2.2. Definite Integrals, Integrability and Signed Area

> [!NOTE]
> In $\int_a^b f(x)\,dx$, $a$ is the lower limit, $b$ is the upper limit, $f$ is the integrand, and $x$ is the variable.
>
> If $f$ is **continuous on the closed interval** $[a,b]$, then it is integrable there. Continuity is sufficient, not necessary.
>
> For $a\le b$, area above the $x$-axis is positive and area below is negative.
>
> $$\text{Net area}=A_{\text{above}}-A_{\text{below}}.$$
>
> $$\text{Total geometric area}=\int_a^b|f(x)|\,dx.$$
>
> **Example.** The graph of $y=x$ on $[-1,1]$ gives two triangles, each with area $1/2$.
>
> $$\int_{-1}^1 x\,dx=0,\qquad \int_{-1}^1|x|\,dx=1.$$
>
> **Method:** Find the points where the graph meets the $x$-axis. Split the interval there if total geometric area is required. Do not confuse signed area with total area.

### 2.3. Properties of Definite Integrals

> [!NOTE]
> For integrable functions $f,g$ and constants $\alpha,\beta$:
>
> **1. Equal limits:** $\displaystyle\int_a^a f(x)\,dx=0$.
>
> **2. Reverse limits:**
>
> $$\int_a^b f(x)\,dx=-\int_b^a f(x)\,dx.$$
>
> **3. Linearity:**
>
> $$\int_a^b(\alpha f+\beta g)\,dx=\alpha\int_a^b f\,dx+\beta\int_a^b g\,dx.$$
>
> **4. Add intervals:**
>
> $$\int_a^b f\,dx+\int_b^c f\,dx=\int_a^c f\,dx.$$
>
> **5. Comparison:** If $a\le b$ and $f(x)\le g(x)$ on $[a,b]$,
>
> $$\int_a^b f(x)\,dx\le\int_a^b g(x)\,dx.$$
>
> **6. Absolute value inequality** (for $a\le b$):
>
> $$\left|\int_a^b f(x)\,dx\right|\le\int_a^b|f(x)|\,dx.$$
>
> **Example.** Given $\int_0^1f(x)\,dx=2$ and $\int_1^3f(x)\,dx=5$,
>
> $$\int_3^0f(x)\,dx=-(2+5)=-7.$$
>
> **Method:** Use these properties to combine integrals, reverse limits, separate sums or compare values without recalculating an antiderivative.

### 2.4. Even and Odd Functions (Properties 7 and 8)

> [!NOTE]
> An **odd function** satisfies $f(-x)=-f(x)$.
>
> $$\int_{-a}^a f(x)\,dx=0.$$
>
> An **even function** satisfies $f(-x)=f(x)$.
>
> $$\int_{-a}^a f(x)\,dx=2\int_0^a f(x)\,dx.$$
>
> These rules require an integrable function and a symmetric interval $[-a,a]$, with $a\ge0$.
>
> **Example.** $x^3$ is odd and $x^2$ is even.
>
> $$\int_{-1}^1x^3\,dx=0,\qquad \int_{-1}^1 x^2\,dx=2\left[\frac{x^3}{3}\right]_0^1=\frac23.$$
>
> **Method:** Check symmetry by replacing $x$ with $-x$. Use the correct rule only when the limits are symmetric.

---

## 3. Fundamental Theorem of Calculus

### 3.1. FTC Part 1 — Differentiating an Integral

> [!NOTE]
> If $f$ is continuous on an interval containing the limits, and
>
> $$F(x)=\int_a^x f(t)\,dt,$$
>
> then
>
> $$F'(x)=f(x).$$
>
> For differentiable limits $u(x)$ and $v(x)$, the Chain Rule gives
>
> $$\frac{d}{dx}\int_{u(x)}^{v(x)}f(t)\,dt=f(v(x))v'(x)-f(u(x))u'(x).$$
>
> **Example.** Find the derivative of
>
> $$A(x)=\int_{x^3}^{2}e^{-t^2}\,dt.$$
>
> The upper limit is constant and the lower limit is $x^3$.
>
> $$A'(x)=-e^{-(x^3)^2}\cdot3x^2=-3x^2e^{-x^6}.$$
>
> **Method:** Substitute each variable limit into $f$, multiply by the derivative of that limit, and subtract the lower-limit term. No antiderivative is needed.

### 3.2. FTC Part 2 — Newton–Leibniz Formula

> [!NOTE]
> If $f$ is continuous and $F'(x)=f(x)$ on an interval containing $a$ and $b$,
>
> $$\int_a^b f(x)\,dx=[F(x)]_a^b=F(b)-F(a).$$
>
> **Example.**
>
> $$\int_0^1 x^2\,dx=\left[\frac{x^3}{3}\right]_0^1=\frac13.$$
>
> **Method:** Find an antiderivative, substitute the upper limit, then subtract the value at the lower limit. Do not add $C$ to the final definite integral.

### 3.3. Applying Substitution and By Parts to Definite Integrals

> [!NOTE]
> The same two integration methods also work with limits.
>
> **Substitution:**
>
> $$\int_a^b f(g(x))g'(x)\,dx=\int_{g(a)}^{g(b)}f(u)\,du.$$
>
> **Integration by parts:**
>
> $$\int_a^b u\,dv=[uv]_a^b-\int_a^b v\,du.$$
>
> **Example.**
>
> $$\int_0^1 2xe^{x^2}\,dx=\int_0^1 e^u\,du=e-1,\quad u=x^2.$$
>
> **Method:** For substitution, change both limits to the new variable, or return to $x$ before applying the original limits. For by parts, evaluate the boundary term and the remaining integral.

---

## 4. Approximate Integration (Numerical Integration)

When finding an elementary antiderivative is difficult or impossible, for example for $\sin(x^2)$, numerical methods can approximate a definite integral by adding areas. For all three methods below, divide $[a,b]$ into $n$ equal subintervals:

$$h=\Delta x=\frac{b-a}{n},\qquad x_i=a+ih,\qquad y_i=f(x_i).$$

### 4.1. Midpoint Rule

> [!NOTE]
> Approximate the curve using rectangles whose heights are calculated at the middle of each subinterval.
>
> $$m_i=\frac{x_{i-1}+x_i}{2}=a+(i-\tfrac12)h.$$
>
> $$\int_a^b f(x)\,dx\approx M_n=h\sum_{i=1}^n f(m_i).$$
>
> **Example.** Approximate $\int_1^2 1/x\,dx$ using $n=2$.
>
> $$h=0.5,\qquad m_1=1.25,\quad m_2=1.75.$$
>
> $$M_2=0.5\left(\frac1{1.25}+\frac1{1.75}\right)\approx0.685714.$$
>
> **Method:** Calculate the width and midpoints, evaluate the function at the midpoints, add the values, and multiply by $h$. Do not use endpoints.

### 4.2. Trapezoidal Rule

> [!NOTE]
> Approximate the curve by straight lines between adjacent endpoints. The area of each trapezoid is $h(y_{i-1}+y_i)/2$.
>
> $$T_n=\frac h2[y_0+2y_1+2y_2+\cdots+2y_{n-1}+y_n].$$
>
> **Example.** Approximate $\int_1^2x^2\,dx$ using $n=4$.
>
> $$h=0.25,\quad (x_0,\ldots,x_4)=(1,1.25,1.5,1.75,2).$$
>
> $$T_4=\frac{0.25}{2}[1+2(1.5625+2.25+3.0625)+4]=2.34375.$$
>
> **Method:** Evaluate the function at all endpoints. Use the weights $1,2,2,\ldots,2,1$, then multiply by $h/2$.

### 4.3. Simpson's Rule

> [!NOTE]
> Approximate each pair of subintervals by a parabola. For three equally spaced points, the integral of the interpolating quadratic is $h(y_0+4y_1+y_2)/3$.
>
> $$S_n=\frac h3[y_0+4y_1+2y_2+4y_3+\cdots+2y_{n-2}+4y_{n-1}+y_n].$$
>
> **Condition:** $n$ must be a positive even integer.
>
> **Example.** Approximate $\int_0^2 5x^2\,dx$ using $n=4$.
>
> $$h=0.5,\qquad (y_0,\ldots,y_4)=(0,1.25,5,11.25,20).$$
>
> $$S_4=\frac{0.5}{3}[0+4(1.25)+2(5)+4(11.25)+20]=\frac{40}{3}.$$
>
> **Method:** Evaluate all endpoints. Use weights $1,4,2,4,2,\ldots,4,1$, then multiply by $h/3$. The odd-indexed interior points have weight 4 and the even-indexed interior points have weight 2.

### 4.4. Choosing an Integration Method

> [!NOTE]
> **By definition:** Use Riemann sums when the question asks for a limit or a calculation from the definition.
>
> **By theorem:** Use $F(b)-F(a)$ when an antiderivative is available.
>
> **By approximation:** Use the rectangular, Midpoint, Trapezoidal or Simpson method when asked to approximate a value or when an elementary antiderivative is not available.
>
> **Example.** For $\int_0^1\sin(x^2)\,dx$, a numerical rule is appropriate because the integrand has no elementary antiderivative.
>
> **Method:** Read the requested method first. For a numerical question, use the given $n$ and round only at the end.

---

## 5. Improper Integrals

An ordinary definite integral has finite limits and a bounded integrand. An **improper integral** has an infinite interval (Type I) or an unbounded integrand (Type II). It **converges** if all required limits are finite and **diverges** otherwise.

### 5.1. Type I — Infinite Limits

> [!NOTE]
> Replace the infinite bound with a finite variable and take a limit.
>
> $$\int_a^\infty f(x)\,dx=\lim_{t\to\infty}\int_a^t f(x)\,dx.$$
>
> $$\int_{-\infty}^b f(x)\,dx=\lim_{t\to-\infty}\int_t^b f(x)\,dx.$$
>
> For two infinite limits, split at any finite point $c$:
>
> $$\int_{-\infty}^\infty f(x)\,dx=\int_{-\infty}^c f(x)\,dx+\int_c^\infty f(x)\,dx.$$
>
> Both integrals must converge separately.
>
> **Example.**
>
> $$\begin{aligned}\int_0^\infty e^{-x/2}\,dx&=\lim_{t\to\infty}[-2e^{-x/2}]_0^t\\&=\lim_{t\to\infty}(2-2e^{-t/2})=2.\end{aligned}$$
>
> Therefore, the integral converges.
>
> **Method:** Write the limit, evaluate the finite integral, then calculate the limit. Use substitution, by parts or L'Hôpital's Rule if needed. Never directly substitute infinity as a number.

### 5.2. Type I — p-Integrals

> [!NOTE]
> For $I=\int_1^\infty x^{-p}\,dx$,
>
> $$I=\begin{cases}\dfrac1{p-1},&p>1\quad\text{(converges)},\\+\infty,&p\le1\quad\text{(diverges)}.\end{cases}$$
>
> For $p\ne1$, the finite integral is $(t^{1-p}-1)/(1-p)$. For $p=1$, it is $\ln t$, which tends to infinity.
>
> **Example.**
>
> $$\int_1^\infty\frac{dx}{x^3}=\frac1{3-1}=\frac12\quad\text{(convergent)}.$$
>
> $$\int_1^\infty\frac{dx}{\sqrt{x}}\quad\text{diverges because }p=\tfrac12.$$
>
> **Method:** Rewrite the integrand as $1/x^p$ and compare $p$ with 1. This rule is for the infinite interval, not a singularity at zero.

### 5.3. Type II — Unbounded Integrands

> [!NOTE]
> If $f$ becomes unbounded at a finite endpoint, use a one-sided limit:
>
> $$\int_a^b f(x)\,dx=\lim_{t\to a^+}\int_t^b f(x)\,dx\quad\text{(singularity at }a\text{)}.$$
>
> $$\int_a^b f(x)\,dx=\lim_{t\to b^-}\int_a^t f(x)\,dx\quad\text{(singularity at }b\text{)}.$$
>
> If the singularity is at an interior point $c$, split the integral at $c$ and evaluate the left and right limits independently. Both must converge.
>
> **Example.**
>
> $$\int_0^1\frac{dx}{\sqrt{x}}=\lim_{t\to0^+}[2\sqrt{x}]_t^1=\lim_{t\to0^+}(2-2\sqrt t)=2.$$
>
> The integral converges.
>
> **Method:** Find every point where the integrand becomes unbounded, split at those points, use the correct one-sided limits, then check each limit. Do not cancel divergent terms on opposite sides of a singularity.

### 5.4. Comparison Test for Improper Integrals

> [!NOTE]
> Assume $0\le g(x)\le f(x)$ on the relevant interval (or sufficiently far along an infinite interval). Then:
>
> - If the integral of the **larger** function $f$ converges, the integral of the smaller function $g$ also converges.
> - If the integral of the **smaller** function $g$ diverges, the integral of the larger function $f$ also diverges.
>
> The test works for Type I and Type II improper integrals under the corresponding nonnegativity and comparison conditions.
>
> **Example.** Determine whether $\int_1^\infty\sin^2x/(x^2+1)\,dx$ converges.
>
> $$0\le\frac{\sin^2x}{x^2+1}\le\frac1{x^2},\quad x\ge1.$$
>
> Since $\int_1^\infty 1/x^2\,dx=1$, the given integral converges by comparison.
>
> **Method:** Find a simple nonnegative comparison function, prove the inequality, and apply the correct implication. Smaller than a divergent function or larger than a convergent function gives no conclusion. This test determines convergence, not the exact integral value.

---

**Coverage:** Indefinite integration (slides 4–9), definite integration (10–22), FTC (23–26), approximate integration (27–36), improper integrals (37–51). The total-area formula, definite versions of substitution/by parts, and general variable-limit derivative formula are short standard consequences included to make the methods easier to apply; examples are adapted or newly chosen for revision.
