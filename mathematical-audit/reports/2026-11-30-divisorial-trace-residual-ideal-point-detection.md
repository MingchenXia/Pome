# Divisorial trace corrections: residual ideals and point-blowup detection

Date: 2026-11-30. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Starting audit head: 3f8ebed46d4f9118837dfc1eed1234378de1260d.

## Scope

Integrated reading edition: docs/sections/divisorial-currents-on-compact-modifications/index.html, blob 79d6e21f9d3784bf3761846f77f90ad075253644. New direct review: physical lines 554–613 (Corollary 20.4.30, residual transformation, Example 20.4.31); lines 340–360 selected nonexcluded principalization and bounded-remainder argument (nef step taken only as a deferred interface); lines 489–553 reread as premises, not new coverage. Earlier selected ranges remain. Section permanent tag D53B61AD71E9. Statement-only input: docs/sections/restriction-and-intrinsic-trace-data/index.html, blob dbc3b722ceacb8232fe4c7b711e5ad98b0708f06, lines 130–134, Proposition 20.3.6 (source 04472093, permanent FE94B20EED19): analytic trace equals divisorial Lelong numbers of the nonidentically minus-infinity restriction. Its proof and all excluded regularization/weighted-estimate inputs are not reopened.

The distributional difference in 20.4.30, source 629530A1 / permanent 74858EC68B34, is correctly understood in L1_loc before applying the smooth-dd^c lemma. The resulting equality is between qpsh functions after moving the summands to the other side; it is not literal subtraction at a common pole. The sign of the smooth curvature term in lines 579–584 and the negative exceptional correction in the residual-current formula at 589–595 are correct. Example 20.4.31 (source 9602DC80 / permanent 74A0526E4030) has exactly the asserted pole order on both blowup charts. The product mass coefficient at 611 is the unique surviving bidegree term, binomial(k+2,2); scaling by C scales the entire top power by C^(k+2). No defect found in these statements.

## POME-TRACE-RESIDUAL-IDEAL-POINT-DETECTION-001

Severity low; status verified conditional deduction, not a printed error. Anchors: 20.4.26 (source 4D5BC429, permanent 400A4F39FD56), lines 489–522, 543–550; 20.4.30 and 20.4.31 above. Hypotheses: the printed compact smooth setting, with an analytic singularity type represented by a coherent nonzero ideal I of Y and coefficient c>0 (for ambient analytic singularities use its nonzero image ideal on Y). Assume the analytic equality of 20.3.6; no nef assertion is needed. The following is valid on any smooth compact model Z over Y.

Write J=I O_Z for the image ideal, D=div(J)=sum_E ord_E(J) E, and J_res=J O_Z(D) as an ideal inside O_Z. This is well defined: each local generator is divisible by the local equation of D, by factoriality of smooth local rings. The residual ideal has no divisorial zeros. For any further smooth compact modification g:Z'->Z, the product factorization J=O_Z(-D) J_res gives, at each divisorial valuation F,
\[
\operatorname{ord}_F(J\mathcal O_{Z'})
=\operatorname{ord}_F(g^*D)+\operatorname{ord}_F(J_{\rm res}\mathcal O_{Z'}).
\]
This uses valuation of the ideal as the minimum valuation of its local generators; multiplication by the invertible ideal adds the same order to each generator. The analytic singularity model and bounded remainder give generic Lelong number c times this order. Consequently S_Z=c[D], and the exceptional correction is exactly
\[
E_g=c\,\operatorname{div}(J_{\rm res}\mathcal O_{Z'}).
\]
No strict transform of a divisor on Z can occur in this residual divisor.

The following conditions are equivalent:
1. J_res=O_Z (the image ideal is invertible);
2. E_g=0 for every further smooth compact modification;
3. E_g=0 for every blowup at a point of Z;
4. the ordinary type of the pulled-back analytic potential on Z equals the ordinary type of the divisorial current S_Z.

Indeed (1) implies (2) by the formula, and (2) implies (3). If J_res is proper at x, the dimension is at least two since it has no divisorial zeros; the blowup at x has exceptional prime F with ord_F(J_res O_Z')=ord_x(J_res)>0. In local coordinates this is the minimum total degree of the first nonzero homogeneous terms of the generators: substitution z_i=t, z_j=t w_j yields a factor t^d whose leading polynomial is nonzero at generic directions for at least one generator of order d. Hence (3) implies (1), and the exact coefficient for this blowup is c ord_x(J_res). The local expression for the potential after subtracting the logarithmic divisor is c log(sum |f_j|^2)+O(1), with f_j generators of J_res. If J_res is the unit ideal this difference is locally bounded, hence globally bounded after choosing a global divisor potential on compact Z. If J_res is proper, that difference is unbounded below on the complement of the zero locus approaching x, so ordinary equivalence fails. This proves (4) iff (1). The curve endpoint is automatic because a nonzero ideal on a smooth curve is invertible.

A single principalization p:W->Z of J_res, using the permitted Hironaka input, also detects (1): if J_res is proper somewhere, its image ideal on W is proper along the fiber above that point, and since it is now invertible it has a nonzero effective divisor. After this principalization all subsequent correction divisors above W vanish. This is a criterion for the *current-level* exceptional correction, not an assertion about numerical equivalence on arbitrary models or about the nefness of bounded-potential classes. It refines the bounded remainder part of 20.4.18 and generalizes 20.4.31. The printed example and the theorem remain correct. Suggested insertion after 20.4.31; downstream use: distinguish exact trace realization (20.3.6/20.4.8) from realization by the ordinary type of the visible divisorial part (20.4.30). The point test is not asserted for arbitrary nonanalytic trace data.

## POME-TRACE-EXCEPTIONAL-COEFFICIENT-TV-IDENTITY-001

Severity low; verified conditional deduction. Anchors: 20.4.26 lines 500–538, especially the TV estimate at 529–535. For the fixed modification g and the finite exceptional primes F_i, put a_{m,i}=coeff_{F_i}(E_{m,g}), a_i=coeff_{F_i}(E_g), and w_i=int_{F_i}(gamma')^{r-1}>0. Then
\[
\|([E_{m,g}]-[E_g])\wedge(\gamma')^{r-1}\|_{\rm TV}
=\sum_i w_i |a_{m,i}-a_i|.
\]
Indeed the positive trace measures of distinct prime divisors are mutually singular: their intersections and singular loci are proper analytic subsets of each divisor and have zero induced (2r-2)-dimensional volume. Restrict each measure to its smooth locus minus all other divisors, obtaining disjoint full-measure carriers. The signed measure is a finite sum with constant coefficients on these carriers, so its variation is the sum displayed. This also applies to summable countable divisorial series by the same disjoint-carrier argument; each intersection union is countable. Thus the existing estimate provides individual error bounds by dividing by w_i and is equivalent to convergence in every norm of the finite exceptional coefficient space. This does not imply monotonicity of E_{m,g} or a rate for the two trace deficits. The convergence theorem is used as a premise, not its excluded approximation input. No printed correction required; proposed explicit clarification of the metric meaning of the convergence.

## Verification and remaining scope

The actual main TOC in docs/index.html contains 747 section coordinates, exactly matching the existing matrix (747 unique rows). The direct review above is selected only, not whole section or a transitive proof certificate. Prior visits are not counted anew. Two conditional deductions; no newly confirmed false statements or demonstrated gaps. Demailly approximation and its dedicated programmes remain deferred-by-user, including the nef smoothing interface in 20.4.17 and the analytic approximant existence behind 20.4.2. No tests, builds, CI, production, registry, or tag edits.
