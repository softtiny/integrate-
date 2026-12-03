

## 1. The tracking problem

A body has an attitude quaternion $q(t)$ that rotates the body frame into the reference frame. A desired attitude $q_d(t)$ is given, and the goal is to make the body follow it. The question is how far the body is from the target at each instant.

## 2. Error quaternion

The attitude error is the rotation that takes the current attitude to the desired one:

$$q_e = q_d^{*} \otimes q$$

Here $q_d^{*} = s_d - \mathbf{v}_d$ is the conjugate, and $\otimes$ denotes quaternion multiplication. If $q_e = (1, \mathbf{0})$, the tracking is perfect. Writing

$$q_e = \cos\frac{\theta_e}{2} + \mathbf{u}_e \sin\frac{\theta_e}{2}$$

the scalar part $\cos\frac{\theta_e}{2}$ measures how close the attitudes are, and $\theta_e$ is the angle the body must rotate through to match the target.

## 3. Kinematics

If the body's angular velocity is $\boldsymbol{\omega} = (\omega_1, \omega_2, \omega_3)$ in body axes, the quaternion evolves as

$$\dot{q} = \frac{1}{2}\, q \otimes \boldsymbol{\omega}, \qquad \boldsymbol{\omega} \text{ treated as the pure quaternion } (0, \boldsymbol{\omega})$$

The error then evolves by

$$\dot{q}_e = \frac{1}{2}\, q_e \otimes \boldsymbol{\omega}_e, \qquad \boldsymbol{\omega}_e = \boldsymbol{\omega} - R(q_e)^{\mathsf{T}}\boldsymbol{\omega}_d$$

where $R(q_e)$ is the rotation matrix of $q_e$ and $\boldsymbol{\omega}_d$ is the desired angular velocity.

## 4. A simple control law

A common choice is a proportional-derivative law on the error's vector part $\mathbf{v}_e$:

$$\boldsymbol{\tau} = -k_p\, \mathbf{v}_e - k_d\, \boldsymbol{\omega}_e$$

With $k_p, k_d > 0$, the error decays toward $q_e = \pm(1, \mathbf{0})$. The sign ambiguity is the double cover from before: $q_e$ and $-q_e$ represent the same attitude, so the controller often uses the sign that makes $s_e \geq 0$.

## 5. Stability

A Lyapunov candidate is

$$V = 2\left(1 - |s_e|\right) + \mathbf{v}_e^{\mathsf{T}}\mathbf{v}_e \ \text{(or a similar form)}$$

Along trajectories, $\dot{V} \le 0$ with equality only at $q_e = \pm(1,\mathbf{0})$, so the error converges to zero.

