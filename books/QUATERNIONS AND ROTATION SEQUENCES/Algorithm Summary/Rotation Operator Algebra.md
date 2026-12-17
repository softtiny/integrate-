

## 1. Rotation Operators as an Algebra

For a unit quaternion $q$, define the operator

$$
\mathcal{R}_q(x) = q \otimes x \otimes q^*, \qquad x \in \mathbb{H}
$$

Restricted to pure quaternions $x = (0, \vec{x})$, this acts on $\mathbb{R}^3$. Three facts make these operators an algebra:

**Closure under composition:**

$$
\mathcal{R}_{q_2}\bigl(\mathcal{R}_{q_1}(x)\bigr) = (q_2 \otimes q_1) \otimes x \otimes (q_2 \otimes q_1)^* = \mathcal{R}_{q_2 \otimes q_1}(x)
$$

**Identity and inverse:**

$$
\mathcal{R}_{1}(x) = x, \qquad \mathcal{R}_q^{-1} = \mathcal{R}_{q^*}
$$

**Double cover:** $\mathcal{R}_q = \mathcal{R}_{-q}$, so the unit quaternions $S^3$ map onto the rotation group $SO(3)$ with kernel $\{\pm 1\}$. The product of two rotation operators is therefore always another rotation operator, which is what makes quaternions a convenient parametrization of $SO(3)$.

## 2. Sequences of Rotation Operators

A sequence of rotations $q_1, q_2, \ldots, q_n$ applied to a vector in that order is

$$
\mathcal{R}_{q_n} \circ \cdots \circ \mathcal{R}_{q_2} \circ \mathcal{R}_{q_1} = \mathcal{R}_{q_{\text{total}}}, \qquad q_{\text{total}} = q_n \otimes \cdots \otimes q_2 \otimes q_1
$$

The later rotation always multiplies on the left. The same product has a second reading when rotations are defined relative to the moving frame:

- **Space-fixed (extrinsic):** each new rotation is about a fixed reference axis, and it multiplies on the left, $q_{\text{total}} = q_{\text{new}} \otimes q_{\text{old}}$.
- **Body-fixed (intrinsic):** each new rotation is about an axis of the current body frame, and it multiplies on the right, $q_{\text{total}} = q_{\text{old}} \otimes q_{\text{new}}$.

Both readings describe the same overall motion when the sequences are written in the matching order. 

**Non-commutativity:** in general $\mathcal{R}_{q_1} \circ \mathcal{R}_{q_2} \neq \mathcal{R}_{q_2} \circ \mathcal{R}_{q_1}$. Two $90^\circ$ rotations about $x$ and $z$ give different results in each order, because $q_x \otimes q_z \neq q_z \otimes q_x$.

**Associativity:** grouping does not matter, so $(q_3 \otimes q_2) \otimes q_1 = q_3 \otimes (q_2 \otimes q_1)$. This is what allows a long sequence to be collapsed into one quaternion once and then applied to many vectors.

## 3. Rotation of Vector Sets

Stack $N$ vectors as the columns of a $3 \times N$ matrix

$$
\mathbf{V} = \begin{pmatrix} \vec{v}_1 & \vec{v}_2 & \cdots & \vec{v}_N \end{pmatrix}
$$

The rotated set is

$$
\mathbf{V}' = \mathbf{R}(q)\,\mathbf{V}
$$

where $\mathbf{R}(q)$ is the active $3 \times 3$ matrix. Each column is rotated independently.

**Quaternion form:** apply the sandwich product column by column,

$$
\vec{v}_k' \;\leftrightarrow\; q \otimes (0,\vec{v}_k) \otimes q^*
$$

This is correct but wasteful: two quaternion products per vector, about 32 multiplications each done naively. Building $\mathbf{R}(q)$ once (about 9 multiplications for the entries, plus a few for the products $q_iq_j$) and then multiplying costs $9$ multiplications per vector.

**Invariants:** rotation preserves lengths and inner products, so

$$
\mathbf{V}'^T \mathbf{V}' = \mathbf{V}^T \mathbf{V}
$$

This gives a useful check after a rotation: the Gram matrix must be unchanged.

**Batches of rotations:** if each vector set $\mathbf{V}_k$ has its own rotation $q_k$, the operation is a block-wise product rather than one matrix multiply. For a point cloud with a single rotation, use one $\mathbf{R}(q)$ and one matrix product.

## 4. Mixing Matrices and Quaternions

### 4.1 The 4×4 Representation

Define the left and right multiplication matrices, so that $L_q x = q \otimes x$ and $R_q x = x \otimes q$ for a 4-vector $x$. Then

$$
\mathbf{M}(q) = L_q\, R_{q^*}
$$

acts on the full quaternion $x$ as $\mathbf{M}(q)\,x = q \otimes x \otimes q^*$. Because a pure quaternion stays pure under the sandwich, the scalar row and column are preserved, and

$$
\mathbf{M}(q) = \begin{pmatrix} 1 & \mathbf{0}^T \\ \mathbf{0} & \mathbf{R}(q) \end{pmatrix}
$$

