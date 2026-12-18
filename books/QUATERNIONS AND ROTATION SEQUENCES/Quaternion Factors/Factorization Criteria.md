
## 1. Setup

```math
q = q_0 + \mathbf{v}, \qquad \mathbf{v} = q_1\,\mathbf{i} + q_2\,\mathbf{j} + q_3\,\mathbf{k}
```

A quaternion $q$ is **factorable** into $q = q' q''$ with prescribed "types" of factors. The main question is whether such a factorization exists, and under what condition on $q$.

## 2. Factorization into two pure quaternions

A pure quaternion $\mathbf{u}$ has zero real part. For pure $\mathbf{u}, \mathbf{w}$:

```math
\mathbf{u}\mathbf{w} = -\,\mathbf{u}\cdot\mathbf{w} + \mathbf{u}\times\mathbf{w}
```

**Criterion:** Every nonzero quaternion $q$ is a product of two pure quaternions.

*Sketch:* Choose a nonzero pure $\mathbf{u}$ perpendicular to the vector part of $q$ (always possible in $\mathbb{R}^3$). Then

```math
\mathbf{w} = \mathbf{u}^{-1} q = -\frac{\mathbf{u}}{|\mathbf{u}|^2}\, q
```

has real part $\dfrac{\mathbf{u}\cdot\mathbf{v}}{|\mathbf{u}|^2} = 0$, so $\mathbf{w}$ is pure. The factorization is $q = \mathbf{u}\mathbf{w}$.

## 3. Factorization into two rotation quaternions with prescribed axes

Write the factors as half-angle quaternions about unit axes $\mathbf{a}$ and $\mathbf{b}$:

```math
p = c_1 + s_1\,\mathbf{a}, \qquad r = c_2 + s_2\,\mathbf{b}
```

with $c_k = \cos\theta_k$, $s_k = \sin\theta_k$, and $c_k^2 + s_k^2 = 1$. Let

```math
\gamma = \mathbf{a}\cdot\mathbf{b}, \qquad \Delta = 1-\gamma^2 = |\mathbf{a}\times\mathbf{b}|^2 \neq 0
```

Expanding the product $q = pr$ gives

```math
q_0 = c_1 c_2 - \gamma\, s_1 s_2
```

```math
\mathbf{v} = c_2 s_1\,\mathbf{a} + c_1 s_2\,\mathbf{b} + s_1 s_2\,(\mathbf{a}\times\mathbf{b})
```

Dotting $\mathbf{v}$ with $\mathbf{a}$, $\mathbf{b}$, and $\mathbf{a}\times\mathbf{b}$ isolates the unknown products:

```math
X := c_2 s_1 = \frac{\mathbf{v}\cdot\mathbf{a} - \gamma\,\mathbf{v}\cdot\mathbf{b}}{\Delta}
```

```math
Y := c_1 s_2 = \frac{\mathbf{v}\cdot\mathbf{b} - \gamma\,\mathbf{v}\cdot\mathbf{a}}{\Delta}
```

```math
P := s_1 s_2 = \frac{\mathbf{v}\cdot(\mathbf{a}\times\mathbf{b})}{\Delta}
```

Since $(c_1c_2)(s_1s_2) = XY$, we have $c_1c_2 = XY/P$ when $P \neq 0$. Substituting into the expression for $q_0$:

**Factorization criterion (for unit $q$, $\mathbf{a}\not\parallel\mathbf{b}$, $P\neq 0$):**

```math
q_0 \, P = XY - \gamma\, P^2
```

Expanded in terms of $q$:

```math
q_0\,\big[\mathbf{v}\cdot(\mathbf{a}\times\mathbf{b})\big]\,\Delta
= \big(\mathbf{v}\cdot\mathbf{a}-\gamma\,\mathbf{v}\cdot\mathbf{b}\big)\big(\mathbf{v}\cdot\mathbf{b}-\gamma\,\mathbf{v}\cdot\mathbf{a}\big)
- \gamma\,\big[\mathbf{v}\cdot(\mathbf{a}\times\mathbf{b})\big]^2
```

**Interpretation:**
- Unit quaternions form a 3-sphere, and the factorizable ones form a 2-parameter family (the two angles), so exactly **one scalar condition** must hold. That is the criterion.
- Any unit $q$ satisfying it factors as $q = pr$ with the given axes. Two angle solutions usually exist, related by sign changes.

**Check ($\mathbf{a}=\mathbf{i}$, $\mathbf{b}=\mathbf{j}$, $\gamma=0$):** The criterion becomes $q_0 s_1 s_2 = (s_1c_2)(c_1s_2)$, which holds identically because $q_0 = c_1c_2$. This matches the direct expansion $(c_1+s_1\mathbf{i})(c_2+s_2\mathbf{j})$.

## 4. Rotation-sequence meaning

If $q$ represents a rotation, the factorization $q = pr$ says the rotation is the composition of a rotation about $\mathbf{b}$ followed by one about $\mathbf{a}$. The criterion then answers: **can a given rotation be produced by a two-step sequence about two prescribed axes?** This is the link between the chapter's factorization topic and Kuipers' rotation sequences (Euler and Tait-Bryan angles).
