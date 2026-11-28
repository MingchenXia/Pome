# Horizontal poles: exact total-variation boundary-layer asymptotic

Date: 2026-11-29. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Starting audit head: 49a56767e82a879b02c366d2347e67bfeb4f0873.

## Finding POME-HORIZONTAL-POLE-BINOMIAL-TV-ASYMPTOTIC-001

Severity: low. Status: verified conditional deduction, not a false printed theorem or a proof gap. Theorem 18.40.2 (non-kahler-pluripotential-theory:2AD5ABFB; permanent ED8E35B86C82), especially equation 18.40.4 (2E8D8F74367A), and equation 18.40.7 (source 381B41E7; permanent 1480BE1C8578). Integrated file: docs/sections/partial-kernels-and-quotient-equilibrium--horizontal-poles-over-projective-space/index.html, blob 98cfc19d7865ca3dfe27fa120dbebeef37eee799, lines 10–48, 73–106, 150–159.

Keep the exact assumptions of 18.40.2: positive integers q,r,k, 0<c<k, base P^q, hyperplane Z, a=c/k, R=|Z_0|^2/|Z|^2, theta=k omega_B, integral omega_B^q=1. **Additional hypothesis:** the pushed-forward probability volume on the base is exactly nu_0=omega_B^q (the conditional probability measures along the fibers remain arbitrary smooth probabilities). The norm is the printed zero continuous weight norm. Set d=km, t=max(floor(mc)-j,0), for fixed integer 0<=j<=r. Let H_m^(j) be the printed selected space, B_m its kernel and mu_m=(q!/m^q)B_m nu_0. Write mu_c=k^q 1_{R>=a} nu_0. Use the full variation norm of a signed measure, not half the L1 distance.

Then

    lim_{m->infinity} sqrt(m) ||mu_m-mu_c||_TV
       = k^(q-1/2) q (1-a)^(q-1) sqrt(2a(1-a)/pi).

This limit is strictly positive. It also holds for any intermediate spaces W_m subset U_m subset V_m with the restricted reference norms, not just the fixed endpoints, and for their lifted measures on X with the corresponding lifted limit. No claim for arbitrary nonconstant base density w or nonzero continuous weight is made.

### Proof

Use the explicit binomial kernel formula 18.40.7 (lines 75–82):

    B_m(R)=A_d Q_d(R), A_d=binom(d+q,q),
    Q_d(R)=sum_{s=t}^d binom(d,s) R^s(1-R)^(d-s).

For large m, 1<=t<=d and t=da+O(1). Differentiating the finite sum and telescoping gives

    Q'_d(x)=d binom(d-1,t-1) x^(t-1)(1-x)^(d-t).

As Q_d(0)=0 and Q_d(1)=1, this is a probability density. Denote its random variable by T_d, so Q_d(x)=P(T_d<=x). Integrating the density against x and x^2 using the elementary beta integral (integration by parts) gives

    E T_d=t/(d+1),
    Var T_d=t(d-t+1)/((d+1)^2(d+2)).

In particular E(T_d-a)^2=O(1/d).

For completeness, the rescaled law of Z_d=sqrt(d)(T_d-a) converges to the centered normal law of variance sigma^2=a(1-a). Indeed its density at any fixed z is

    sqrt(d) binom(d-1,t-1) (a+z/sqrt(d))^(t-1)
                       (1-a-z/sqrt(d))^(d-t).

Set N=d-1 and b=(t-1)/N=a+O(1/d). Stirling's formula applied to the binomial coefficient writes this density as
sqrt(d/(2 pi N b(1-b))) (1+o(1)) exp(-N D(b|a+z/sqrt(d))).
Taylor's formula at x=b gives D(b|x)=(x-b)^2/(2b(1-b))+O(|x-b|^3), uniformly on a fixed compact subinterval of (0,1). Therefore the density converges pointwise to the normal density with variance sigma^2. For large d the rescaled density is set to zero outside its support; both densities integrate to one. Integrate their pointwise minimum, dominated by the limiting density, to obtain convergence in L1. The second moment bound above gives uniform integrability of |Z_d|, because E(|Z_d|1_{|Z_d|>M})<=E Z_d^2/M. Hence

    sqrt(d) E|T_d-a| -> sigma sqrt(2/pi),

where the final constant follows by direct integration of the normal density. No exchange of unbounded limits without this tail bound is used.

The printed pushforward of nu_0 by R has density h(x)=q(1-x)^(q-1) on [0,1] (line 103). Tonelli's theorem on the nonnegative integrands, splitting at a, gives the exact identity

    int_0^1 |Q_d(x)-1_{x>=a}| h(x) dx
      = E |int_a^{T_d} h(x) dx|.

The polynomial h is Lipschitz (constant if q=1). Since h>=0, the right side differs from h(a) E|T_d-a| by at most Lip(h) E(T_d-a)^2/2=O(1/d). This proves the exact leading boundary-layer coefficient in degree d.

