

## 1. Frame Basis Vectors

A right-handed orthonormal frame is specified by three unit vectors, expressed in the reference coordinates:

$$
\hat{e}_1' = \begin{pmatrix} a_1 \\ a_2 \\ a_3 \end{pmatrix}, \qquad
\hat{e}_2' = \begin{pmatrix} b_1 \\ b_2 \\ b_3 \end{pmatrix}, \qquad
\hat{e}_3' = \begin{pmatrix} c_1 \\ c_2 \\ c_3 \end{pmatrix}
$$

These must satisfy

$$
\hat{e}_i' \cdot \hat{e}_j' = \delta_{ij}, \qquad \hat{e}_1' \times \hat{e}_2' = \hat{e}_3'
$$

The second condition ensures the frame is right-handed, so the resulting matrix has determinant $+1$.

## 2. Two Matrices from the Same Frame

Stacking the basis vectors gives two matrices that are transposes of each other.

**Active form (columns):**

$$
\mathbf{R} = \begin{pmatrix} \hat{e}_1' & \hat{e}_2' & \hat{e}_3' \end{pmatrix}
= \begin{pmatrix}
a_1 & b_1 & c_1 \\
a_2 & b_2 & c_2 \\
a_3 & b_3 & c_3
\end{pmatrix}
$$

Here $\mathbf{R}\,\vec{v}_{\text{body}} = \vec{v}_{\text{ref}}$, which maps body coordinates to reference coordinates.

**Passive form (rows, direction cosine matrix):**

$$
\mathbf{C} = \begin{pmatrix} \hat{e}_1'^{\,T} \\ \hat{e}_2'^{\,T} \\ \hat{e}_3'^{\,T} \end{pmatrix}
= \mathbf{R}^T, \qquad C_{ij} = \hat{e}_i' \cdot \hat{e}_j
$$

This is the same $C_{ij}$ definition used in the direction cosines answer. The two forms differ only by transposition.

## 3. Orthonormality Check

Because $\mathbf{R}$ is orthogonal:

$$
\mathbf{R}^T \mathbf{R} = \mathbf{I}, \qquad \det \mathbf{R} = +1
$$

Before using the matrix, verify these numerically. A failed check usually means the input basis vectors were not unit length, not orthogonal, or left-handed.

## 4. Building an Orthonormal Frame from Non-Orthonormal Input

Start with two directions $\vec{u}$ and $\vec{w}$ that are not perpendicular or not unit length, use Gram–Schmidt:

$$
\hat{e}_1' = \frac{\vec{u}}{\|\vec{u}\|}
$$

$$
\vec{t} = \vec{w} - (\vec{w} \cdot \hat{e}_1')\,\hat{e}_1', \qquad \hat{e}_2' = \frac{\vec{t}}{\|\vec{t}\|}
$$

$$
\hat{e}_3' = \hat{e}_1' \times \hat{e}_2'
$$

The cross product gives the third axis automatically and guarantees right-handedness.

## 5. Connection to the Quaternion Rotation Operator

For a unit quaternion $q$, the columns of $\mathbf{R}(q)$ are the images of the reference basis vectors:

$$
\mathbf{R}(q)\,\hat{x} = \hat{e}_1', \qquad \mathbf{R}(q)\,\hat{y} = \hat{e}_2', \qquad \mathbf{R}(q)\,\hat{z} = \hat{e}_3'
$$

Have a rotated frame, can recover a quaternion by first building $\mathbf{R}$ from its basis vectors and then applying the matrix-to-quaternion conversion from the direction cosines answer, using the appropriate transpose for convention.

## 6. Algorithm Steps

1. Obtain the three basis vectors in reference coordinates.
2. Normalize each one, or apply Gram–Schmidt if they are not orthogonal.
3. Compute $\hat{e}_3' = \hat{e}_1' \times \hat{e}_2'$ if it was not given, or check it if it was.
4. Form the active matrix $\mathbf{R}$ by placing the vectors as columns, or the passive matrix $\mathbf{C}$ by placing them as rows.
5. Verify $\mathbf{R}^T\mathbf{R} = \mathbf{I}$ and $\det \mathbf{R} = +1$.
6. If a quaternion is needed, convert the matrix using the trace-based formulas.

## 7. Worked Example

Let the frame be obtained by rotating the reference axes $90^\circ$ counterclockwise about $z$:

$$
\hat{e}_1' = \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix}, \qquad
\hat{e}_2' = \begin{pmatrix} -1 \\ 0 \\ 0 \end{pmatrix}, \qquad
\hat{e}_3' = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}
$$

Check the handedness: $\hat{e}_1' \times \hat{e}_2' = (0,0,1)^T = \hat{e}_3'$. ✓

The active matrix is

$$
\mathbf{R} = \begin{pmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix}
$$

and the passive matrix is

$$
\mathbf{C} = \mathbf{R}^T = \begin{pmatrix} 0 & 1 & 0 \\ -1 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix}
$$

Check: $C_{12} = \hat{e}_1' \cdot \hat{e}_2 = 1$ and $C_{21} = \hat{e}_2' \cdot \hat{e}_1 = -1$, as expected.

This matches the quaternion $q = \frac{1}{\sqrt{2}}(1 + k)$ for the same $90^\circ$ rotation about $z$, since $\mathbf{R}(q)$ from the rotation operator answer gives the same matrix.
