# Toric reference stability through degenerations and sharp normalized-density control

Date: 2026-11-30. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Audit parent: 1c09091a72713ce72ccb8cfd47af5d9e78753fcb.

## Direct scope

Read all mathematical paragraphs of §11.43, physical lines 7–319, in
`docs/sections/normalization-and-weak-adjoint-measures--convex-body-criteria-for-varying-references/index.html` (blob 22591682db1e501e5359d120ed21606e25c5aba0). This extends the earlier selected review of Lemma 11.43.2; the 2026-11-18 simplex-solvability equivalence POME-TORIC-MODEL-SIMPLEX-SOLVABILITY-IFF-001 is not a new finding. Checked the mass formula, closed-background scalar identity, normalization, Hausdorff estimates, corner integral, directional nonanalyticity proof, distinct-type example, and rank/intersection calculation of the two blowups. The claims about solving equations remain conditional on the stated internal and external existence/uniqueness inputs, not transitive proof certificates.

Read §25.11, lines 5–9, `docs/sections/history--perspectives-and-reading/index.html` (blob 4e1c35a552f6e81de780b961239d9882fb45a526; tag BCAE26692B2F), as historical exposition only. No attribution removal proposed.

Premise interfaces checked: §11.42.1, source tag to be located by permanent tag 1DCF668EBCCF, physical lines 10–42 of `docs/sections/normalization-and-weak-adjoint-measures--the-mass-determined-by-the-functional/index.html` (blob 9766d5ddf698ae153a6ba635ab9933d471356d67), expressly invokes classical prescribed-singularity uniqueness (historical notes §25.6), an external proof input not certified here; its existence chain via 10.31.56 and bounded mass via 19.9.12 is not reopened. §5.24.7, permanent tag F3A890BB2575, lines 120–129 of `docs/sections/plurisubharmonic-functions-and-singularities--maxima-and-the-maximum-principle/index.html` (blob af8c44279c1e18f00174d613473b1d175beaa44a): upper-limit extension across a locally pluripolar set under the local upper bound. The projective potentials here use a closed smooth background, so locally adding a potential reduces directly to the psh case. No excluded approximation, weighted L2, extension or Bergman programme reopened.

## POME-TORIC-REFERENCE-HAUSDORFF-LP-DEGENERATION-001

Severity low; verified conditional deduction, not a printed error. Anchors: Lemma 11.43.2 (source 124461E4, permanent 832F0D3BF7D6), lines 30–63; Lemma 11.43.3 (source 01453428, permanent 59D09F5BD0FB), lines 71–111; Theorem 11.43.6 (source CD5F37A4, permanent 93F19A4F37D3), lines 117–157, especially 150–156. Proposed optional strengthening of the theorem and its examples 11.43.13, 11.43.17.

Let K,Q be any nonempty compact convex subsets of the standard simplex Sigma, including lower-dimensional limits. Define L, ell, h_K, g_K as in lines 13–25. The bounds h_K <= g_K <= h_K+log(n+1), g_K<=L, and the local extension proof still apply. On the logarithmic torus the functions are finite convex, bounded above by the chart FS potential, so their quasi-psh extensions Phi_K=g_K-L exist uniquely by the stated removable-set premise. On the fixed X (projective space or the fixed point blowup), write x for the pulled-back log coordinate vector on pi^{-1}(T). For any smooth finite positive volume form mu and 1<=p<infty, let C_p=|| |x| ||_{L^p(mu)}. This number is finite: locally every coordinate logarithm is a difference of logarithms of section norms plus smooth terms. On the point blowup the coordinate hyperplanes through the center meet transversally; in a blowup chart these local defining functions are products of a radial coordinate and at most one chart coordinate, with other factors units. Polar integration of |log r|^p against r dr is finite. Away from the blowup the same calculation applies directly. The complement of the torus has zero smooth volume.

Let d=d_H(K,Q) and omega_ell(d)=sup{|ell(a)-ell(b)|: a,b in Sigma, |a-b|<=d}. Matching each maximizer with a point in the other body gives the pointwise estimate

    |Phi_K-Phi_Q| <= d |x| + omega_ell(d).

Thus, with V=mu(X),

    ||pi^*Phi_K - pi^*Phi_Q||_p <= C_p d + V^(1/p) omega_ell(d).

There is also a uniform L^p bound for all nonempty K: h_K(x)>=min(0,x_1,...,x_n)>=-|x|, and L(x)<=log(n+1)+|x|. Hence 0>=Phi_K>=-2|x|-log(n+1) on the torus. For r,s>=0 this gives

    ||r pi^*Phi_K - s pi^*Phi_Q||_p
    <= r(C_p d + V^(1/p) omega_ell(d))
       + |r-s|(2C_p+V^(1/p)log(n+1)).

