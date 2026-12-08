

## 1. Definition of Direction Cosines

For a vector $\vec{v} = (v_1, v_2, v_3)$ with direction angles $\alpha, \beta, \gamma$ measured from the $x$, $y$, and $z$ axes, the direction cosines are

$$
\ell = \cos\alpha = \frac{v_1}{\|\vec{v}\|}, \qquad
m = \cos\beta = \frac{v_2}{\|\vec{v}\|}, \qquad
n = \cos\gamma = \frac{v_3}{\|\vec{v}\|}
$$

with $\|\vec{v}\| = \sqrt{v_1^2 + v_2^2 + v_3^2}$.

## 2. The Fundamental Identity

For any direction,

$$
\ell^2 + m^2 + n^2 = 1
$$

This is why a unit vector $\hat{u}$ is fully described by two of its three direction cosines, with the third fixed up to sign.

## 3. Direction Cosine Matrix

Given two Cartesian frames $\{e_1, e_2, e_3\}$ and $\{e_1', e_2', e_3'\}$, the direction cosine matrix collects the cosines between each pair of axes:

$$
C_{ij} = \cos\bigl(\angle(e_i', e_j)\bigr) = e_i' \cdot e_j
$$

$$
\mathbf{C} =
\begin{pmatrix}
C_{11} & C_{12} & C_{13} \\
C_{21} & C_{22} & C_{23} \\
C_{31} & C_{32} & C_{33}
\end{pmatrix}
$$

Each row and each column is a unit vector, the rows (and columns) are mutually orthogonal, and

$$
\mathbf{C}^{T}\mathbf{C} = \mathbf{I}, \qquad \det \mathbf{C} = +1
$$

So $\mathbf{C}$ is a proper rotation matrix. This is why direction cosine matrices and rotation matrices are the same object, viewed in different ways.

## 4. Quaternion to Direction Cosine Matrix

For a unit quaternion $q = q_0 + q_1 i + q_2 j + q_3 k$, the direction cosine matrix is

$$
\mathbf{C}(q) =
\begin{pmatrix}
1 - 2(q_2^2 + q_3^2) & 2(q_1 q_2 + q_0 q_3) & 2(q_1 q_3 - q_0 q_2) \\
2(q_1 q_2 - q_0 q_3) & 1 - 2(q_1^2 + q_3^2) & 2(q_2 q_3 + q_0 q_1) \\
2(q_1 q_3 + q_0 q_2) & 2(q_2 q_3 - q_0 q_1) & 1 - 2(q_1^2 + q_2^2)
\end{pmatrix}
$$

**Convention warning:** this matrix is the transpose of the active rotation matrix $\mathbf{R}(q)$ from the earlier rotation-operator answer. The active matrix rotates a vector, while the direction cosine matrix (passive, or coordinate-transformation form) describes how the frame's axes are oriented. Many texts use one convention and some use the other, so check which one Kuipers uses before comparing signs.

## 5. Direction Cosine Matrix to Quaternion

Let $\mathbf{C}$ be the matrix in the convention above, and let $\operatorname{tr}\mathbf{C} = C_{11} + C_{22} + C_{33}$. Then

$$
q_0 = \frac{1}{2}\sqrt{1 + \operatorname{tr}\mathbf{C}}
$$

$$
q_1 = \frac{C_{23} - C_{32}}{4 q_0}, \qquad
q_2 = \frac{C_{31} - C_{13}}{4 q_0}, \qquad
q_3 = \frac{C_{12} - C_{21}}{4 q_0}
$$

This works when $q_0 \neq 0$. When $q_0$ is near zero (a rotation near $180^\circ$), use a numerically stable variant, such as Shepperd's method, which picks the largest of the four diagonal-based expressions to divide by.

## 6. Direction Cosines in Rotation Sequences

For a sequence of elementary rotations about the coordinate axes, the total direction cosine matrix is a product of the individual matrices. For a 3-2-1 sequence (yaw $\psi$ about $z$, pitch $\theta$ about $y$, roll $\phi$ about $x$), a common form is

$$
\mathbf{C} = \mathbf{C}_x(\phi)\, \mathbf{C}_y(\theta)\, \mathbf{C}_z(\psi)
$$

where

$$
\mathbf{C}_x(\phi) =
\begin{pmatrix}
1 & 0 & 0 \\
0 & \cos\phi & \sin\phi \\
0 & -\sin\phi & \cos\phi
\end{pmatrix}, \quad
\mathbf{C}_y(\theta) =
\begin{pmatrix}
\cos\theta & 0 & -\sin\theta \\
0 & 1 & 0 \\
\sin\theta & 0 & \cos\theta
\end{pmatrix}, \quad
\mathbf{C}_z(\psi) =
\begin{pmatrix}
\cos\psi & \sin\psi & 0 \\
-\sin\psi & \cos\psi & 0 \\
0 & 0 & 1
\end{pmatrix}
$$

The order of multiplication matters: the matrices are applied from right to left in the frame-transformation convention, so reversing the sequence gives a different result.

## 7. Recovering Euler Angles from the Matrix

For the 3-2-1 sequence above, in the same convention, one standard extraction is

$$
\theta = -\arcsin C_{13}, \qquad
\phi = \operatorname{atan2}(C_{23}, C_{33}), \qquad
\psi = \operatorname{atan2}(C_{12}, C_{11})
$$

These formulas are valid away from $\theta = \pm 90^\circ$, where the sequence hits gimbal lock and the individual angles are not uniquely determined. Quaternions avoid this singularity, which is one reason they are often preferred for composing rotations.

## 8. Algorithm Steps

1. Given a vector $\vec{v}$, compute $\|\vec{v}\|$ and divide each component by it to get $(\ell, m, n)$.
2. Check $\ell^2 + m^2 + n^2 = 1$ to catch arithmetic errors.
3. For a frame change, fill $C_{ij} = e_i' \cdot e_j$ or compute $\mathbf{C}(q)$ from a quaternion.
4. To convert back to a quaternion, compute $\operatorname{tr}\mathbf{C}$, then $q_0$, then the vector components.
5. For sequences, multiply the elementary direction cosine matrices in the correct order, then extract angles or the quaternion once at the end.

## 9. Worked Example

Find the direction cosines of $\vec{v} = (1, 2, 2)$.

$$
\|\vec{v}\| = \sqrt{1 + 4 + 4} = 3
$$

$$
\ell = \frac{1}{3}, \qquad m = \frac{2}{3}, \qquad n = \frac{2}{3}
$$

Check: $\ell^2 + m^2 + n^2 = \frac{1}{9} + \frac{4}{9} + \frac{4}{9} = 1$. ✓
