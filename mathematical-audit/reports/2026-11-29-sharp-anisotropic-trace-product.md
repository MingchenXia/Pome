# Sharp anisotropic trace-product estimate and variational review

Baseline main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Audit scope: nonexcluded mathematics only. Finding POME-MA-TRACE-PRODUCT-ANISOTROPIC-CONSTANT-001 (low; verified finite-dimensional deduction, conditional current-level extension; not a false printed theorem).

## Source anchors and assumptions

- docs/sections/relative-energy-and-perron-segments--variational-monge-ampere-equations/index.html, blob d86dcef056e4e8d03a5974027ed7cc226d35eefc: Lemma 17.5.33 (source label 39331132, permanent tag EB970BD6E881), lines 635–715; (17.5.34) tag 0511A794D8D0; (17.5.35) tag B73555CD9C1D; (17.5.36) tag 93DD9AEE16DC. Downstream Theorem 17.5.37 tag F3340D970A43, lines 720–769.
- Keep the section's compact Kähler setting, smooth strictly positive real (n−1,n−1)-form tau, nu=omega wedge tau, closed chartwise Lebesgue-null A, and positive closed (1,1)-current S with locally bounded potentials off A and <S^n>=m nu for m>=0. No extra assumption that S is smooth or that tau is closed is needed for the estimate.

## Exact pointwise constant

In an omega-unitary frame let H be the positive Hermitian matrix of sigma relative to omega. There is a unique positive definite Hermitian matrix B of trace one characterized by
\[
(\sigma\wedge\tau)/(\omega\wedge\tau)=\operatorname{tr}(BH).
\]
Indeed the left is a real-linear functional on Hermitian matrices, strictly positive on every nonzero semipositive matrix by strict positivity of tau, and its value on I is one. The trace pairing identifies that functional with B; changing frame conjugates B, so its spectrum is intrinsic. Define
\[
k(x)=\frac{(\operatorname{tr}\sqrt{B(x)})^2}{n}.
\]
This is smooth, lies in (1/n,1] for n>1, and equals 1 for n=1. The upper bound follows from Cauchy–Schwarz on the eigenvalues of sqrt B; the lower bound follows from positivity and tr B=1. Equality at the upper bound occurs exactly for B=I/n.

The second ratio in line 655 is tr(H^{-1})/n. Hilbert–Schmidt Cauchy–Schwarz with X=H^{1/2}B^{1/2}, Y=H^{-1/2} gives
\[
(\operatorname{tr}\sqrt B)^2=|\operatorname{tr}(X^*Y)|^2
\leq \operatorname{tr}(BH)\operatorname{tr}(H^{-1}).
\]
Equality is equivalent to X being a positive real multiple of Y, i.e. H=c B^{-1/2}, c>0. Thus (17.5.35) strengthens to the sharp density inequality
\[
(\sigma\wedge\tau)(\sigma^{n-1}\wedge\omega)\geq k(x)\sigma^n\nu.
\]
Here products are products of densities against a common smooth volume form, just as in the printed equation. For semipositive sigma pass from H+sI to H as s decreases to zero; no inverse is needed in the resulting polynomial inequality. The constant is pointwise optimal, even for prescribed positive determinant (adjust c). No larger universal constant over all strictly positive tau exists when n>1: B=diag(1-(n-1)e,e,...,e), e>0 tending to zero, gives k tending to 1/n.

## Extension to the printed current setting

