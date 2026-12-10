

## 1. Euler's Rotation Theorem

Any rotation of $\mathbb{R}^3$ about the origin is equivalent to a single rotation by some angle $\theta$ about some fixed axis $\hat{u}$. So a rotation can be described by just four numbers: a unit axis $\hat{u} = (u_1, u_2, u_3)$ with $\|\hat{u}\| = 1$, and an angle $\theta$.

The axis $\hat{u}$ is the only direction left unchanged by the rotation. Every vector parallel to it is fixed:

$$
\mathbf{R}\,\hat{u} = \hat{u}
$$

That is, $\hat{u}$ is an eigenvector of $\mathbf{R}$ with eigenvalue $1$.

## 2. Axis-Angle to Quaternion

Using the unit quaternion convention from the rotation operator answer:

$$
q = q_0 + q_1 i + q_2 j + q_3 k = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\left(u_1 i + u_2 j + u_3 k\right)
$$

Equivalently, in scalar-vector form:

$$
q = \left(\cos\frac{\theta}{2},\; \sin\frac{\theta}{2}\,\hat{u}\right)
$$

The half-angle is what makes composition work. The sandwich product $q \otimes v \otimes q^*$ turns this half-angle into the full angle $\theta$ acting on $v$.

## 3. Quaternion to Axis-Angle

Given a unit quaternion $q = (q_0, \vec{q})$ with $\vec{q} = (q_1, q_2, q_3)$:

$$
\theta = 2\,\operatorname{atan2}\!\left(\|\vec{q}\|,\; q_0\right)
$$

$$
\hat{u} = \frac{\vec{q}}{\|\vec{q}\|}
$$

Using $\operatorname{atan2}$ instead of $\arccos(q_0)$ is more accurate near $\theta = 0$, where $\|\vec{q}\|$ is small.

**Sign convention:** If $q_0 < 0$, replace $q$ by $-q$. This gives the same rotation with $q_0 \ge 0$, so $\theta \in [0, \pi]$. Both $q$ and $-q$ represent the same rotation, which is why this step is needed for a unique answer.

## 4. Angle from the Rotation Matrix

The trace of the active rotation matrix $\mathbf{R}$ depends only on the angle:

$$
\operatorname{tr}\mathbf{R} = 1 + 2\cos\theta
$$

So

$$
\theta = \arccos\!\left(\frac{\operatorname{tr}\mathbf{R} - 1}{2}\right)
$$

This form only gives $\theta \in [0, \pi]$, and it loses accuracy near $0$ and $\pi$ where $\arccos$ is ill-conditioned. The quaternion route is more stable.

To confirm the trace identity from the quaternion form, use $q_0 = \cos\frac{\theta}{2}$:

$$
\operatorname{tr}\mathbf{R}(q) = 4q_0^2 - 1 = 4\cos^2\frac{\theta}{2} - 1 = 1 + 2\cos\theta
$$

## 5. Axis from the Rotation Matrix

The antisymmetric part of $\mathbf{R}$ carries the axis, scaled by $\sin\theta$:

$$
\mathbf{R} - \mathbf{R}^T = 2\sin\theta\,[\hat{u}]_\times,
\qquad
[\hat{u}]_\times = \begin{pmatrix} 0 & -u_3 & u_2 \\ u_3 & 0 & -u_1 \\ -u_2 & u_1 & 0 \end{pmatrix}
$$

Reading off the off-diagonal entries gives

$$
u_1 = \frac{R_{32} - R_{23}}{2\sin\theta}, \qquad
u_2 = \frac{R_{13} - R_{31}}{2\sin\theta}, \qquad
u_3 = \frac{R_{21} - R_{12}}{2\sin\theta}
$$

This formula breaks down when $\sin\theta = 0$, that is, at $\theta = 0$ or $\theta = \pi$.

**Check with the quaternion form:** $R_{32} - R_{23} = 4q_0 q_1 = 2\sin\theta\, u_1$, which confirms the expression above.

## 6. Special Cases

**$\theta = 0$ (identity):** The axis is undefined. Any $\hat{u}$ works, because the rotation does nothing. In quaternion form, $q = (1, \vec{0})$.

**$\theta = \pi$ (half turn):** Here $\sin\theta = 0$, so the matrix formula for the axis fails. Use the symmetric part instead:

$$
R_{ii} = 2u_i^2 - 1 \quad \Rightarrow \quad u_i = \sqrt{\frac{R_{ii} + 1}{2}}
$$

