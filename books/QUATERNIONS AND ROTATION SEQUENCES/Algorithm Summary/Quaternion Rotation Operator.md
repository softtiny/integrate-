
## 1. Unit Quaternion Representation of a Rotation

A rotation by angle $\theta$ about a unit axis $\hat{u} = (u_1, u_2, u_3)$ is represented by a unit quaternion:

$$
q = q_0 + q_1 i + q_2 j + q_3 k = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\left(u_1 i + u_2 j + u_3 k\right)
$$

with the constraint

$$
N(q) = q_0^2 + q_1^2 + q_2^2 + q_3^2 = 1
$$

Because $q$ and $-q$ give the same rotation, each rotation corresponds to two quaternions.

## 2. The Rotation Operator

A vector $\vec{v} = (v_1, v_2, v_3)$ is embedded as a pure quaternion:

$$
v = 0 + v_1 i + v_2 j + v_3 k
$$

The rotation operator $\mathcal{R}_q$ acts on it by the sandwich product:

$$
\mathcal{R}_q(v) = q \otimes v \otimes q^{-1}
$$

For a unit quaternion, $q^{-1} = q^*$, so this is equivalently

$$
\mathcal{R}_q(v) = q \otimes v \otimes q^*
$$

The result $\mathcal{R}_q(v)$ has zero scalar part, so it is again a pure vector: the rotated vector.

## 3. Operator Split into Left and Right Multiplication

Define the two linear maps

$$
L_q(x) = q \otimes x, \qquad R_q(x) = x \otimes q
$$

Then the rotation operator factors as

$$
\mathcal{R}_q = L_q \circ R_{q^*}
$$

or, written with the operator notation,

$$
\mathcal{R}_q(v) = L_q\bigl(R_{q^*}(v)\bigr)
$$

Each of $L_q$ and $R_q$ is a $4 \times 4$ matrix, which makes the rotation operator easy to implement.

## 4. Equivalent 3×3 Rotation Matrix

Expanding $q \otimes v \otimes q^*$ gives the familiar matrix (Euler–Rodrigues form):

$$
\mathbf{R}(q) =
\begin{pmatrix}
1 - 2(q_2^2 + q_3^2) & 2(q_1 q_2 - q_0 q_3) & 2(q_1 q_3 + q_0 q_2) \\
2(q_1 q_2 + q_0 q_3) & 1 - 2(q_1^2 + q_3^2) & 2(q_2 q_3 - q_0 q_1) \\
2(q_1 q_3 - q_0 q_2) & 2(q_2 q_3 + q_0 q_1) & 1 - 2(q_1^2 + q_2^2)
\end{pmatrix}
$$

Then $\vec{v}' = \mathbf{R}(q)\,\vec{v}$. Note that $\mathbf{R}(q)$ is orthogonal with $\det \mathbf{R} = +1$.

## 5. Composition of Rotations

Applying $q_1$ and then $q_2$ to a vector gives

$$
\mathcal{R}_{q_2}\bigl(\mathcal{R}_{q_1}(v)\bigr) = (q_2 \otimes q_1) \otimes v \otimes (q_2 \otimes q_1)^*
$$

So the combined operator is

$$
\mathcal{R}_{q_{\text{total}}}, \qquad q_{\text{total}} = q_2 \otimes q_1
$$

For a sequence of $n$ rotations applied in order $q_1, q_2, \ldots, q_n$:

$$
q_{\text{total}} = q_n \otimes q_{n-1} \otimes \cdots \otimes q_1
$$

The later rotation sits on the left. Reversing this order gives a different result in general, because quaternion multiplication is not commutative.

## 6. Algorithm Steps

1. Given axis $\hat{u}$ and angle $\theta$, form $q = \left(\cos\frac{\theta}{2},\; \sin\frac{\theta}{2}\,\hat{u}\right)$.
2. Normalize $q$ if the axis was not already unit length.
3. Embed the vector as $v = (0, \vec{v})$.
4. Compute $q \otimes v \otimes q^*$, or form $\mathbf{R}(q)$ once and reuse it for many vectors.
5. Read off the rotated vector from the vector part of the result.
6. For sequences, multiply the quaternions in reverse application order first, then apply the rotation once.

## 7. Worked Example

Rotate $\vec{v} = (1, 0, 0)$ by $90^\circ$ about the $z$-axis.

Here $\theta = 90^\circ$, $\hat{u} = (0, 0, 1)$, so

$$
q = \cos 45^\circ + \sin 45^\circ\, k = \frac{1}{\sqrt{2}} + \frac{1}{\sqrt{2}}\, k
$$

That is, $q_0 = \frac{1}{\sqrt{2}}$, $q_1 = q_2 = 0$, $q_3 = \frac{1}{\sqrt{2}}$.

The first column of $\mathbf{R}(q)$ gives the image of $\vec{x}$:

$$
\mathbf{R}(q)\begin{pmatrix}1\\0\\0\end{pmatrix}
=
\begin{pmatrix}
1 - 0 \\
2\left(0 + \tfrac{1}{2}\right) \\
2\left(0 - 0\right)
\end{pmatrix}
=
\begin{pmatrix}
1 \\ 1 \\ 0
\end{pmatrix}
$$

Hold on: the first entry should be $1 - 2(q_2^2 + q_3^2) = 1 - 2\left(0 + \tfrac{1}{2}\right) = 0$, so the correct result is

$$
\mathbf{R}(q)\begin{pmatrix}1\\0\\0\end{pmatrix}
=
\begin{pmatrix}
0 \\ 1 \\ 0
\end{pmatrix}
$$

This matches the expected result: $\vec{x}$ maps to $\vec{y}$ under a counterclockwise $90^\circ$ rotation about $z$.

