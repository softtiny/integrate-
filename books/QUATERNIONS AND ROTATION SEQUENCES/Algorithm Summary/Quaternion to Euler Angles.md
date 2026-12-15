
## 1. Setup and Sequence Choice

The extraction formulas depend on the sequence. Uses the $3\text{-}2\text{-}1$ sequence (yaw $\psi$ about $z$, pitch $\theta$ about $y$, roll $\phi$ about $x$):

$$
q = q_z(\psi) \otimes q_y(\theta) \otimes q_x(\phi)
$$

Its components were derived there as

$$
q_0 = c_\phi c_\theta c_\psi + s_\phi s_\theta s_\psi, \qquad
q_1 = s_\phi c_\theta c_\psi - c_\phi s_\theta s_\psi
$$

$$
q_2 = c_\phi s_\theta c_\psi + s_\phi c_\theta s_\psi, \qquad
q_3 = c_\phi c_\theta s_\psi - s_\phi s_\theta c_\psi
$$

with $c_\alpha = \cos\frac{\alpha}{2}$ and $s_\alpha = \sin\frac{\alpha}{2}$.

## 2. Direction Cosine Matrix Route

The cleanest method goes through the direction cosine matrix. with $C_{ij}$ entries of $\mathbf{C}(q)$, the $3\text{-}2\text{-}1$ sequence gives the Euler-angle relations

$$
C_{13} = -\sin\theta
$$

$$
C_{23} = \sin\phi\cos\theta, \qquad C_{33} = \cos\phi\cos\theta
$$

$$
C_{12} = \cos\theta\sin\psi, \qquad C_{11} = \cos\theta\cos\psi
$$

The extraction formulas are therefore

$$
\theta = -\arcsin C_{13}
$$

$$
\phi = \operatorname{atan2}(C_{23},\, C_{33})
$$

$$
\psi = \operatorname{atan2}(C_{12},\, C_{11})
$$

**Convention check:** these formulas assume the passive (DCM) matrix $\mathbf{C}$ with $C_{ij} = \hat{e}_i' \cdot \hat{e}_j$. If use the active matrix $\mathbf{R} = \mathbf{C}^T$, the indices transpose, so $C_{13}$ becomes $R_{31}$ and so on.

## 3. Substituting the Quaternion Directly

Using $\mathbf{C}(q)$ the entries in terms of $q$ are

$$
C_{13} = 2(q_1q_3 - q_0q_2), \qquad C_{23} = 2(q_2q_3 + q_0q_1), \qquad C_{33} = 1 - 2(q_1^2 + q_2^2)
$$

$$
C_{12} = 2(q_1q_2 + q_0q_3), \qquad C_{11} = 1 - 2(q_2^2 + q_3^2)
$$

So the quaternion version of the extraction is

$$
\theta = -\arcsin\bigl(2(q_1q_3 - q_0q_2)\bigr)
$$

$$
\phi = \operatorname{atan2}\bigl(2(q_2q_3 + q_0q_1),\; 1 - 2(q_1^2 + q_2^2)\bigr)
$$

$$
\psi = \operatorname{atan2}\bigl(2(q_1q_2 + q_0q_3),\; 1 - 2(q_2^2 + q_3^2)\bigr)
$$

This avoids computing the matrix explicitly.

## 4. Gimbal Lock

The formula for $\phi$ and $\psi$ becomes undefined when $\cos\theta = 0$, that is, $\theta = \pm 90^\circ$. There $C_{11} = C_{12} = C_{23} = C_{33} = 0$, and only $\phi \pm \psi$ is determined. Set $\phi = 0$ (or $\psi = 0$) by convention and solve for the other angle from the remaining entries. In quaternion terms, the singularity appears where $q_1q_3 - q_0q_2 = \pm\tfrac12$.

Near the singularity, $\arcsin$ is also ill-conditioned. A common guard is to clamp the argument to $[-1, 1]$ and test whether $|C_{13}|$ is close to $1$.

## 5. Stable Quaternion Extraction

To avoid the $\arcsin$ precision loss, use $\theta = \operatorname{atan2}(-C_{13},\, \sqrt{C_{11}^2 + C_{12}^2})$, which is valid everywhere except the singularity. Written in quaternion components, the same expression is

$$
\theta = \operatorname{atan2}\!\bigl(-2(q_1q_3 - q_0q_2),\; \sqrt{C_{11}^2 + C_{12}^2}\bigr)
$$

## 6. Algorithm Steps

1. Normalize $q$.
2. Compute the needed entries $C_{11}, C_{12}, C_{13}, C_{23}, C_{33}$ from the quaternion.
3. Compute $\theta$ using the stable $\operatorname{atan2}$ form.
4. If $|\cos\theta| > \varepsilon$, compute $\phi = \operatorname{atan2}(C_{23}, C_{33})$ and $\psi = \operatorname{atan2}(C_{12}, C_{11})$.
5. If $|\cos\theta| \le \varepsilon$ (gimbal lock), set $\phi = 0$ and compute $\psi$ from the remaining entries, such as $\psi = \operatorname{atan2}(-C_{21}, C_{22})$ for $\theta = +90^\circ$ in this sequence.
6. Verify by rebuilding the quaternion from the angles and comparing with the original, allowing for the $q \leftrightarrow -q$ ambiguity.

## 7. Worked Example

Take $\psi = 90^\circ$, $\theta = 0$, $\phi = 90^\circ$ , which gives $q = \tfrac12(1, 1, 1, 1)$ (the corrected product is $\tfrac12(1 + i + j + k)$; it matches this case).

Compute the entries using $q_0 = q_1 = q_2 = q_3 = \tfrac12$:

$$
C_{13} = 2\left(\tfrac14 - \tfrac14\right) = 0, \qquad C_{23} = 2\left(\tfrac14 + \tfrac14\right) = 1, \qquad C_{33} = 1 - 2\left(\tfrac14 + \tfrac14\right) = 0
$$

$$
C_{12} = 2\left(\tfrac14 + \tfrac14\right) = 1, \qquad C_{11} = 1 - 2\left(\tfrac14 + \tfrac14\right) = 0
$$

Extraction:

$$
\theta = -\arcsin 0 = 0, \qquad \phi = \operatorname{atan2}(1, 0) = 90^\circ, \qquad \psi = \operatorname{atan2}(1, 0) = 90^\circ
$$

This matches the original angles. ✓
