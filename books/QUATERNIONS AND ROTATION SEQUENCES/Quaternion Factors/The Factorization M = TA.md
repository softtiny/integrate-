

## 1. Setup

Let $M$ and $A$ be $3\times 3$ rotation matrices, so $M, A \in SO(3)$:

```math
M = T A, \qquad M, A, T \in SO(3)
```

Here $A$ is the given (specified) rotation, $M$ is the target rotation, and $T$ is the unknown factor.

## 2. Solving for $T$ when $A$ is specified

Since $A$ is orthogonal, its inverse is its transpose, so the factor is determined uniquely:

```math
T = M A^{-1} = M A^{\mathsf{T}}
```

Because $M$ and $A$ are both in $SO(3)$, $T$ is automatically in $SO(3)$. So the factorization always exists. The real content is in the structure of $T$: its axis, its angle, and whether it can be decomposed further.

## 3. The axis of $T$

Suppose we want $T$ to be a rotation about a unit axis $\mathbf{t}$, so $T\mathbf{t} = \mathbf{t}$. Substituting $T = MA^{\mathsf{T}}$:

```math
M A^{\mathsf{T}} \mathbf{t} = \mathbf{t}
\quad\Longleftrightarrow\quad
A^{\mathsf{T}} \mathbf{t} = M^{\mathsf{T}} \mathbf{t}
\quad\Longleftrightarrow\quad
(M - A)^{\mathsf{T}} \mathbf{t} = \mathbf{0}
```

So the axis of $T$ is a null vector of $(M-A)^{\mathsf{T}}$. Because $T$ is a rotation, such a vector always exists. When $M \neq A$, it is unique up to sign and scale, and $M - A$ has rank 2. This gives a direct way to find the axis.

## 4. The angle of $T$

For a rotation $T$ with unit axis $\mathbf{t}$ and angle $\varphi$, two standard identities hold:

```math
\operatorname{tr} T = 1 + 2\cos\varphi
```

```math
T - T^{\mathsf{T}} = 2\sin\varphi\,[\mathbf{t}]_\times,
\qquad
\sin\varphi\,\mathbf{t} = \tfrac{1}{2}\,\operatorname{vee}\!\left(T - T^{\mathsf{T}}\right)
```

Here $[\mathbf{t}]_\times$ is the skew-symmetric matrix of $\mathbf{t}$, and $\operatorname{vee}$ extracts the vector from a skew-symmetric matrix. Together these determine $\varphi$ with the correct sign, relative to the chosen axis.

## 5. Rotation axes orthogonal

The subtitle "Rotation Axes Orthogonal" most likely means that the rotations being composed use mutually perpendicular axes. For example, if $T$ is required to be a rotation about an axis $\mathbf{t}$ that must also be perpendicular to a prescribed axis $\mathbf{n}$, then the extra condition is:

```math
\mathbf{t}\cdot\mathbf{n} = 0
```

Combined with the null-vector condition from Section 3, this is an overdetermined system in general. It is solvable only when $\mathbf{n}$ lies in the appropriate subspace, which gives a compatibility criterion on $M$ and $A$. If instead $T$ is written as a product of two rotations about orthogonal axes, $T = R_{\mathbf{u}}(\alpha)\,R_{\mathbf{v}}(\beta)$ with $\mathbf{u}\cdot\mathbf{v}=0$, then the angles $\alpha, \beta$ can be found by matching $T$ entries, which yields the usual Euler-type formulas. This is the link to Kuipers' rotation sequences.

## 6. A slight generalization

The generalization probably relaxes one of the assumptions:

- **$A$ not fixed in advance:** Given only $M$ and a constraint on $T$ (such as a prescribed axis), $A = T^{\mathsf{T}} M$ is determined instead, and the same axis analysis applies with the roles of $T$ and $A$ swapped.
- **Improper orthogonal matrices:** If $M, A \in O(3)$ with $\det = -1$ allowed, then $T = MA^{\mathsf{T}}$ can have $\det = -1$, and factor out a reflection $-I$ first: $M = (-I)(-M)A$, reducing back to the proper case.
- **Quaternion form:** In quaternion language, $m = t\,a$ gives $t = m\,a^{*}$ for unit quaternions, which is the same problem as Section 2. The axis of $t$ is the vector part of $t$ after normalization.