Reuse exactly the local bounded-potential convergence and density lower bound in lines 665–688 of the printed proof; these are elementary local convolution and Bedford–Taylor inputs, not Demailly analytic-singularity approximation. We do not reprove or certify those dependencies here. On each of the finite partition balls, with notation of lines 690–708, the improved pointwise bound gives
\[
\int\chi_l\sqrt{k F_{l,\varepsilon}g_l}\,\eta_l^n
\leq \sqrt{a_{l,\varepsilon}b_{l,\varepsilon}}.
\]
The printed lower bound on F_{l,epsilon} and continuity of k show that the liminf of the left is at least sqrt(m) times the integral of chi_l sqrt(k) against nu (also valid for m=0). Summing, applying Cauchy–Schwarz to the finite sum, and taking the printed local weak limits yields, for every smooth nonnegative chi compactly supported outside A,
\[
(\int_X\chi S\wedge\tau)(\int_X\chi\langle S^{n-1}\rangle\wedge\omega)
\geq m(\int_X\chi\sqrt{k}\,d\nu)^2.
\]
Use the cutoffs of line 714 with 0<=chi<=1 and the nullness of A for nu. The full integrals on the left dominate the cutoff integrals; no claim about convergence of their possible masses on A is needed. This proves
\[
\boxed{(\int_X S\wedge\tau)(\int_X\langle S^{n-1}\rangle\wedge\omega)
\geq \frac{m}{n}(\int_X \operatorname{tr}\sqrt B\,d\nu)^2.}
\]
This strictly strengthens the printed bound for every fixed strictly positive tau in dimension n>1 and m>0. In the isotropic case tau=f omega^{n-1} the factor k=1, giving an n-fold improvement. Sharpness in the constant-coefficient subclass is realized on a flat complex torus: take constant omega, constant tau inducing B and H=c B^{-1/2}. The top density ratio m is constant, A is empty, and both pointwise and integrated Cauchy–Schwarz are equalities. This does not assert optimality among all currents for an arbitrary prescribed nonconstant tau.

Affected dependent: in 17.5.37 normalize nu(X)=1 as printed. Its line 753 can use m_epsilon*(integral sqrt(k) dnu)^2. The same argument gives the sharper individual pairing bound
\[
\int_X\theta\wedge\tau\geq \frac{\operatorname{vol}(\alpha)}{C_0}
(\int_X\sqrt{k}\,d\nu)^2.
\]
Here C_0 is exactly the printed constant of line 729. There is no uniform improvement of 1/n by this pointwise argument for arbitrary strictly positive tau; no new uniform bigness threshold is asserted. Proposed correction: optional strengthening of the lemma and its proof, not an erratum. Preserve permanent tags and attribution.

## Other direct review

Read physical lines 216–882 of the same integrated section. Prior audit matrix already records selected visits to 180–397 and 406–519; these are repeat context, not first visits. Newly extended direct review includes 520–882. Checked the explicit capacity constant at delta=1 (lines 519–522), positive Hahn–Banach extension in 17.5.28 (finite majorant, signs and boundedness), the Kähler trace/primitive harmonic argument conditionally on its named dependencies, the null-set cutoff and lower-density passage in 17.5.33, the uniform cohomological bound of 17.5.37, the contact identity and mixed-mass normalization in 17.5.38–41. The disconnected example after 17.5.41 is compatible with its explicit connectedness assumption. No new printed error or demonstrated proof gap. No transitive dependency certificate. Regularization-dependent inputs to contact and mixed-mass statements are recorded as dependencies only, not reopened. The earlier part of the variational section is not freshly audited in this run.

Whole historical exposition §25.7, docs/sections/history--envelopes-and-singularity-types/index.html, blob 6cb8b6917ce876185fec0d7ee78f6545cc6141b2, section tag 3F57C7AFD15C, lines 6–9: checked distinction between pointwise and singularity-type order, rooftop nonemptiness, positive-mass restriction, and ordinary versus multiplier-ideal models; retain attributions. Historical exposition is not a proof certificate.

Coverage matrix: 747 unique section coordinates in existing matrix; chapter 17's 18 and chapter 25's 11 coordinates compared with current chapter index pages. Historic first-visit status remains unreconciled; this is one selected mathematical section and one whole historical exposition. All excluded Demailly approximation/regularization and dedicated Bergman/L2/OT/multiscale/positivity-loss programmes remain deferred-by-user, not resolved or certified. No builds, tests, CI, publication, production source or registry modifications.
