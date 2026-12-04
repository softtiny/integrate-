

## 1. Definition of a Quaternion

$$
q = q_0 + q_1 i + q_2 j + q_3 k, \qquad q_0, q_1, q_2, q_3 \in \mathbb{R}
$$

Equivalently, as a scalar and a vector:

$$
q = (q_0, \vec{q}), \qquad \vec{q} = q_1 i + q_2 j + q_3 k
$$

## 2. Basis Rules (Hamilton's Relations)

$$
i^2 = j^2 = k^2 = -1
$$

$$
ij = k, \quad jk = i, \quad ki = j
$$

$$
ji = -k, \quad kj = -i, \quad ik = -j
$$

$$
ijk = -1
$$

Because $ij = -ji$, the product is **not commutative**.

## 3. The Quaternion Product: Expanded Form

Let $p = p_0 + p_1 i + p_2 j + p_3 k$ and $q = q_0 + q_1 i + q_2 j + q_3 k$. Multiply term by term using the basis rules and collect:

$$
p \otimes q =
\begin{aligned}
&(p_0 q_0 - p_1 q_1 - p_2 q_2 - p_3 q_3) \\
+\; &(p_0 q_1 + p_1 q_0 + p_2 q_3 - p_3 q_2)\, i \\
+\; &(p_0 q_2 - p_1 q_3 + p_2 q_0 + p_3 q_1)\, j \\
+\; &(p_0 q_3 + p_1 q_2 - p_2 q_1 + p_3 q_0)\, k
\end{aligned}
$$

## 4. Compact Scalar-Vector Form

With $p = (p_0, \vec{p})$ and $q = (q_0, \vec{q})$:

$$
p \otimes q = \left( p_0 q_0 - \vec{p} \cdot \vec{q},\;\; p_0 \vec{q} + q_0 \vec{p} + \vec{p} \times \vec{q} \right)
$$

Here $\vec{p} \cdot \vec{q}$ is the dot product and $\vec{p} \times \vec{q}$ is the cross product. The cross-product term is what makes the product non-commutative, since $\vec{p} \times \vec{q} = -\,\vec{q} \times \vec{p}$.

## 5. Matrix Form

The product can be written as a matrix acting on a column vector:

$$
p \otimes q =
\begin{pmatrix}
p_0 & -p_1 & -p_2 & -p_3 \\
p_1 & p_0 & -p_3 & p_2 \\
p_2 & p_3 & p_0 & -p_1 \\
p_3 & -p_2 & p_1 & p_0
\end{pmatrix}
\begin{pmatrix} q_0 \\ q_1 \\ q_2 \\ q_3 \end{pmatrix}
$$

Swapping the roles of $p$ and $q$ gives a different matrix, which is the algebraic reason $p \otimes q \neq q \otimes p$ in general.

## 6. Key Properties

**Associativity:**
$$
(p \otimes q) \otimes r = p \otimes (q \otimes r)
$$

**Conjugate:**
$$
q^* = q_0 - q_1 i - q_2 j - q_3 k, \qquad (p \otimes q)^* = q^* \otimes p^*
$$

**Norm:**
$$
N(q) = q \otimes q^* = q_0^2 + q_1^2 + q_2^2 + q_3^2, \qquad \|q\| = \sqrt{N(q)}
$$

**Multiplicative norm (the key property for rotations):**
$$
N(p \otimes q) = N(p)\, N(q)
$$

**Inverse:**
$$
q^{-1} = \frac{q^*}{N(q)}
$$

For unit quaternions ($N(q) = 1$), $q^{-1} = q^*$.

## 7. Why the Product Matters for Rotations

A unit quaternion $q = \left(\cos\frac{\theta}{2},\; \sin\frac{\theta}{2}\,\hat{u}\right)$ represents a rotation by angle $\theta$ about the unit axis $\hat{u}$. A vector $\vec{v}$ is rotated by embedding it as the pure quaternion $v = (0, \vec{v})$ and computing:

$$
v' = q \otimes v \otimes q^*
$$

Composing two rotations $q_1$ then $q_2$ is a single product, with the **later rotation on the left**:

$$
q_{\text{total}} = q_2 \otimes q_1
$$

This is why rotation order matters, and why the product is the core operation of any quaternion-based rotation algorithm.

## 8. Algorithm Steps for Computing the Product

1. Read the components $(p_0, p_1, p_2, p_3)$ and $(q_0, q_1, q_2, q_3)$.
2. Compute the scalar part: $r_0 = p_0 q_0 - p_1 q_1 - p_2 q_2 - p_3 q_3$.
3. Compute the vector part using the four-component formulas in Section 3 (or the cross-product form in Section 4).
4. Optionally normalize: $\hat{r} = r / \|r\|$ if both inputs are unit quaternions, the result stays unit, so this is a check rather than a required step.
5. For rotation sequences, apply the product in the correct order, usually $q_n \otimes \cdots \otimes q_1$.

## 9. Worked Example

Let $p = 1 + 2i + 0j + 1k$ and $q = 2 - 1i + 1j + 0k$.

$$
r_0 = (1)(2) - (2)(-1) - (0)(1) - (1)(0) = 4
$$

$$
r_1 = (1)(-1) + (2)(2) + (0)(0) - (1)(1) = 2
$$

$$
r_2 = (1)(1) - (2)(0) + (0)(2) + (1)(-1) = 0
$$

$$
r_3 = (1)(0) + (2)(1) - (0)(-1) + (1)(2) = 4
$$

So $p \otimes q = 4 + 2i + 0j + 4k$. Check the norms: $N(p) = 6$, $N(q) = 6$, $N(r) = 36 = 6 \times 6$. ✓
