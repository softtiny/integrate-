

## 1. Setup

Let $q_x, q_y, q_z$ be rotations about the principal axes $\mathbf{i}, \mathbf{j}, \mathbf{k}$. A general rotation is factored as

```math
q = q_x(\alpha)\, q_y(\beta)\, q_z(\gamma)
```

with half-angle unit quaternions

```math
q_x(\alpha) = \cos\tfrac{\alpha}{2} + \mathbf{i}\sin\tfrac{\alpha}{2},\quad
q_y(\beta) = \cos\tfrac{\beta}{2} + \mathbf{j}\sin\tfrac{\beta}{2},\quad
q_z(\gamma) = \cos\tfrac{\gamma}{2} + \mathbf{k}\sin\tfrac{\gamma}{2}
```

Write $c_\alpha = \cos\tfrac{\alpha}{2}$, $s_\alpha = \sin\tfrac{\alpha}{2}$, and similarly for $\beta$ and $\gamma$.

## 2. The product in components

Multiplying out using $\mathbf{i}\mathbf{j}=\mathbf{k}$, $\mathbf{j}\mathbf{k}=\mathbf{i}$, $\mathbf{k}\mathbf{i}=\mathbf{j}$, and $\mathbf{i}^2=\mathbf{j}^2=\mathbf{k}^2=-1$ gives

```math
q_0 = c_\alpha c_\beta c_\gamma - s_\alpha s_\beta s_\gamma
```

```math
q_1 = s_\alpha c_\beta c_\gamma + c_\alpha s_\beta s_\gamma
```

```math
q_2 = c_\alpha s_\beta c_\gamma - s_\alpha c_\beta s_\gamma
```

```math
q_3 = c_\alpha c_\beta s_\gamma + s_\alpha s_\beta c_\gamma
```

So a given unit quaternion $q$ factors this way when there are angles $\alpha,\beta,\gamma$ that satisfy these four equations.

## 3. Matching the rotation matrix

For the corresponding rotation matrix $R = R_x(\alpha)R_y(\beta)R_z(\gamma)$, the entries are

```math
R = \begin{pmatrix}
c_\beta c_\gamma & -c_\beta s_\gamma & s_\beta \\
c_\alpha s_\gamma + s_\alpha s_\beta c_\gamma & c_\alpha c_\gamma - s_\alpha s_\beta s_\gamma & -s_\alpha c_\beta \\
s_\alpha s_\gamma - c_\alpha s_\beta c_\gamma & s_\alpha c_\gamma + c_\alpha s_\beta s_\gamma & c_\alpha c_\beta
\end{pmatrix}
```

Here $c_\alpha, s_\alpha$ denote $\cos\alpha, \sin\alpha$ in this matrix. The angles are read off directly:

```math
\sin\beta = R_{13}
```

```math
\alpha = \operatorname{atan2}(-R_{23},\, R_{33}), \qquad
\gamma = \operatorname{atan2}(-R_{12},\, R_{11})
```

These formulas are valid for $\cos\beta \neq 0$, that is, $R_{13} \neq \pm 1$.

## 4. The criterion and the singular case

- **Generic case:** Every rotation $R$ with $|R_{13}| < 1$ has exactly one factorization with $\beta \in (-\pi/2, \pi/2)$. This is a Tait-Bryan (Cardan) factorization about the axis sequence $\mathbf{i}\mathbf{j}\mathbf{k}$.
- **Singular case (gimbal lock):** If $R_{13} = \pm 1$, then $\cos\beta = 0$ and only $\alpha \pm \gamma$ (or $\alpha \mp \gamma$) is determined. Infinitely many factorizations exist, and the individual angles are not unique.

## 5. The other sequences

There are 12 such sequences in total: 6 Tait-Bryan sequences, where all three axes are different (such as $\mathbf{i}\mathbf{j}\mathbf{k}$, $\mathbf{k}\mathbf{j}\mathbf{i}$, and so on), and 6 Euler sequences, where the first and last axes match (such as $\mathbf{i}\mathbf{j}\mathbf{i}$ or $\mathbf{k}\mathbf{i}\mathbf{k}$). Each one has its own singular set. For Euler sequences the singularity occurs when the middle angle is $0$ or $\pi$.

## 6. Quaternion form of the criterion

In quaternion language, the reading of $\beta$ becomes

```math
\sin\tfrac{\beta}{2}\;\text{and}\;\cos\tfrac{\beta}{2}\;\text{are obtained from}\;
q_2 c_\alpha\ldots
```

More usefully, the middle angle can be found from the quaternion components directly, using the fact that $q_0^2+q_1^2+q_2^2+q_3^2 = 1$:

```math
\sin\beta = 2\,(q_0 q_2 + q_1 q_3)
```

The angles $\alpha$ and $\gamma$ then come from the quadrant-correct arctangents of combinations of $q_0, q_1, q_2, q_3$.
