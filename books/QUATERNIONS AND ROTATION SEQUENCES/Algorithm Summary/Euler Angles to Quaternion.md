
## 1. Euler Angles and Sequences

Euler angles describe a rotation as three successive rotations about coordinate axes. Each sequence is written as a string of axis labels, such as $3\text{-}2\text{-}1$ (yaw–pitch–roll, $z$–$y$–$x$) or $3\text{-}1\text{-}3$ (proper Euler, $z$–$x$–$z$). The angles are commonly named

$$
\phi = \text{roll}, \qquad \theta = \text{pitch}, \qquad \psi = \text{yaw}
$$

The sequence matters: different orderings produce different final orientations.

## 2. Elementary Quaternions

A rotation by angle $\alpha$ about a coordinate axis $\hat{e}$ has the unit quaternion

$$
q_{\hat{e}}(\alpha) = \cos\frac{\alpha}{2} + \sin\frac{\alpha}{2}\,\hat{e}
$$

For the three axes:

$$
q_x(\alpha) = \left(\cos\tfrac{\alpha}{2},\; \sin\tfrac{\alpha}{2},\; 0,\; 0\right), \qquad
q_y(\alpha) = \left(\cos\tfrac{\alpha}{2},\; 0,\; \sin\tfrac{\alpha}{2},\; 0\right), \qquad
q_z(\alpha) = \left(\cos\tfrac{\alpha}{2},\; 0,\; 0,\; \sin\tfrac{\alpha}{2}\right)
$$

## 3. Composition Order

For a sequence of rotations applied first about axis $A$ (angle $\alpha$), then $B$ (angle $\beta$), then $C$ (angle $\gamma$), the total quaternion is

$$
q = q_C(\gamma) \otimes q_B(\beta) \otimes q_A(\alpha)
$$

The later rotation sits on the left, following the composition rule from the rotation operator answer. 

## 4. Euler Angles to Quaternion: General Formula

For the $3\text{-}2\text{-}1$ sequence (yaw $\psi$ about $z$, then pitch $\theta$ about $y$, then roll $\phi$ about $x$), with the body-fixed reading, the product is

$$
q = q_z(\psi) \otimes q_y(\theta) \otimes q_x(\phi)
$$

Writing each half-angle as $c_i = \cos\frac{\cdot}{2}$ and $s_i = \sin\frac{\cdot}{2}$ for $\phi$, $\theta$, $\psi$, the components are

$$
q_0 = c_\phi c_\theta c_\psi + s_\phi s_\theta s_\psi
$$

$$
q_1 = s_\phi c_\theta c_\psi - c_\phi s_\theta s_\psi
$$

$$
q_2 = c_\phi s_\theta c_\psi + s_\phi c_\theta s_\psi
$$

$$
q_3 = c_\phi c_\theta s_\psi - s_\phi s_\theta c_\psi
$$

These follow by multiplying the three elementary quaternions in the order above and collecting terms.

## 5. Derivation of One Component

Let $a = q_z(\psi) \otimes q_y(\theta)$. Then

$$
a = \left(c_\theta c_\psi,\; -s_\theta s_\psi,\; s_\theta c_\psi,\; c_\theta s_\psi\right)
$$

Multiplying by $q_x(\phi) = (c_\phi, s_\phi, 0, 0)$ and taking the scalar part of the product:

$$
q_0 = a_0 c_\phi - a_1 s_\phi = c_\theta c_\psi c_\phi + s_\theta s_\psi s_\phi
$$

This matches the $q_0$ formula above. The other components follow the same way.

## 6. Other Sequences

The same method works for any sequence. For $3\text{-}1\text{-}3$ (proper Euler, angles $\alpha, \beta, \gamma$ about $z, x, z$):

$$
q = q_z(\alpha) \otimes q_x(\beta) \otimes q_z(\gamma)
$$

Each new sequence needs its own expansion, but the structure is identical: three elementary quaternions multiplied in order.

## 7. Algorithm Steps

1. Choose the sequence and confirm whether it is body-fixed (intrinsic) or space-fixed (extrinsic).
2. Compute the half-angles $\tfrac{\phi}{2}, \tfrac{\theta}{2}, \tfrac{\psi}{2}$ and their sines and cosines.
3. Build the three elementary quaternions.
4. Multiply them in the order determined by Section 3.
5. Normalize the result if the inputs introduced rounding error.
6. Optionally verify by converting back to a rotation matrix and comparing with the direct Euler matrix.

## 8. Worked Example

Take the $3\text{-}2\text{-}1$ sequence with $\psi = 90^\circ$, $\theta = 0$, $\phi = 90^\circ$.

Half-angles: $\tfrac{\psi}{2} = \tfrac{\phi}{2} = 45^\circ$, $\theta = 0$, so $c_\theta = 1$, $s_\theta = 0$.

Then $c_\phi = c_\psi = s_\phi = s_\psi = \tfrac{1}{\sqrt{2}}$.

$$
q_0 = c_\phi c_\psi = \tfrac{1}{2}, \qquad
q_1 = s_\phi c_\psi = \tfrac{1}{2}, \qquad
q_2 = 0, \qquad
q_3 = c_\phi s_\psi = \tfrac{1}{2}
$$

Check: $N(q) = \tfrac14 + \tfrac14 + \tfrac14 + \tfrac14 = 1$. ✓


---

Sanity check: with $\theta = 0$, this should equal the single rotation $q_z(90^\circ)\otimes q_x(90^\circ)$. The expression gives $\tfrac12(1 + i + k)$, which is consistent with the sequence being yaw about $z$ then roll about $x$.


- $\tfrac12(1 + i + k)$ for $q_z(90^\circ)\otimes q_x(90^\circ)$. The correct product is $\tfrac12(1 + i + j + k)$. The scalar part is $\tfrac12$ and the vector part is $\left(\tfrac12, \tfrac12, \tfrac12\right)$, because the cross product $k \times i = j$ contributes the $j$ term.