In particular the conclusion holds for arbitrary Hausdorff-convergent nets, not just sequences, even with degenerate limiting bodies, without a common translated simplex. No dominated convergence for nets is needed. Local uniform convergence on pi^{-1}(T) follows from the same pointwise bound. For small d, omega_ell(d)=O_n(d(1+|log d|)): for f(t)=t log t on [0,1], the difference at arguments at distance h<=1 is bounded by h(2+|log h|), by integrating |1+log t| on an interval of length h. Each of the n barycentric coordinate changes is at most d, and the zeroth coordinate change at most sqrt(n)d. The order cannot be improved uniformly through arbitrary degenerations: compare K={0} and Q=e Sigma, e>0 small, at x=0. The maximum entropy over Q occurs at p_i=e/n, so g_Q(0)= -e log(e/n)-(1-e)log(1-e), whereas g_K(0)=0; d=e. On each bounded x-box, |g_Q(x)-g_Q(0)|<=e|x|, so the same lower order holds in every finite L^p for positive smooth mu by restricting to a fixed box. If both bodies must have nonempty interior, use e Sigma and 2e Sigma instead, subtracting the two entropy values; their Hausdorff distance is e and the same order follows.

For a full-dimensional limiting P the common-simplex hypothesis of 11.43.6 is automatic eventually, rather than necessary as a separate tail assumption. Choose a closed ball B(c,R) in P. Uniform support-function difference <=d implies B(c,R-d) subset P_j: for every unit u, h_{P_j}(u)>=h_P(u)-d>=c.u+R-d, and use separation. For d<R/2 all the bodies in the tail contain B(c,R/2), which contains one fixed small translated delta Sigma, 0<delta<1. Therefore the entire scalar stability theorem applies on that tail (and each earlier full-dimensional member separately has a translated simplex). The same argument is valid for nets. At a lower-dimensional limiting body, do not claim solvability: the mass formula extends by the subgradient argument in lines 104–110, because the subgradient image lies in K of zero n-volume, so the non-pluripolar mass vanishes. If positive-volume bodies tend to a lower-dimensional K and r_j->r>0, their volumes tend to zero: they lie in a shrinking tubular neighborhood of K in a bounded ball, whose Lebesgue volume tends to zero by fixed-measure continuity from above. Consequently B_j(F)->-infty for each fixed bounded F and, more precisely, B_j(F)+log Z_F=log m_j uniformly in F (the left side is exactly constant). There is no finite limiting scalar functional in this case.

This addition gives quantitative stability of *reference potentials*, not convergence of solutions. The existing simplex criterion from 2026-11-18 is not recounted.

## POME-TORIC-REFERENCE-SHARP-GIBBS-OSCILLATION-001

Severity low; verified conditional deduction, sharp elementary probability bound. Anchor: 11.43.6, lines 130–156, equation 11.43.8 (source 5116E684, permanent 08069BF2F396); also 11.42.1 lines 24–26 and 39–41. Proposed replacement for the coarse normalized-density estimate, leaving the theorem and supporting-set identification intact.

For any bounded real F,G on a finite positive measured space, let nu_F=e^F mu/Z_F, nu_G=e^G mu/Z_G. Set H=G-F, D=ess sup H-ess inf H, a=e^{ess inf H}, b=e^{ess sup H}, W=e^H, m=E_{nu_F} W. The density ratio is W/m. With the full total variation norm (integral absolute difference, not half), the chord majorant of the convex function |w-m| on [a,b] gives

    ||nu_G-nu_F||_TV
      = E|W-m|/m
      <= 2(b-m)(m-a)/(m(b-a))
      <= 2(sqrt(b)-sqrt(a))/(sqrt(b)+sqrt(a))
      = 2 tanh(D/4).

The second maximum is at m=sqrt(ab): expand (b-m)(m-a)/m=a+b-m-ab/m and minimize m+ab/m by AM-GM. If a=b the two probabilities coincide. Equality for a<b is attained when W takes only a,b with probability of b equal to (sqrt(ab)-a)/(b-a). On a compact positive-dimensional complex manifold with smooth positive mu this binary distribution can be approximated by continuous H with the same bounds: choose a Borel set of the required mu-normalized mass using nonatomicity, take disjoint compact subsets of it and its complement with total omitted mass tending to zero by regularity, and use a continuous separator. Taking F=0, dominated convergence in probability for bounded W (or the direct omitted-mass bound) gives the sharp constant as a supremum even for continuous tests. In particular for eta=||G-F||_infty,

    ||nu_G-nu_F||_TV <= 2 tanh(eta/2) <= eta.

Unlike the printed e^{2 eta}-1 estimate, this bound is invariant under adding constants to either test, bounded by 2, and has the exact optimal dependence on oscillation. It applies to every pair of supporting measures whenever the closed-background identification in 11.42.1 holds. No assertion is made about nonclosed adjoint measures.

## Status and coverage accounting

Two new deductions, no newly confirmed printed theorem errors or demonstrated proof gaps. A whole direct conditional check of §11.43, with prior selected overlap retained; whole historical §25.11; selected dependency interfaces only. The section's closed-background existence and uniqueness assertions are not independently established. All excluded programmes remain deferred-by-user. No tests, build, CI, source changes, registry changes, tag changes, or publication.
