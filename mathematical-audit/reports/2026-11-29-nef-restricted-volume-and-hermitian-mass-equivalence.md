# Nef restricted volume at fixed perturbation and Hermitian smooth-mass equivalence

Date: 2026-11-29. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Audit-only proposals.

## POME-NEF-RESTRICTED-VOLUME-FIXED-PERTURBATION-001

Low / verified conditional deduction, not a printed error. Target Equation 10.14.1, source 0A5C5BAB, permanent 49BB745D6E17, physical lines 7–32 (especially 22–29), docs/sections/bott-chern-classes-and-singular-loci--null-loci-and-numerical-restricted-volumes/index.html, blob 525e9e8e9d59762a7ad6c7a583393f022bde1f87.

Let X be compact Kähler, omega a Kähler form, alpha nef, V an irreducible compact analytic subvariety of dimension k>0. For each epsilon>0 denote by F_alpha,V(epsilon) the supremum in (10.14.1), using exactly its analytic-singularity, smooth-off-poles and noncontainment conditions. Then

    F_alpha,V(epsilon) = integral_V (alpha+epsilon{omega})^k.

In particular the finite-perturbation supremum is attained by a smooth representative, and its limit is exactly the classical intersection number, even if V lies in the null locus. This compares the ambient numerical restricted volume, rather than the distinct intrinsic invariant in (10.16.2).

Proof. Write theta for a smooth closed representative of alpha. By nefness choose smooth f with theta+dd^c f >= -(epsilon/2) omega. The form lambda=theta+dd^c f+epsilon omega is Kähler; the smooth admissible current theta+dd^c f attains the asserted value by the definition of the intersection number and Stokes on a resolution of V. For the upper bound take any admissible T=theta+dd^c u. On a compact Kähler resolution p:Z->V composed with the inclusion into X (existence as in 10.16 lines 10–13), S=p^*(T+epsilon omega) is a positive closed current defined by local psh pullbacks. Those local potentials are not identically minus infinity since V is not contained in the pole set. On the isomorphism locus over V_reg outside the poles it is a smooth positive form. The integral in (10.14.1) equals the integral of its ordinary top power on this open set: the removed analytic sets have measure zero for the stated absolutely continuous measure. For any Kähler form h on Z and t>0, S+t h represents the Kähler form p^*lambda+t h. The integral on this open set is bounded by the total non-pluripolar mass of S+t h, by pointwise positivity and agreement of non-pluripolar and smooth products there. Step 1 of 10.16.3 bounds that mass by integral_Z (p^*lambda+t h)^k. Let t decrease to zero in this finite polynomial, obtaining the asserted upper bound. This argument does not require smooth residual potentials on a log resolution, or any approximation of T by analytic poles. The lower bound is attained at each epsilon, so the final limit is the polynomial limit, not an interchange of a supremum and a limit. Nef classes have empty non-nef locus by the forward argument of 10.12.2 (smooth almost semipositive representatives and minimality, line 55); hence the exceptional zero-by-definition clause does not intervene.

For fixed epsilon the same comparison yields finiteness for a general admissible alpha: choose C>0 such that C omega-theta is positive, add its pullback to S, and apply the preceding bound using (C+epsilon) p^*omega+t h. This gives F_alpha,V(epsilon) <= (C+epsilon)^k integral_V omega^k whenever the family is nonempty. For arbitrary alpha, F is nondecreasing in epsilon on nonempty families: the admissible sets are nested, and the absolutely continuous parts on the same regular/pole-free locus increase by a positive multiple of omega. No existence of analytic-singularity competitors in the non-nef case is proved here.

Dependencies: 10.16.3 (source C72F9777, permanent 5D137EECD5CC), docs/sections/bott-chern-classes-and-singular-loci--finite-restricted-masses-of-closed-classes/index.html, blob 55a282956e2131880d8200dacbe849c85ef475a0, lines 10–13, 44–53; Kähler resolution input and local psh pullbacks, non-pluripolar locality and bounded Kähler mass are conditional inputs. No transitive certificate. The classical null-locus equality of 10.14 lines 13–19 and the general trace identification of line 32 remain distinct quoted inputs. Affected downstream: 10.14.1 and its numerical null-locus discussion; 20.2 uses the general trace interface, not independently checked here. Proposed addition after (10.14.1); preserve tags and intrinsic/ambient distinction. Earlier report 2026-11-26-divisorial-threshold-quantitative-rank-and-restricted-mass.md concerns an upper bound for the intrinsic invariant 10.16.2, not this exact ambient supremum at each epsilon.

## POME-HERMITIAN-NEF-PERTURBATION-MASS-EQUIVALENCE-001

Low / verified deduction, not a printed error. Target Proposition 10.15.1, source 870FA1C0, permanent FCA1263B1141, and (10.15.2), source 8BE6CB1C, permanent B03D3D606FEB, physical lines 7–46, docs/sections/bott-chern-classes-and-singular-loci--restricted-volumes-and-hermitian-perturbations/index.html, blob f85c3b625911c71ec9720f821f44b296af4d51af.

For any compact Hermitian X define the extended smooth upper mass

    M(omega)=sup { integral_X (omega+dd^c v)^n : v smooth real, omega+dd^c v>0 }.

