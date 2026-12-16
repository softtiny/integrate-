

## 1. Setup

Let $\mathbf{C}$ be a proper rotation matrix ($\mathbf{C}^T\mathbf{C} = \mathbf{I}$, $\det\mathbf{C} = +1$) with entries $C_{ij}$. Assume it is the passive direction cosine matrix, $C_{ij} = \hat{e}_i' \cdot \hat{e}_j$, which matches the quaternion-to-DCM answer:

$$
\mathbf{C}(q) =
\begin{pmatrix}
1 - 2(q_2^2 + q_3^2) & 2(q_1 q_2 + q_0 q_3) & 2(q_1 q_3 - q_0 q_2) \\
2(q_1 q_2 - q_0 q_3) & 1 - 2(q_1^2 + q_3^2) & 2(q_2 q_3 + q_0 q_1) \\
2(q_1 q_3 + q_0 q_2) & 2(q_2 q_3 - q_0 q_1) & 1 - 2(q_1^2 + q_2^2)
\end{pmatrix}
$$

The task is to invert this map.

## 2. Key Identities from the Entries

Adding and subtracting symmetric off-diagonal pairs isolates the products $q_0 q_i$:

$$
C_{23} - C_{32} = 4q_0 q_1, \qquad C_{31} - C_{13} = 4q_0 q_2, \qquad C_{12} - C_{21} = 4q_0 q_3
$$

The sums isolate the products $q_i q_j$:

$$
C_{12} + C_{21} = 4q_1 q_2, \qquad C_{13} + C_{31} = 4q_1 q_3, \qquad C_{23} + C_{32} = 4q_2 q_3
$$

The trace gives the scalar part squared:

$$
\operatorname{tr}\mathbf{C} = 4q_0^2 - 1 \quad\Rightarrow\quad 4q_0^2 = 1 + \operatorname{tr}\mathbf{C}
$$

Also, the diagonal entries give

$$
C_{11} = q_0^2 + q_1^2 - q_2^2 - q_3^2, \qquad C_{22} = q_0^2 - q_1^2 + q_2^2 - q_3^2, \qquad C_{33} = q_0^2 - q_1^2 - q_2^2 + q_3^2
$$

Combining these with $q_0^2 + q_1^2 + q_2^2 + q_3^2 = 1$ yields

$$
4q_0^2 = 1 + C_{11} + C_{22} + C_{33}, \qquad 4q_1^2 = 1 + C_{11} - C_{22} - C_{33}
$$

$$
4q_2^2 = 1 - C_{11} + C_{22} - C_{33}, \qquad 4q_3^2 = 1 - C_{11} - C_{22} + C_{33}
$$

## 3. Standard Method (Trace-Based)

When $q_0$ is not small, take

$$
q_0 = \tfrac12\sqrt{1 + \operatorname{tr}\mathbf{C}}
$$

and then

$$
q_1 = \frac{C_{23} - C_{32}}{4q_0}, \qquad
q_2 = \frac{C_{31} - C_{13}}{4q_0}, \qquad
q_3 = \frac{C_{12} - C_{21}}{4q_0}
$$

This branch picks $q_0 \ge 0$, which gives $\theta \in [0, \pi]$.

## 4. Shepperd's Method (Numerically Stable)

Dividing by $4q_0$ loses accuracy when $q_0 \approx 0$, which is a rotation near $180^\circ$. Shepperd's method avoids this. Compute the four candidates

$$
s_0 = 1 + \operatorname{tr}\mathbf{C}, \quad s_1 = 1 + C_{11} - C_{22} - C_{33}, \quad s_2 = 1 - C_{11} + C_{22} - C_{33}, \quad s_3 = 1 - C_{11} - C_{22} + C_{33}
$$

Let $k = \arg\max_i s_i$. Then set $4q_k^2 = s_k$, so $q_k = \tfrac12\sqrt{s_k}$, and compute the other three components from the identities in Section 2 by dividing by $4q_k$. For example, if $k = 1$:

$$
q_0 = \frac{C_{23} - C_{32}}{4q_1}, \quad q_2 = \frac{C_{12} + C_{21}}{4q_1}, \quad q_3 = \frac{C_{13} + C_{31}}{4q_1}
$$

Each case follows the same pattern: the sums and differences of the off-diagonal pair that involve $q_k$ give the other components.

## 5. Sign Ambiguity

Both $q$ and $-q$ give the same $\mathbf{C}$. After computing the components, flip the sign of the whole quaternion. Choose the sign that makes $q_0 \ge 0$. Mixing signs across components from different branches gives a wrong quaternion, so always compute all four from one chosen $q_k$.

## 6. Algorithm Steps

1. Verify $\mathbf{C}^T\mathbf{C} = \mathbf{I}$ and $\det\mathbf{C} = +1$.
2. Compute $s_0, s_1, s_2, s_3$ from the trace and diagonal entries.
3. Find $k$ with the largest $s_k$.
4. Set $q_k = \tfrac12\sqrt{s_k}$.
5. Compute the other three components from the sums and differences of off-diagonal entries divided by $4q_k$.
6. Normalize $q$ to remove rounding error.
7. If $q_0 < 0$, multiply the whole quaternion by $-1$.

## 7. Worked Example

Take the DCM from the $120^\circ$ rotation about $\tfrac{1}{\sqrt{3}}(1,1,1)$:

$$
\mathbf{C} =
\begin{pmatrix}
0 & 1 & 0 \\
0 & 0 & 1 \\
1 & 0 & 0
\end{pmatrix}
$$

Diagonal and trace: $C_{11} = C_{22} = C_{33} = 0$, $\operatorname{tr}\mathbf{C} = 0$.

Candidates: $s_0 = 1$, $s_1 = 1$, $s_2 = 1$, $s_3 = 1$. All are equal, so take $k = 0$.

$$
q_0 = \tfrac12\sqrt{1} = \tfrac12
$$

$$
q_1 = \frac{C_{23} - C_{32}}{4q_0} = \frac{1 - 0}{2} = \tfrac12, \qquad
q_2 = \frac{C_{31} - C_{13}}{4q_0} = \frac{1 - 0}{2} = \tfrac12, \qquad
q_3 = \frac{C_{12} - C_{21}}{4q_0} = \frac{1 - 0}{2} = \tfrac12
$$

So $q = \left(\tfrac12, \tfrac12, \tfrac12, \tfrac12\right)$, which matches the original quaternion. ✓

For a check on the branch choice, take $k = 1$ on the same matrix: $q_1 = \tfrac12\sqrt{s_1} = \tfrac12$, then $q_0 = \frac{C_{23} - C_{32}}{4q_1} = \tfrac12$, $q_2 = \frac{C_{12} + C_{21}}{4q_1} = \tfrac12$, $q_3 = \frac{C_{13} + C_{31}}{4q_1} = \tfrac12$. The same quaternion results.