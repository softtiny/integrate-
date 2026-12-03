
## 1. Quaternion as a point on a sphere

Write a quaternion as

$$q = s + x\,\mathbf{i} + y\,\mathbf{j} + z\,\mathbf{k} = s + \mathbf{v}, \qquad \mathbf{v} = (x, y, z)$$

Its norm is

$$\|q\|^2 = s^2 + x^2 + y^2 + z^2$$

A **unit quaternion** ($\|q\| = 1$) is a point on the 3-sphere $S^3 \subset \mathbb{R}^4$. Unit quaternions are the objects that represent rotations.

## 2. Reading the rotation off the quaternion

Every unit quaternion can be written as

$$q = \cos\frac{\theta}{2} + \mathbf{u}\,\sin\frac{\theta}{2}, \qquad \|\mathbf{u}\| = 1$$

From a given $q = s + \mathbf{v}$, the geometry is recovered by

$$\theta = 2\arccos s, \qquad \mathbf{u} = \frac{\mathbf{v}}{\|\mathbf{v}\|}, \qquad \tan\frac{\theta}{2} = \frac{\|\mathbf{v}\|}{s}$$

Key points:

- The **axis** is the direction of the vector part.
- The **angle** is twice the arccosine of the scalar part.
- The **double cover**: $q$ and $-q$ give the same rotation, since $\theta \mapsto \theta + 2\pi$ flips the sign of $q$. So rotations correspond to antipodal pairs $\{q, -q\}$ on $S^3$.

## 3. Action on vectors

For a vector $\mathbf{p}$ written as the pure quaternion $p = \mathbf{p} = (0, \mathbf{p})$, the rotation is

$$p' = q\,p\,q^{-1}$$

For unit $q$, $q^{-1} = q^*$, where $q^* = s - \mathbf{v}$ is the conjugate. The geometric picture is that the vector part of $q p q^*$ is the vector $\mathbf{p}$ rotated by $\theta$ about $\mathbf{u}$.

The equivalent $3\times 3$ rotation matrix is

$$R(q) = \begin{pmatrix}
1-2(y^2+z^2) & 2(xy - sz) & 2(xz + sy) \\
2(xy + sz) & 1-2(x^2+z^2) & 2(yz - sx) \\
2(xz - sy) & 2(yz + sx) & 1-2(x^2+y^2)
\end{pmatrix}$$

## 4. Geometric meaning of the product

Composition of rotations corresponds to multiplication on $S^3$. If $q_1 = s_1 + \mathbf{v}_1$ and $q_2 = s_2 + \mathbf{v}_2$, then

$$q_2 q_1 = (s_2 s_1 - \mathbf{v}_2 \cdot \mathbf{v}_1) + \left(s_2\mathbf{v}_1 + s_1\mathbf{v}_2 + \mathbf{v}_2 \times \mathbf{v}_1\right)$$

The scalar part gives the rotation angle of the composite:

$$\cos\frac{\theta_3}{2} = \cos\frac{\theta_1}{2}\cos\frac{\theta_2}{2} - \sin\frac{\theta_1}{2}\sin\frac{\theta_2}{2}\,(\mathbf{u}_1\cdot\mathbf{u}_2)$$

This is the spherical law of cosines in disguise, which connects to the spherical triangle construction from the previous answer. The **cross product** term is what makes the product non-commutative: it encodes the orientation of the two axes.

## 5. Geometric analysis of a rotation sequence

For Euler-type sequences, for example a rotation about $\mathbf{e}_3$, then $\mathbf{e}_1$, then $\mathbf{e}_3$, the total quaternion is

$$q = q_3\,q_2\,q_1, \qquad q_k = \cos\frac{\theta_k}{2} + \mathbf{e}_k\,\sin\frac{\theta_k}{2}$$

Geometrically:

- Each factor is a point on $S^3$ representing one step.
- The composite $q$ is a single point on $S^3$, so the whole sequence reduces to one rotation.
- Recovering Euler angles means inverting this map, which is where the sphere geometry (and the spherical triangle) is used.

## 6. Quick check

Take $q_1 = \cos\frac{\pi}{4} + \mathbf{i}\sin\frac{\pi}{4}$ and $q_2 = \cos\frac{\pi}{4} + \mathbf{j}\sin\frac{\pi}{4}$. Then

$$q_2 q_1 = \tfrac{1}{2} + \tfrac{1}{2}\mathbf{i} + \tfrac{1}{2}\mathbf{j} + \tfrac{1}{2}\mathbf{k}$$



----
 For $q_1 = \frac{1+\mathbf{i}}{\sqrt{2}}$ and $q_2 = \frac{1+\mathbf{j}}{\sqrt{2}}$, the product is

$$q_2 q_1 = \tfrac{1}{2}\left(1 + \mathbf{i} + \mathbf{j} + \mathbf{j}\mathbf{i}\right) = \tfrac{1}{2} + \tfrac{1}{2}\mathbf{i} + \tfrac{1}{2}\mathbf{j} - \tfrac{1}{2}\mathbf{k}$$

since $\mathbf{j}\mathbf{i} = -\mathbf{k}$. The $\mathbf{k}$ coefficient is negative, so the axis is $\frac{1}{\sqrt{3}}(1,1,-1)$.

Since $\cos\frac{\theta}{2} = \frac{1}{2}$, we get $\theta = \frac{2\pi}{3}$, and the axis is $\frac{1}{\sqrt{3}}(1,1,-1)$. Two quarter-turns about perpendicular axes combine to a $120^\circ$ rotation about the body diagonal, which is a standard result.