

## 1. Euler Angle-Axis Factors

Any unit quaternion can be written as a single rotation about one axis:

```math
q = \cos\tfrac{\theta}{2} + \mathbf{n}\,\sin\tfrac{\theta}{2},
\qquad |\mathbf{n}| = 1
```

Given $q = q_0 + q_1\mathbf{i} + q_2\mathbf{j} + q_3\mathbf{k}$, the angle and axis are recovered by

```math
\theta = 2\arccos q_0, \qquad
\mathbf{n} = \frac{q_1\mathbf{i} + q_2\mathbf{j} + q_3\mathbf{k}}{\sin(\theta/2)}
```

This is valid for $q_0 \neq \pm 1$. When $q_0 = \pm 1$, the rotation is the identity (or a full turn) and the axis is undetermined.

Since $q$ and $-q$ represent the same rotation, the choice $\theta \in [0,\pi]$ fixes the sign of $\mathbf{n}$ and is the usual convention.

## 2. Tracking Revisited

When a rotation is tracked over time as samples $q_0, q_1, \dots, q_N$, two problems arise.

**Sign continuity.** Since $q$ and $-q$ are the same rotation, the samples may flip sign arbitrarily. Enforce continuity by

```math
\text{if } q_k \cdot q_{k-1} < 0 \quad\text{then}\quad q_k \leftarrow -q_k
```

where $q_k\cdot q_{k-1}$ is the four-dimensional dot product.

**Angle unwrapping.** The Euler-angle functions $\operatorname{atan2}$ return values in a fixed interval, so the angles jump by $2\pi$ when they cross the branch cut. Unwrap them by adding multiples of $2\pi$ so that each angle changes by less than $\pi$ between samples. Because the half-angles enter the formulas, the unwrap is applied to the half-angle combinations, not to the full angles.

## 3. Repeated Principal Axis Factorization

Here the first and last axes coincide. Take the $\mathbf{i}\mathbf{j}\mathbf{i}$ sequence with half-angles $a, b, c$:

```math
q = (\cos a + \mathbf{i}\sin a)(\cos b + \mathbf{j}\sin b)(\cos c + \mathbf{i}\sin c)
```

Expanding with $\mathbf{i}\mathbf{j} = \mathbf{k}$, $\mathbf{j}\mathbf{i} = -\mathbf{k}$, and the other standard products gives

```math
q_0 = \cos b\,\cos(a+c), \qquad q_1 = \cos b\,\sin(a+c)
```

```math
q_2 = \sin b\,\cos(a-c), \qquad q_3 = \sin b\,\sin(a-c)
```

These are clean, and they show the structure directly. The pair $(q_0,q_1)$ depends only on $a+c$ and $b$, while $(q_2,q_3)$ depends only on $a-c$ and $b$. Check: $q_0^2+q_1^2 = \cos^2 b$ and $q_2^2+q_3^2 = \sin^2 b$, which sum to 1.

**Solving.** Set $b \in [0,\pi]$, so $\sin b \ge 0$:

```math
\cos b = \sqrt{q_0^2+q_1^2}, \qquad \sin b = \sqrt{q_2^2+q_3^2}
```

```math
b = \operatorname{atan2}\!\big(\sqrt{q_2^2+q_3^2},\ \sqrt{q_0^2+q_1^2}\big)
```

```math
a+c = \operatorname{atan2}(q_1, q_0), \qquad a-c = \operatorname{atan2}(q_3, q_2)
```

Then $a = \tfrac12\big[(a+c)+(a-c)\big]$ and $c = \tfrac12\big[(a+c)-(a-c)\big]$.

**Singular cases.** These occur when the middle angle is $0$ or $\pi$ (full-angle $\beta = 2b$):

- $b = 0$ (so $\sin b = 0$, $q_2 = q_3 = 0$): only $a+c$ is determined. $a-c$ is free.
- $b = \pi/2$ (so $\cos b = 0$, $q_0 = q_1 = 0$): only $a-c$ is determined. $a+c$ is free.