For a closed real Bott–Chern class alpha with fixed smooth closed theta in alpha put

    H_alpha(epsilon)=sup { integral_X (theta+dd^c u+epsilon omega)^n :
                            u smooth real, theta+dd^c u+epsilon omega>=0 }.

The supremum concerns only smooth representatives, precisely as (10.15.2) does; no identification with a singular-current supremum is claimed. For every nef alpha and epsilon>0, choosing C>=0 with theta<=C omega gives

    epsilon^n M(omega) <= H_alpha(epsilon) <= (C+epsilon)^n M(omega).

Both bounds hold in the extended nonnegative reals. In particular H_alpha(epsilon) is infinite for every epsilon>0 and every nef class exactly when M(omega) is infinite. Finiteness for one epsilon>0 of even a single nef class implies finiteness for all such pairs. For alpha=0, C=0 gives the exact identity H_0(epsilon)=epsilon^n M(omega).

Proof. For any smooth admissible u, the form B=(C+epsilon)omega+dd^c u dominates A=theta+dd^c u+epsilon omega>=0. Thus B>=0 and A^n<=B^n pointwise (expand B=A+(B-A), all mixed wedge products nonnegative). Divide B by C+epsilon; a smooth semipositive form omega+dd^c w is a limit of the strictly positive forms omega+dd^c((1-s)w) as s decreases to zero, because these equal (1-s)(omega+dd^c w)+s omega. Their masses converge by smoothness on compact X. Thus integral B^n <= (C+epsilon)^n M(omega). No approximation of singular potentials is involved.

For 0<delta<epsilon, nefness gives a smooth f with theta+dd^c f>=-delta omega. For every strictly admissible v in the definition of M, take u=f+(epsilon-delta)v. Then

    theta+dd^c u+epsilon omega
      = (theta+dd^c f+delta omega)+(epsilon-delta)(omega+dd^c v)
      >= (epsilon-delta)(omega+dd^c v)>0.

Positivity of wedge powers gives H_alpha(epsilon)>=(epsilon-delta)^n M(omega), including infinite M by testing arbitrarily large masses before taking delta to zero. In the finite case send delta to zero in the numerical inequality. The same proof works at fixed epsilon for any class admitting a smooth representative bounded below by -delta omega with delta<epsilon, with lower constant (epsilon-delta)^n. In particular the phenomenon in 10.15.1 extends to every nef class, even a Kähler class on a Kähler manifold if the chosen error form has infinite smooth upper mass (no existence of such a form on a Kähler manifold is asserted). Whenever the smooth family diverges, the larger analytic-singularity family with the same inequality diverges as well since smooth representatives are admissible. The converse for that larger family is not asserted.

For alpha=0 and closed omega, Stokes gives M(omega)=integral omega^n, recovering the printed contrast. The sole positive current in the zero class is zero by the compact psh maximum principle. The Hopf-threefold example remains the conditional input 23.1.1; this session neither re-proves it nor makes a new claim about the existence of other unbounded-mass examples. Proposed addition to 10.15 after (10.15.2), clarifying the obstruction for all nef classes and smooth competitors. No production edit.

## Coverage and open dependencies

- §10.13, docs/sections/bott-chern-classes-and-singular-loci--the-non-kahler-locus/index.html, blob 180b31064ee7ac3e71e9d802e698573aa464337c: selected nonexcluded lines 10–24, 42–63. Theorem 10.13.2 (source 4861F30D, permanent 7B5F62BF9296) finite-intersection DCC step and the final implications are valid conditional on analytic regularization; that input (5.36.3, lines 38–40) remains deferred-by-user, and was not extended. DCC follows from finite irreducible decompositions of compact analytic sets and induction on dimension. Proposition 10.13.3 (source 250FE2FD, permanent 93492323D1A9) local maximum: choose collar before C, then near the isolated pole Phi tends to minus infinity, so the glued strict current equals the quadratic near the pole; smoothness at the maximum interface is unnecessary. Global class-C criterion line 63 remains quoted, not proved. Not whole-section proof certification.
- §10.14 whole direct conditional, mathematical lines 7–32; §10.15 whole direct, mathematical lines 7–46. Paths/blobs above. Numerical versus classical loci, absolute-continuity interpretation off analytic sets, scaling, Stokes and zero-class positivity checked.
- Selected §10.12.2 forward direction only, docs/sections/bott-chern-classes-and-singular-loci--minimal-multiplicities-and-the-non-nef-locus/index.html, blob 4d539e9ebfc9a442d4c93b9fe72c07e9e65d2802, line 55; converse excluded. Selected §10.16.3 and §1.1 lines 123,127,337 (docs/sections/conventions/index.html, blob ef778e54d8d7413242387e95c52269b3c7d42cae).
- Three target matrix rows previously legacy-unreconciled with no specific coverage recorded. Historical first visits not asserted. Current chapter 10 TOC compared against all 109 chapter-10 matrix rows, with no missing/extra coordinate; matrix contains 747 rows. No project-wide mathematical verification.

Two new deductions, two whole direct sections and one selected principal section, zero new confirmed errors, zero demonstrated proof gaps, zero full upstream certificates. Excluded Demailly approximation and dedicated Bergman/L2/OT/multiscale/positivity-loss proof-completion programmes remain deferred-by-user. No tests, build, CI, source, registry, permanent-tag, main or publication changes.
