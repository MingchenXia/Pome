# Non-pluripolar normalization and attenuation preserving the exact pole set

Date: 2026-11-30. Reviewed main: `b6933b772f41b45918f7e25ed1afbbb1fd892272`. Audit only; no production change.

## POME-QPSH-NONPLURIPOLAR-NORMALIZATION-SERIES-001

Severity low; status **verified conditional deduction / independent proof replacement**, not a false theorem.

Integrated path `docs/sections/plurisubharmonic-functions--quasi-plurisubharmonic-functions/index.html`, blob `8891129803a9c17d6a779d0944614e111b414a52`; Remark 5.17.4, source 26574542, permanent 0CEC6D75820C, lines 34–43. Proposition 5.17.3 (050755D1 / EC4B3805B84D, lines 25–33) and its actual internal premise 10.3.1 (BDC823C6 / 2984F6438B4B, entry blob c2b66872f9ffd009a54e50c2f6a49b22d02e19f7) supply normalized compactness. The connected compact convention of §1.1 applies; for disconnected manifolds the nonpluripolar normalization must be imposed on every component separately.

For a fixed smooth closed real background θ on a connected compact X with nonempty PSH(X,θ), and any nonpluripolar subset K (closedness is not necessary for this bound), there is a finite C_K such that every θ-psh v satisfies
```
sup_X v - C_K ≤ sup_K v ≤ sup_X v.
```
Indeed otherwise choose v_j with sup_X v_j=0 and sup_K v_j≤−2^j. Compactness of this normalized family implies a uniform L¹ norm bound M. The decreasing partial sums U_N=Σ_{j=1}^N 2^(−j)v_j satisfy θ+dd^c U_N≥0: this follows by adding the positive currents θ+dd^c v_j only if θ is positive, which need not hold. Instead fix one normalized θ-psh v_0 and use the convex combinations W_N=Σ_{j≤N}2^(−j)v_j+2^(−N)v_0. Alternatively U_N has dd^c U_N≥−C h for a fixed Hermitian h and C with θ≤Ch, independently of N. The latter observation and the uniform L¹ bound imply the pointwise decreasing limit U is quasi-psh locally (add a fixed sufficiently large quadratic on each relatively compact coordinate ball; apply 5.14.2, 17642020 / 01C3654494E2). U is finite almost everywhere and θ+dd^c U≥0 by distributional convergence, since Σ2^(−j)=1. At every point of K, U_N≤−N, so U=−∞ there. This contradicts nonpluripolarity. No approximation/regularization theorem is used.

Thus a≤sup_K v≤b implies a≤sup_X v≤b+C_K, proving relative compactness from 5.17.3. The one-sided implication in the printed remark also follows. Keep historical GZ05 attribution; the cited Corollary 4.3 is no longer needed as a proof input for this assertion.

Relative compactness cannot be changed to compactness for general compact nonpluripolar K. On P¹ let θ be normalized Fubini–Study, p=0 in the affine coordinate z, K={0}∪{|z−2|≤1/4}. Choose v=−δ|z|²/(1+|z|²) with δ>0 sufficiently small that θ+dd^c v≥0. Let w=log(|z|²/(1+|z|²)), so θ+dd^c w=[0]. Set v_j=(1−1/j)v+w/j for j≥2, and normalize by subtracting sup_K v_j. At 0 each v_j is −∞, and on the closed disc v_j converges uniformly to v. Hence sup_K v_j tends to c=max_disc v<0. The normalized sequence converges in L¹ to v−c, whose supremum on K is −c>0, despite every normalized term having supremum zero there. This is a counterexample to a stronger statement, not to the printed one.

Corollary 5.17.5 (DE6F6670 / B5E91AB35965, lines 48–79) has a simpler nontriviality step that requires neither a subnet nor sequential cofinality. For any decreasing net of upper semicontinuous functions on a nonempty compact K, sup_K inf_i v_i = inf_i sup_K v_i. For any real a strictly below the right side, the nonempty closed sets {v_i≥a}∩K have the finite intersection property by directedness. Their intersection is nonempty by compactness, establishing the reverse inequality; the other inequality is automatic. The argument also covers a right side of −∞. Apply with K=X and the printed lower bound, then 5.14.2 after local correction gives L¹ convergence on the connected compact manifold. This is a direct simplification, not a new defect. Supremum continuity in the earlier proof remains valid on its connected domain.

## POME-EXACT-POLE-SET-SUBLOG-ATTENUATION-001

Severity low; status **verified conditional deduction**, extending 18.13.1 and 18.13.4 beyond countable prescribed sets, not a printed error.

Integrated path `docs/sections/multiplier-ideal-envelopes-and-goodness--a-topology-on-ordinary-singularity-types--countable-poles-and-all-obstacles/index.html`, blob `c43a70e953f433b61a2cda67e02c2c57a0448427`; Theorem 18.13.1 (B30A34DC / 6529F0A74D79, lines 13–99), Proposition 18.13.4 (D2CE9F8B / AB19DE43A7F6, lines 101–129), final scope lines 130–131.

