

## 1. Basic definition

Let $q_0, q_1, \dots, q_n$ be unit quaternions representing successive orientations. The **transition operator** from one orientation to the next is the quaternion that carries the first into the second. There are two common conventions:

```math
\text{Right (body-frame) transition:}\qquad q_k = q_{k-1}\, t_k \quad\Longrightarrow\quad t_k = q_{k-1}^{-1} q_k
```

```math
\text{Left (fixed-frame) transition:}\qquad q_k = t_k\, q_{k-1} \quad\Longrightarrow\quad t_k = q_k\, q_{k-1}^{-1}
```

For unit quaternions, $q^{-1} = q^*$ (the conjugate), so these can be written without inverses:

```math
t_k = q_{k-1}^{*}\, q_k
```

## 2. Composition

Applying the transitions in sequence recovers the final orientation:

```math
q_n = q_0\, t_1 t_2 \cdots t_n
```

Or, for the fixed-frame convention:

```math
q_n = t_n t_{n-1}\cdots t_1\, q_0
```

So a full rotation sequence is a product of transition operators, and the quaternion factorization problem from the previous section appears directly: a given $q$ is the product of transitions, and the question is which transitions are allowed.

## 3. Transition operators with prescribed axes

If each transition is a half-angle rotation about a prescribed unit axis $\mathbf{a}_k$:

```math
t_k = c_k + s_k\,\mathbf{a}_k, \qquad c_k = \cos\theta_k,\quad s_k = \sin\theta_k
```

then the rotation sequence becomes

```math
q = t_1 t_2 \cdots t_n
```

and the unknowns are the angles $\theta_k$. For two transitions, this reduces to the criterion derived earlier, with $p = t_1$ and $r = t_2$.

## 4. Two-step special case

Given $q$ and a known first step $p$, the remaining transition is determined uniquely:

```math
r = p^{-1} q = p^{*} q
```

This is the simplest "transition operator" problem: once the first rotation is fixed, the second is forced.

## 5. Action on vectors

A transition acts on a vector $\mathbf{x}$ (as a pure quaternion) through the sandwich product:

```math
\mathbf{x}' = t\, \mathbf{x}\, t^{*}
```

Because $\mathbf{x}'$ is pure and $|\mathbf{x}'| = |\mathbf{x}|$, this is a rotation by angle $2\theta$ about $\mathbf{a}$ when $t = \cos\theta + \sin\theta\,\mathbf{a}$. The half-angle parameterization is why the transition angle $\theta_k$ corresponds to a full rotation of $2\theta_k$.

