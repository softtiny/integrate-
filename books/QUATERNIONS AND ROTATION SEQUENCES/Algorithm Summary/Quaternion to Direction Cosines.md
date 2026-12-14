

## 1. Setup

Let $q = q_0 + q_1 i + q_2 j + q_3 k$ be a unit quaternion, $N(q) = q_0^2 + q_1^2 + q_2^2 + q_3^2 = 1$. Write the vector part as $\vec{q} = (q_1, q_2, q_3)$, and let $[\vec{q}]_\times$ be its skew-symmetric matrix:

$$
[\vec{q}]_\times =
\begin{pmatrix}
0 & -q_3 & q_2 \\
q_3 & 0 & -q_1 \\
-q_2 & q_1 & 0
\end{pmatrix}
$$

## 2. Active and Passive Forms

The active matrix $\mathbf{R}(q)$ (from the rotation operator answer) rotates vectors. The passive matrix $\mathbf{C}(q)$, the direction cosine matrix, has entries $C_{ij} = \hat{e}_i' \cdot \hat{e}_j$. They are transposes of each other:

$$
\mathbf{C}(q) = \mathbf{R}(q)^T = \mathbf{R}(q^*)
$$

The active form is

$$
\mathbf{R}(q) =
\begin{pmatrix}
1 - 2(q_2^2 + q_3^2) & 2(q_1 q_2 - q_0 q_3) & 2(q_1 q_3 + q_0 q_2) \\
2(q_1 q_2 + q_0 q_3) & 1 - 2(q_1^2 + q_3^2) & 2(q_2 q_3 - q_0 q_1) \\
2(q_1 q_3 - q_0 q_2) & 2(q_2 q_3 + q_0 q_1) & 1 - 2(q_1^2 + q_2^2)
\end{pmatrix}
$$

so the direction cosine matrix is

$$
\mathbf{C}(q) =
\begin{pmatrix}
1 - 2(q_2^2 + q_3^2) & 2(q_1 q_2 + q_0 q_3) & 2(q_1 q_3 - q_0 q_2) \\
2(q_1 q_2 - q_0 q_3) & 1 - 2(q_1^2 + q_3^2) & 2(q_2 q_3 + q_0 q_1) \\
2(q_1 q_3 + q_0 q_2) & 2(q_2 q_3 - q_0 q_1) & 1 - 2(q_1^2 + q_2^2)
\end{pmatrix}
$$

## 3. Compact Matrix Form

Using the identity $\vec{q}\,\vec{q}^{\,T}$, the same matrix can be written as

$$
\mathbf{C}(q) = (q_0^2 - \vec{q}\cdot\vec{q})\,\mathbf{I} + 2\,\vec{q}\,\vec{q}^{\,T} - 2q_0\,[\vec{q}]_\times
$$

Check one entry: the $(1,2)$ entry is $2q_1 q_2 - 2q_0(-q_3) = 2(q_1 q_2 + q_0 q_3)$, which matches. This form is useful for symbolic work and for deriving properties.

## 4. Equivalent Diagonal Forms

Since $q_0^2 + q_1^2 + q_2^2 + q_3^2 = 1$, each diagonal entry can be written in several ways. For example,

$$
C_{11} = q_0^2 + q_1^2 - q_2^2 - q_3^2 = 2q_0^2 + 2q_1^2 - 1
$$


## 5. Properties of $\mathbf{C}(q)$

**Orthogonality:**

$$
\mathbf{C}^T\mathbf{C} = \mathbf{I}, \qquad \det\mathbf{C} = +1
$$

**Trace:**

$$
\operatorname{tr}\mathbf{C} = 3 - 4(q_1^2 + q_2^2 + q_3^2) = 4q_0^2 - 1
$$

The trace is the quantity used to recover $q_0$ when converting back, and it gives the rotation angle through $\operatorname{tr}\mathbf{C} = 1 + 2\cos\theta$.

**Sign invariance:** $\mathbf{C}(-q) = \mathbf{C}(q)$, because every entry is quadratic in $q$ or a product of two components. So $q$ and $-q$ give the same matrix.

**Identity:** $\mathbf{C}(1,0,0,0) = \mathbf{I}$.

## 6. Algorithm Steps

1. Normalize $q$ if it was not already unit length: $q \leftarrow q / \|q\|$.
2. Compute the products $q_0^2, q_1^2, q_2^2, q_3^2$ and $q_iq_j$ needed.
3. Fill the diagonal entries using $1 - 2(\cdot)$ form.
4. Fill the off-diagonal entries with the sign pattern in Section 2.
5. Check $\operatorname{tr}\mathbf{C} = 4q_0^2 - 1$ and $\mathbf{C}^T\mathbf{C} = \mathbf{I}$.
6. uses the active convention, transpose $\mathbf{C}$ to get $\mathbf{R}(q)$.

## 7. Inverse: Direction Cosine Matrix to Quaternion

From the entries of $\mathbf{C}$, the components are

$$
4q_0^2 = 1 + \operatorname{tr}\mathbf{C}
$$

$$
4q_0 q_1 = C_{23} - C_{32}, \qquad
4q_0 q_2 = C_{31} - C_{13}, \qquad
4q_0 q_3 = C_{12} - C_{21}
$$

These follow directly from Section 2. For example, $C_{23} - C_{32} = 2(q_2q_3 + q_0q_1) - 2(q_2q_3 - q_0q_1) = 4q_0q_1$.

When $q_0$ is near zero, dividing by $4q_0$ loses accuracy. In that case, use Shepperd's method: compute the four candidates $4q_0^2$, $4q_1^2$, $4q_2^2$, $4q_3^2$ from the diagonal, choose the largest, and derive the other three components by dividing the off-diagonal sums and differences by that component.

## 8. Worked Example

Take $q = \left(\tfrac12, \tfrac12, \tfrac12, \tfrac12\right)$, which is a $120^\circ$ rotation about $\frac{1}{\sqrt{3}}(1,1,1)$. Here $q_0^2 = q_1^2 = q_2^2 = q_3^2 = \tfrac14$.

Diagonal entries:

$$
C_{11} = 1 - 2\left(\tfrac14 + \tfrac14\right) = 0, \qquad C_{22} = 0, \qquad C_{33} = 0
$$

Off-diagonal entries:

$$
C_{12} = 2\left(\tfrac14 + \tfrac14\right) = 1, \qquad C_{23} = 2\left(\tfrac14 + \tfrac14\right) = 1, \qquad C_{31} = 2\left(\tfrac14 + \tfrac14\right) = 1
$$

$$
C_{21} = 2\left(\tfrac14 - \tfrac14\right) = 0, \qquad C_{32} = 0, \qquad C_{13} = 0
$$

So

$$
\mathbf{C}(q) =
\begin{pmatrix}
0 & 1 & 0 \\
0 & 0 & 1 \\
1 & 0 & 0
\end{pmatrix}
$$

Checks: $\det\mathbf{C} = +1$ (it is a cyclic permutation), and $\operatorname{tr}\mathbf{C} = 0 = 4q_0^2 - 1$. ✓

Inverse: $4q_0^2 = 1 + 0 = 1$, so $q_0 = \tfrac12$. Then $q_1 = \frac{C_{23} - C_{32}}{4q_0} = \frac{1}{2}$, $q_2 = \frac{C_{31} - C_{13}}{4q_0} = \frac12$, $q_3 = \frac{C_{12} - C_{21}}{4q_0} = \frac12$. This recovers the original quaternion. ✓


