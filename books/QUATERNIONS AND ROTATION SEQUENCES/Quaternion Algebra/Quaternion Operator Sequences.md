
**Single operator.** For a unit quaternion q, the operator is L_q(v) = qvq*. It acts on pure quaternions as a rotation, as shown in the previous section.

**Sequence of two operators.** Apply L_{q₁} first, then L_{q₂}:

L_{q₂}(L_{q₁}(v)) = q₂(q₁vq₁*)q₂* = (q₂q₁) v (q₂q₁)* = L_{q₂q₁}(v)

Two things follow:
- The composite is a single operator, L_{q₂q₁}. Composition of operators corresponds to multiplication of quaternions.
- The order is reversed. The quaternion acting second, q₂, appears on the left of the product.

**Sequence of n operators.** For operators applied in order q₁, q₂, …, qₙ:

L_{qₙ} ∘ ⋯ ∘ L_{q₁} = L_{Q}, where Q = qₙ⋯q₂q₁

By induction, this holds for any length. The composite quaternion Q is still a unit quaternion, since N(Q) = ∏N(qᵢ) = 1, so it defines a rotation.

**Why the order matters.** Because quaternion multiplication is not commutative, q₁q₂ and q₂q₁ generally give different rotations. Operator sequences are therefore sensitive to order in the same way that rotation sequences like Euler angles are.

**Sign and cover.** Each operator L_q equals L_{−q}, since (−q)v(−q)* = qvq*. So a sequence of operators determines its composite Q only up to sign. This is why the composite is a rotation but the quaternion representing it is determined only up to ±.

**Example.** Take two 90° rotations, q₁ = (1 + k)/√2 about the z-axis and q₂ = (1 + i)/√2 about the x-axis. Then Q = q₂q₁ = (1 + i)(1 + k)/2 = (1 + i + k + ik)/2 = (1 + i − j + k)/2. Applying the composite to v = i gives a vector that you can check by computing Q i Q*, or by applying L_{q₁} first and then L_{q₂} to i.
