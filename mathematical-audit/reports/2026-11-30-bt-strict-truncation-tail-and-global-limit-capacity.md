# 2026-11-30 — Exact strict-tail truncation variation and global limit capacity

Reviewed main: `b6933b772f41b45918f7e25ed1afbbb1fd892272`. Integrated file: `docs/sections/bedford-taylor-products-and-local-capacity--local-energy-moments/index.html`, blob `e619f7aa95f80ce11aa676193b054db3180e59d4`. Direct conditional review of lines 180–542, with 177–179 transition only. Previously recorded selected intervals 13–176, 705–818 and 823–870 remain unchanged. Earlier review of 7.11.19's optimized capacity modulus is not claimed again. Historical first-visit status is unreconciled.

## POME-BT-TRUNCATION-STRICT-TAIL-TV-001

Severity low; status verified conditional deduction, not a printed error. Lemma 7.11.19 (source foundations-of-pluripotential-theory:2F603F4B, tag 546063653198, lines 385–423; equation 7.11.20, source 0E2CD2DD, tag B1ADA2B95634, lines 390–392) gives an upper bound for the total variation of the change under truncation. Its hypotheses are a bounded nonpositive E_0(B) potential with zero boundary values and finite total Monge–Ampère mass. We obtain an equality at every finite level, including levels carrying mass.

Write \(\mu=(dd^c\varphi)^n\), \(\mu_T=(dd^c\max(\varphi,-T))^n\), \(T>0\). Then
\[
\mu_T-\mu=-\mathbf1_{\{\varphi<-T\}}\mu+\rho_T,\qquad
\rho_T\ge0,\quad \rho_T\text{ carried by }\{\varphi=-T\},\quad
\rho_T(B)=\mu(\{\varphi<-T\}).
\]
Here “carried by” is measure theoretic, not a claim about topological support. In particular
\[
\|\mu_T-\mu\|_{\rm TV}=2\mu(\{\varphi<-T\}),\qquad
e_p(\varphi)-e_p(\varphi_T)=
\int_{\{\varphi<-T\}}\bigl((-\varphi)^p-T^p\bigr)\,d\mu
\]
for every real \(p>0\).

Proof. Ordinary locality gives \(\mu_T=0\) on the open strict sublevel \(\{\varphi<-T\}\), and maximum locality (7.3.10, tag 0453AAB39932, decreasing-continuity-and-symmetry section, blob 96a9e39e85fab5774ebdac0c6d9d006338a4e42c, lines 279–283) gives equality with \(\mu\) on \(\{\varphi>-T\}\). To control the level itself, for each positive integer k use the deeper cutoff at \(T+1/k\). By the same maximum locality its measure dominates \(\mathbf1_{\{\varphi\ge-T\}}\mu\), a fixed positive measure. These cutoffs converge uniformly to \(\varphi_T\), hence locally in capacity, with uniform local boundedness. Theorem 7.5.8 (tag 42828E3BDDFA, quasi-continuity-and-convergence-in-capacity section, blob 464778b7ca6f1a456e36b24ecb4a0c93ab6948d3, lines 172–176) gives weak convergence of their Monge–Ampère measures. Testing with nonnegative compactly supported continuous functions preserves the fixed domination in the limit. Consequently the difference on the level is positive. Equal finite total masses by 7.11.18 (source 7C182C45, tag E1A777307E3D, lines 355–381) imply the mass identity for \(\rho_T\). The two terms of the signed difference are mutually singular and are its Jordan parts, proving the exact TV formula in the convention of lines 333–339. The energy identity follows by integrating separately on the strict superlevel and its complement, using the common level value and mass redistribution. This requires no vanishing of original level mass.

In particular, for every \(p>0\),
\[
 T^p\|\mu_T-\mu\|_{\rm TV}\le2\int_{\{\varphi<-T\}}(-\varphi)^p\,d\mu.
\]
For any family with uniformly integrable p-energy tails (not merely uniformly bounded energy), this yields uniform little-o of \(T^{-p}\). For a single bounded potential the formula is zero above its oscillation. These statements do not presume that truncations of unbounded functions have equal total mass.

Proposed optional addition after 7.11.19: replace the coarse TV estimate by the exact strict-tail identity and then recover the printed bound. Theorem 7.11.24 uses the weaker uniform bound; its proof is unaffected. No production change.

## POME-BT-LIMIT-GLOBAL-ENERGY-TAIL-001

