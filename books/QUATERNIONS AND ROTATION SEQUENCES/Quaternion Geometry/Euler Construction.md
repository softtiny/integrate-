
## 1. Setting: unit quaternions and rotations

A quaternion has a scalar part and a vector part:

$$q = s + \mathbf{v}, \qquad s \in \mathbb{R}, \quad \mathbf{v} \in \mathbb{R}^3$$

A rotation by angle $\theta$ about a unit axis $\mathbf{u}$ is represented by the unit quaternion

$$q = \cos\frac{\theta}{2} + \mathbf{u}\,\sin\frac{\theta}{2}, \qquad \|\mathbf{u}\| = 1$$

The half-angle is the key: $q$ and $-q$ give the same rotation.

## 2. Geometric construction

The geometric idea is that each rotation is described by a point (the axis direction $\mathbf{u}$ on the unit sphere) and an angle. Two rotations can then be combined by drawing one figure on the sphere, rather than by multiplying matrices.

For two rotations given by unit quaternions

$$q_1 = \cos a + \mathbf{u}\sin a, \qquad q_2 = \cos b + \mathbf{v}\sin b$$

the product (applying $q_1$ first, then $q_2$) is

$$q_2 q_1 = (s_2 s_1 - \mathbf{v}_2\cdot\mathbf{v}_1) + (s_2\mathbf{v}_1 + s_1\mathbf{v}_2 + \mathbf{v}_2\times\mathbf{v}_1)$$

Writing the product as $q = \cos c + \mathbf{w}\sin c$ with unit axis $\mathbf{w}$, the scalar part gives

$$\cos c = \cos a\cos b - \sin a\,\sin b\,(\mathbf{u}\cdot\mathbf{v})$$

The geometric content is that $c$, the half-angle of the composite rotation, is a side of a spherical triangle built from the axes $\mathbf{u}$ and $\mathbf{v}$.

## 3. The spherical triangle

Take the spherical law of cosines for a triangle with sides $a$, $b$, $c$ and angle $C$ between sides $a$ and $b$:

$$\cos c = \cos a\cos b + \sin a\,\sin b\,\cos C$$

Comparing with the quaternion formula gives

$$\cos C = -\,(\mathbf{u}\cdot\mathbf{v}) \quad\Longleftrightarrow\quad C = \pi - \angle(\mathbf{u},\mathbf{v})$$

So the picture is:

- The sides of the triangle are the **half-angles** $a$, $b$, $c$ of the rotations (not the full angles).
- The angle $C$ at the vertex where sides $a$ and $b$ meet is supplementary to the angle between the two rotation axes.
- The third side $c$ gives the composite rotation, and the axis $\mathbf{w}$ of the composite rotation is the direction of the third vertex's pole.

The sine rule also applies:

$$\frac{\sin A}{\sin a} = \frac{\sin B}{\sin b} = \frac{\sin C}{\sin c}$$

Here $A$ and $B$ are the angles opposite sides $a$ and $b$. This relates the geometry of the triangle to the sines of the half-angles.

- **Composition:** Multiplying two quaternions is equivalent to solving one spherical triangle.
- **Interpretation:** The triangle shows the rotation sequence visually. Each side is a half-rotation, and the vertices encode the axes.
- **Euler angles and rotation sequences:** Chains of rotations map to polygons on the sphere.


Set $a = b = \frac{\pi}{2}$ (two $180^\circ$ rotations about perpendicular axes, so $\mathbf{u}\cdot\mathbf{v} = 0$). Then

$$\cos c = \cos\tfrac{\pi}{2}\cos\tfrac{\pi}{2} - \sin\tfrac{\pi}{2}\sin\tfrac{\pi}{2}\cdot 0 = 0 \quad\Rightarrow\quad c = \tfrac{\pi}{2}$$

so the composite rotation is $\pi$, the expected result for two half-turns about perpendicular axes.
