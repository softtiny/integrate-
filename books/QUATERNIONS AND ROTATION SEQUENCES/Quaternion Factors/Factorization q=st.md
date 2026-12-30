
## 1. Setup

Write the unit quaternion in components:

```math
q = q_0 + q_1\mathbf{i} + q_2\mathbf{j} + q_3\mathbf{k}, \qquad q_0^2+q_1^2+q_2^2+q_3^2 = 1
```

Take the **principal-axis factor** to be a rotation about $\mathbf{j}$:

```math
s = s_0 + s_2\,\mathbf{j}, \qquad s_0^2 + s_2^2 = 1
```

Take the **orthogonal factor** to have no $\mathbf{j}$ component, so its axis lies in the $\mathbf{i}\mathbf{k}$-plane:

```math
t = t_0 + t_1\mathbf{i} + t_3\mathbf{k}, \qquad t_0^2 + t_1^2 + t_3^2 = 1
```

The factorization is

```math
q = s\,t
```

## 2. The product in components

Using $\mathbf{j}\mathbf{i} = -\mathbf{k}$ and $\mathbf{j}\mathbf{k} = \mathbf{i}$:

```math
(s_0 + s_2\mathbf{j})(t_0 + t_1\mathbf{i} + t_3\mathbf{k})
= s_0t_0 + (s_0t_1 + s_2t_3)\,\mathbf{i} + s_2t_0\,\mathbf{j} + (s_0t_3 - s_2t_1)\,\mathbf{k}
```

Matching components gives four equations:

```math
q_0 = s_0t_0, \qquad q_1 = s_0t_1 + s_2t_3, \qquad q_2 = s_2t_0, \qquad q_3 = s_0t_3 - s_2t_1
```

## 3. Counting degrees of freedom

The unknowns are $s_0, s_2$ (one angle after normalization) and $t_0, t_1, t_3$ (two angles after normalization), so there are three free parameters. A unit $q$ has three free parameters as well. Generically the factorization is therefore determined, up to sign, with no leftover freedom.

## 4. Solving

From $q_0 = s_0t_0$ and $q_2 = s_2t_0$:

```math
q_0^2 + q_2^2 = t_0^2(s_0^2 + s_2^2) = t_0^2
```

so

```math
t_0 = \pm\sqrt{q_0^2 + q_2^2}
```

Assuming $t_0 \neq 0$, the principal-axis factor is

```math
s_0 = \frac{q_0}{t_0}, \qquad s_2 = \frac{q_2}{t_0}
```

To solve for $t_1$ and $t_3$, form combinations of the last two equations:

```math
t_1 = s_0 q_1 - s_2 q_3, \qquad t_3 = s_2 q_1 + s_0 q_3
```

Substituting $s_0, s_2$ gives

```math
t_1 = \frac{q_0q_1 - q_2q_3}{t_0}, \qquad t_3 = \frac{q_0q_3 + q_1q_2}{t_0}
```

**Factorization result** (for $t_0 \neq 0$):

```math
t_0 = \pm\sqrt{q_0^2+q_2^2}, \qquad
s = \frac{q_0 + q_2\mathbf{j}}{t_0}, \qquad
t = \frac{t_0 + (q_0q_1 - q_2q_3)\,\mathbf{i}/t_0 \cdot t_0 + \dots}{}
```

More cleanly, $t = t_0 + t_1\mathbf{i} + t_3\mathbf{k}$ with $t_1$ and $t_3$ as above.

The unit-norm check works out: $t_0^2 + t_1^2 + t_3^2 = 1$ follows from $(q_0^2+q_2^2)+(q_1^2+q_3^2)=1$.

## 5. Sign choice

The sign of $t_0$ is free, and flipping it flips the signs of $s$ and $t$ together. Both factorizations give the same $q$, so there are exactly two solutions, related by $(s,t) \to (-s,-t)$.

## 6. Check with a known factorization

Let $s = \cos a + \mathbf{j}\sin a$ and $t = \cos b + \mathbf{i}\sin b$. Then

```math
q_0 = \cos a\cos b, \quad q_1 = \cos a\sin b, \quad q_2 = \sin a\cos b, \quad q_3 = -\sin a\sin b
```

Applying the formulas gives $t_0 = \cos b$, $s_0 = \cos a$, $s_2 = \sin a$, $t_1 = \sin b$, and $t_3 = 0$, which recovers the original factors.

## 7. Singular case

If $q_0 = q_2 = 0$, then $t_0 = 0$ and the formulas above fail. Then $q = q_1\mathbf{i} + q_3\mathbf{k}$ is a half-turn about an axis in the $\mathbf{i}\mathbf{k}$-plane. The equations reduce to

```math
q_1 = s_0t_1 + s_2t_3, \qquad q_3 = s_0t_3 - s_2t_1
```

with $s_0 = \cos a$ and $s_2 = \sin a$ free. This is a one-parameter family of factorizations, so the decomposition is not unique.

## 8. Geometric meaning

- $s$ is a rotation about the **principal axis** $\mathbf{j}$.
- $t$ is a rotation about an axis $\mathbf{u} = (t_1\mathbf{i} + t_3\mathbf{k})/\sin\varphi$, which is **orthogonal** to $\mathbf{j}$.
- So $q$ is the composition of two rotations about perpendicular axes, one of them fixed in advance. 