Finally C_m=q!A_d/m^q=k^q+O(1/m) by the finite product formula. Replacing C_m Q_d by k^q Q_d in the density changes its L1 norm by at most |C_m-k^q|, because Q_d<=1 and nu_0 is a probability. Multiply by sqrt(m)=sqrt(d/k) to obtain the asserted limit.

For U_m between W_m and V_m, the nonnegative difference of its kernel and that of W_m has integral exactly dim U_m-dim W_m (orthonormal basis extension), bounded by dim V_m-dim W_m=O(m^(q-1)) by 18.39.3 or its explicit binomial count in Example 18.39.4. The q-normalized difference has TV O(1/m), negligible on the sqrt(m) scale. For lifting, L is a positive mass-preserving operator on measures and pi_* L=id, so both L and pi_* contract full TV on signed measures, giving ||L sigma||_TV=||sigma||_TV. This also proves the lifted asymptotic. The original weak and TV convergence statements are correct on the reviewed assumptions; the new formula gives an optimal order and coefficient for the extra reference-volume case.

### Proposed addition and affected results

Optional quantitative corollary immediately after Theorem 18.40.2, with explicit reference-volume restriction, TV convention and normalization. The lower-order rounding and bounded intermediate-space defect do not alter the coefficient. The result strengthens the reference case of 18.39.5 and 18.40.2; it does not revise the general equilibrium theorem or any permanent tags. No assertion of an optimal rate for general smooth volumes. The CLT step was justified directly from the finite density and Stirling; Stirling's formula is an elementary asymptotic input, not an independently audited internal theorem here.

## Additional direct coverage and dependency boundary

- Whole §18.40, integrated file and blob above, mathematical lines 7–176. Checked chart transition and convex radial obstacle computation (51–71), exact binomial coefficient and mode bound including t=0, entropy monotonicity, first-success lower bound for integrable logarithmic domination (73–106), and weighted evaluation-vector comparison (108–146). In particular comparability of weighted norms alone would not imply the claimed weighted measure limit; the printed compressed multiplication operator argument supplies the needed pointwise cancellation. Checked fiber-volume normalization, intermediate-space positivity and fiber-disintegration uniqueness (150–176). Conditional on cited monomial norm formula 18.38.3, radial pushforward, descent 5.43.5 and local pole hypotheses. No new confirmed printed defect.
- Whole §18.36, docs/sections/partial-kernels-and-quotient-equilibrium--kernels-on-a-fibration/index.html, blob f8a231d3de6115aad857e48f9700b2c48938e1f0, lines 7–115. Proposition 18.36.1 (source DF971029, permanent 7E88736EF73B, lines 32–56): compact connected fibers imply section descent, local holomorphic sections ensure descended holomorphicity, probability fibers give exact norm identity and preserve Bernstein–Markov bounds. Theorem 18.36.3 (source C55A8970, permanent 87C196C13DDE, lines 74–91): the quoted SGPT 14.3.1 equilibrium theorem is an explicit upstream dependency, not independently certified; positivity and mass bounds transfer the q normalization, and the ambient-dimension normalization vanishes. Hopf factor 1/(2n) follows conditionally from fiber integral 2 and top-power coefficient n in §21.14.4; no general Hopf theory recertification. Smooth fiber trivialization and multiplier-ideal pullback lemma 5.37.7 remain dependencies. None of these inputs is pursued as an excluded Demailly approximation programme.
- Selected §18.39, docs/sections/partial-kernels-and-quotient-equilibrium--singularities-along-a-section-over-a-divisor/index.html, blob 051e11fe6659377d04996f42d5868615b4be0d6c, lines 7–148 and 154–232 only. Verified Lemma 18.39.1's uniform submean dimension bound via the one-dimensional evaluation target; 18.39.3 (source 301AF97E, permanent AE701AEF7FDE, 48–83) and Example 18.39.4 count with strict integrability endpoint; 18.39.5 positive kernel difference and determinant normalization conditionally; anisotropic integrability lemma 18.39.7 via simplex radial integration (strict endpoint; logarithmic divergence at equality), and 18.39.8 connected divisor and generic coefficient argument. Later parts of this long section not read in this run. Local multiplier-ideal integrability and equilibrium inputs not transitively certified.

Chapter 18 current chapter page docs/chapters/ideal-goodness/index.html contains 47 distinct section locators, exactly matching its matrix rows. Existing global matrix has 747 distinct section rows; this is not a fresh full-project ToC comparison. These three rows previously recorded LEGACY-UNRECONCILED without direct ranges; earlier historical visits not ruled out. Two whole direct conditional sections, one selected section, one new deduction, zero new confirmed errors or demonstrated proof gaps, zero complete upstream certifications. The independent quotient-kernel example is not the excluded Demailly regularization programme. All designated exclusions remain deferred-by-user, neither resumed nor certified. No tests, builds, CI, website publication, production source, registry, permanent-tag edits or automatic merge.