Severity low; status verified conditional deduction, not a printed error. Proposition 7.11.22 (source foundations-of-pluripotential-theory:871210E1, tag 1036F9F7DDDA, lines 427–482; equation 7.11.23 source 358EFB0C, tag 52F9E68B74CF, lines 439–441) supplies a global strict-sublevel estimate for each E_0 potential, but a weaker local estimate for its L1_loc limit. In fact the same global estimate passes to the limit with unchanged constant.

Suppose \(\varphi_j\in\mathcal E_0(B)\) converge in \(L^1_{\rm loc}(B)\) to the psh representative \(u\), and \(\sup_j e_p(\varphi_j)=E_p<\infty\), \(p\ge1\). Then for every \(T>0\),
\[
\operatorname{Cap}_B^*(\{u<-T\})=\operatorname{Cap}_B(\{u<-T\})
\le 2^{n+p}(n+1)!\, E_p\,T^{-(n+p)}.
\]
Proof. The strict sublevel \(O=\{u<-T\}\) is open by upper semicontinuity. For any compact \(K\subset O\), \(u\) is strictly below \(-T\) on an open neighborhood of K; upper semicontinuity and compactness provide a strictly negative margin. Hartogs' lemma (5.10.4, as already used at lines 209, 293, 513) gives \(\varphi_j<-T\) throughout K for sufficiently large j. Thus 7.11.22(1), lines 431–434 and 453–459, gives \(\operatorname{Cap}_B(K)\le C_{n,p}E_p T^{-(n+p)}\).

For each capacity competitor \(0\le h\le1\), its locally finite positive Bedford–Taylor measure is Radon, so its mass on O is the supremum of its masses on compact subsets of O (also for infinite mass). All these masses have the same preceding bound. Taking the supremum over competitors proves the global estimate directly from definition 7.4.2 (tag E9E7C75396D2, weighted-estimates-and-monge-ampere-capacity section, blob 801a6ce8d25a6db19202cbc295937a135a9a208e, lines 86–92). Outer capacity equals capacity on open sets by monotonicity and using O itself in the infimum. No interchange of an uncontrolled varying measure with a limit and no global boundary convergence is required.

This also gives the global bound \(\operatorname{Cap}_B^*(\{u=-\infty\})=0\). In Step 3 of 7.11.24 (source 3CB9FBEE, tag D25577E2BC26, lines 521–533) the local tail term \(C_{K,2}E_2^{2/(n+2)}T^{-2}\) may consequently be replaced by \(2^{n+2}(n+1)!E_2T^{-(n+2)}\), independent of K. The original proof works without this sharpening; no error claimed. The local moment bound in the original proof of 7.11.22(2) has independent value and should be retained if this strengthening is added.

## Other direct checks and boundaries

- 7.11.9 (source AC0105B3, tag 504F4EDE59EF, lines 185–248): the sequence tail envelope, countable exceptional union and Hilbert-space convex combination argument are coherent; finite fixed measure and uniform boundedness are essential in the written proof. No general net dominated-convergence inference is made.
- 7.11.11 (source E72115FA, tag 78EB0192D174, lines 252–325): truncation L1 convergence, square-moment tails, cube averages, subsequence extraction and positive-part argument correctly separate fixed and moving measures. In particular the signed convergence at 313 does not by itself prove absolute convergence; lines 316–322 supply the missing distinct argument.
- 7.11.18 telescoping compactly supported difference and cutoff calculation at 361–380 preserve mass without subtracting infinite integrals.
- 7.11.24 (486–542): fixed truncation before capacity-continuity passage, compactly supported tests and possible mass escape correctly give at most m for the limiting measure. No assertion of equality at fixed level is inferred from the approximation argument.
- Selected premise statements 7.3.10, 7.4.2, 7.5.8 checked; their upstream proofs and Hartogs' lemma not recertified. The related 22.1.94/96 algebraic statements and prior reports were read for rotation selection, not counted as new results; no excluded global generation/regularization proof reopened. All designated Demailly approximation, dedicated Bergman/L2/OT/multiscale/positivity-loss notes remain deferred-by-user.
- Actual TOC comparison: 747 numbered section coordinates, 747 matrix rows, no missing/extra/duplicate coordinates. No whole section or complete dependency-chain certificate, no new confirmed errors or demonstrated proof gaps. No tests/build/CI or publication; no source/body/registry/tag changes.