Let h be any smooth positive Hermitian form on connected compact X. Let ψ≤−1 be a global quasi-psh potential, not identically −∞, with dd^c ψ≥−C h for C≥1. Write P={ψ=−∞}. No assumption of countability, closure or analyticity of P. For 0<β<β'<1 and small δ>0 set
```
u=−δ (log(e−ψ))^β,    w=−δ (log(e−ψ))^β'.
```
Define these values as −∞ at P. Both exact pole sets are P. On s≤−1 the profiles q_σ(s)=−δ(log(e−s))^σ are increasing convex: q'_σ=δ σ(log(e−s))^(σ−1)/(e−s)>0, and q''_σ=δ σ[(log(e−s))^(σ−1)+(1−σ)(log(e−s))^(σ−2)]/(e−s)^2>0. The derivative is bounded by δ times a constant independent of s. Choose δ so that both slopes are ≤1/(4C). Each profile is the supremum of its supporting affine lines on this half-line; each line has positive slope a≤1/(4C), so dd^c(aψ+b)≥−h/4. The supremum equals the displayed composition, including at poles, and is upper semicontinuous (the profile is continuous in the extended sense). Local upper-envelope closure after a common smooth local quadratic correction, or the exact smooth-background envelope closure of §5.40, gives dd^c u,dd^c w≥−h/4. For the exact h bound with nonclosed h, use a local constant positive form majorizing h by an arbitrarily small error on sufficiently small balls, apply the local envelope theorem and then let the error tend to zero; distributional positivity is local. Equivalently use the envelope closure directly on background h/4. No singularity regularization is involved.

For each fixed t>0 and σ∈{β,β'}, exp(tδ(log(e+x))^σ)≤C_t(1+x) on x≥1, because σ<1. Since −ψ∈L¹, exp(−tu) and exp(−tw) are integrable for every t. This uses only L¹, not Skoda integrability, strong openness or multiplier-ideal approximation. All multiplier ideals are trivial by local boundedness of holomorphic germs.

As in (18.13.3), L=log(e−ψ)≥1 and sup_{L≥1}(b L^β−L^β') is finite for every b≥1. Therefore w≤bu+δ M_b; equivalently tw≼u for 0<t≤1. This is valid at common poles too. It supplies the stretching competitor w−δ M_b in the class of 16.28.61 (1025E1CB / 7EF949B941B4, entry blob f5292c54e140c685d273cd15485565483ffdaa04), hence u∈E_env(X,h,0). For a continuous F, Q=P_h(F) lies between min F and max F and is h-psh by the bounded-obstacle envelope premise of 18.13.4. For 0<t<1, A_t=(1−t)Q+tw−t||F||∞ is h-psh, ≤F and ≼u, and converges to Q wherever w is finite. The ordinary envelope is therefore Q almost everywhere and hence everywhere by canonical representative uniqueness; the ideal envelope contains Q itself (all ideals trivial). Thus
```
P_{h,F}[u] = P_{h,F}[u]_I = P_h(F)
```
for every continuous F, with the same argument for w if one chooses a third profile exponent β''∈(β',1) and a common small δ. This strengthens 18.13.1/4 to any exact pole set of a global quasi-psh function. It does not assert that an arbitrary locally pluripolar set is globally complete pluripolar, or answer the final general zero-envelope question. A dense countable prescribed set need not itself be a G_delta; an exact pole set is G_delta by upper semicontinuity. The original countable construction only promises containment, correctly.

Dependencies reviewed at statement/interface level: §5.14.2 and normalized compactness 10.3.1, descent 10.3.9 (95D7A1E2 / 4C3B45D704A9, entry blob 8ae53d9a79fab14e9a286a5dceffa6bffbedeae7), local balayage 5.14.21 (1F7D0D7B / 3EDBDD31B3F1), §5.40.4 (B32B7383 / 65C9C3635D58), §18.4.1 (4F9BDFEC / F1F202AEE8FD), §16.28.61. No transitive certification. Ordinary type conventions and historical citations preserved. The references to local smooth quadratic correction and upper envelope closure are elementary psh tools; excluded Demailly approximation and dedicated proof programme remain deferred-by-user.

## Coverage

Whole direct repeat of §5.17 mathematical lines 7–122 (prior 2026-11-25 whole record retained), §18.13 lines 7–131 (prior 2026-11-24 whole record retained), and §12.25 lines 7–256 (prior 2026-11-30 whole record retained; no new finding there). §25.3 historical prose lines 6–16 reread, not a proof-chain review. No historical first-visit or complete project certification. Two new findings, no false theorem or newly demonstrated gap. No tests, build, CI, website, source body or permanent-tag edits.