for a unit quaternion $q$. So the $3 \times 3$ rotation matrix is the lower-right block of the $4 \times 4$ operator:

$$
\mathbf{R}(q) = \begin{pmatrix} \mathbf{0} & \mathbf{I}_3 \end{pmatrix} \mathbf{M}(q) \begin{pmatrix} \mathbf{0} \\ \mathbf{I}_3 \end{pmatrix}
$$

### 4.2 Composition Carries Over

Since $\mathbf{M}(q_2 \otimes q_1) = \mathbf{M}(q_2)\,\mathbf{M}(q_1)$ follows directly from $(q_2 \otimes q_1)\, x\, (q_2 \otimes q_1)^* = q_2 \otimes (q_1 \otimes x \otimes q_1^*) \otimes q_2^*$, the $4\times4$ matrices multiply in the same order as the quaternions, and so do their $3\times3$ blocks:

$$
\mathbf{R}(q_2 \otimes q_1) = \mathbf{R}(q_2)\,\mathbf{R}(q_1)
$$

This is the active-matrix analogue of the quaternion sequence rule.

### 4.3 Mixing Matrix and Quaternion Steps

A sequence can contain both kinds of element, for example a matrix $\mathbf{R}_1$ from a sensor and a quaternion $q_2$ from an integrator. Because matrices and quaternions represent the same group, either one can be converted:

- Convert the matrix to a quaternion with the trace or Shepperd method, then multiply on the left (or right, depending on convention).
- Or convert the quaternion to a matrix and multiply the $3 \times 3$ matrices directly.

Use the quaternion product when the result must be renormalized or compressed, since products of matrices drift from orthogonality faster than unit quaternions drift from unit norm, and the quaternion needs only four numbers.

**Convention trap:** the passive direction cosine matrix multiplies in the reverse order. If $\mathbf{C}_1$ and $\mathbf{C}_2$ are passive matrices for successive rotations, the combined passive matrix is $\mathbf{C}_2 \mathbf{C}_1$ only when the rotations are space-fixed in the matching order. Verify the convention before mixing matrices from different sources.

## 5. Algorithm Steps

**Composing a sequence of quaternions:**
1. Normalize each $q_k$.
2. Multiply them in the order required by the convention: $q_{\text{total}} = q_n \otimes \cdots \otimes q_1$ for the space-fixed reading.
3. Normalize the product.

**Rotating a vector set:**
1. Build $\mathbf{R}(q_{\text{total}})$ once.
2. Compute $\mathbf{V}' = \mathbf{R}\,\mathbf{V}$.
3. Check $\mathbf{V}'^T\mathbf{V}' = \mathbf{V}^T\mathbf{V}$.

**Mixing matrices and quaternions:**
1. Convert each matrix to a quaternion with Shepperd's method.
2. Multiply all elements in the agreed order.
3. Normalize, and convert back to a matrix only when the output requires it.

## 6. Worked Example

**Vector set.** Use $q = \frac{1}{\sqrt{2}}(1, 0, 0, 1)$, a $90^\circ$ rotation about $z$, with $\mathbf{R}(q) = \begin{pmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix}$. Rotate the set $\mathbf{V} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ 0 & 0 \end{pmatrix}$, whose columns are $\hat{x}$ and $\hat{y}$:

$$
\mathbf{V}' = \mathbf{R}\,\mathbf{V} = \begin{pmatrix} 0 & -1 \\ 1 & 0 \\ 0 & 0 \end{pmatrix}
$$

So $\hat{x} \mapsto \hat{y}$ and $\hat{y} \mapsto -\hat{x}$. Check: $\mathbf{V}'^T\mathbf{V}' = \mathbf{I}_2 = \mathbf{V}^T\mathbf{V}$. ✓

**Mixing a matrix and a quaternion.** Let $\mathbf{R}_1 = \begin{pmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix}$ (the $90^\circ$ rotation about $z$ above), applied first, and then the quaternion $q_x = \frac{1}{\sqrt{2}}(1, 1, 0, 0)$, a $90^\circ$ rotation about $x$, applied second.

Its matrix is $\mathbf{R}(q_x) = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 0 & -1 \\ 0 & 1 & 0 \end{pmatrix}$.

Matrix route, with the later rotation on the left:

$$
\mathbf{R}(q_x)\,\mathbf{R}_1 = \begin{pmatrix} 0 & -1 & 0 \\ 0 & 0 & -1 \\ 1 & 0 & 0 \end{pmatrix}
$$

Quaternion route, with the later rotation on the left:

$$
q_{\text{total}} = q_x \otimes q_z = \tfrac12(1 + i)(1 + k) = \tfrac12(1, 1, -1, 1)
$$

Converting this back gives $q_0 = \tfrac12$, $q_1 = \tfrac12$, $q_2 = -\tfrac12$, $q_3 = \tfrac12$. Its matrix, from the rotation operator formulas, is

$$
\mathbf{R}(q_{\text{total}}) = \begin{pmatrix} 0 & -1 & 0 \\ 0 & 0 & -1 \\ 1 & 0 & 0 \end{pmatrix}
$$

This matches the matrix route. ✓