Then fix the signs of the other components using the entries $R_{ij} + R_{ji} = 2u_i u_j$. In quaternion form, the axis is simply $\vec{q}$ normalized, which avoids this issue.

## 7. Rotation Vector (Rodrigues Form)

Combining the angle and axis into a single vector gives the rotation vector:

$$
\vec{r} = \theta\,\hat{u}, \qquad \|\vec{r}\| = \theta
$$

Its quaternion form is

$$
q = \left(\cos\frac{\|\vec{r}\|}{2},\; \frac{\sin(\|\vec{r}\|/2)}{\|\vec{r}\|}\,\vec{r}\right)
$$

The rotation vector is useful for interpolation and for small-angle linearization, because $\vec{r}$ has only three components and no normalization constraint.

## 8. Rodrigues' Rotation Formula

Given $\hat{u}$ and $\theta$, a vector $\vec{v}$ is rotated by

$$
\vec{v}' = \vec{v}\cos\theta + (\hat{u}\times\vec{v})\sin\theta + \hat{u}\,(\hat{u}\cdot\vec{v})(1 - \cos\theta)
$$

Equivalently, in matrix form,

$$
\mathbf{R} = \mathbf{I} + \sin\theta\,[\hat{u}]_\times + (1 - \cos\theta)\,[\hat{u}]_\times^2
$$

This should agree with the matrix $\mathbf{R}(q)$ from the quaternion form for the same $(\hat{u}, \theta)$.

## 9. Algorithm Steps

**Quaternion to axis and angle:**
1. Given $q = (q_0, q_1, q_2, q_3)$, if $q_0 < 0$, set $q \leftarrow -q$.
2. Compute $s = \|\vec{q}\| = \sqrt{q_1^2 + q_2^2 + q_3^2}$.
3. Set $\theta = 2\operatorname{atan2}(s, q_0)$.
4. If $s > \varepsilon$, set $\hat{u} = \vec{q}/s$. Otherwise, set $\hat{u}$ to any unit vector, since $\theta \approx 0$.

**Rotation matrix to axis and angle:**
1. Compute $\theta = \arccos\!\left(\frac{\operatorname{tr}\mathbf{R} - 1}{2}\right)$.
2. If $\sin\theta \neq 0$, compute $\hat{u}$ from the antisymmetric part.
3. If $\sin\theta = 0$, use the diagonal and symmetric entries, or convert to a quaternion first.

**Axis and angle to quaternion:**
1. Normalize $\hat{u}$ if needed.
2. Compute $q = \left(\cos\frac{\theta}{2},\; \sin\frac{\theta}{2}\,\hat{u}\right)$.

## 10. Worked Example

Rotate by $\theta = 120^\circ$ about the axis $\hat{u} = \frac{1}{\sqrt{3}}(1, 1, 1)$.

The quaternion is

$$
q = \left(\cos 60^\circ,\; \sin 60^\circ \cdot \frac{1}{\sqrt{3}}(1,1,1)\right) = \left(\frac{1}{2},\; \frac{1}{2}, \frac{1}{2}, \frac{1}{2}\right)
$$

Check the norm: $N(q) = \frac{1}{4}\cdot 4 = 1$. ✓

Recover the angle: $\|\vec{q}\| = \sqrt{3/4} = \frac{\sqrt{3}}{2}$, so $\theta = 2\operatorname{atan2}\!\left(\frac{\sqrt{3}}{2}, \frac{1}{2}\right) = 2 \cdot 60^\circ = 120^\circ$. ✓

Recover the axis: $\hat{u} = \vec{q}/\|\vec{q}\| = \frac{1}{\sqrt{3}}(1,1,1)$. ✓

Check with the matrix. From the rotation operator formulas, the first column of $\mathbf{R}(q)$ is

$$
\mathbf{R}(q)\,\hat{x} = \begin{pmatrix} 1 - 2(\tfrac14 + \tfrac14) \\ 2(\tfrac14 + \tfrac14) \\ 2(\tfrac14 - \tfrac14) \end{pmatrix} = \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix}
$$

So $\hat{x} \mapsto \hat{y}$, and the rotation is a cyclic permutation of the axes. Its trace is $0$, so $1 + 2\cos\theta = 0$, giving $\cos\theta = -\tfrac12$ and $\theta = 120^\circ$. ✓
