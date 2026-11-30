# Classical relative capacity: exact energy differences and the net convergence boundary

Date: 2026-11-30. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272.
Reading edition: docs/sections/potentials-energy-and-capacity/index.html (blob 4962a7cd576a64cb47fa0955dcc80cf87c3da9d1).
Newly recorded direct mathematical reading: physical lines 547–863; premise recheck 426–546. Earlier lines 21–546 remain separately recorded. No assertion of historical first visit or complete transitive proof verification.

## POME-CLASSICAL-NESTED-CAPACITY-ENERGY-001

Severity low; status verified conditional deduction, not a false printed theorem. Targets Proposition 4.1.29 (source 18537AE7, permanent 5E7FF77DE321, lines 808–838) and Proposition 4.1.18 (6A79421D / 3CC68CCFAF3A, lines 520–545). Premises: 4.1.16 (3D5469C4 / 4A7451727417), 4.1.17 (2511D125 / 5B4ACD7E054D), 4.1.26(2) (B7DF3499 / E54414B74C32, lines 754–779), and 4.1.19(1) (AFB551A5 / AEE550586C10).

Let B be the ball in the text, K subset L compact in B, u_K and u_L the negative relative extremal functions, lambda_K and lambda_L their Riesz measures. With the printed normalization Delta u = lambda, the following exact identities hold:

    integral_B |grad u_K|^2 = C_B(K),
    integral_B grad u_K · grad u_L = C_B(K),
    integral_B |grad(u_L-u_K)|^2 = C_B(L)-C_B(K).

Indeed, by 4.1.16 u_K is between -1 and 0, equals -G_B lambda_K, and its Riesz measure is carried by K. The fundamental-solution potential E_d*lambda_K differs from u_K by a smooth harmonic function in B, and hence is bounded on K. Therefore lambda_K has finite kernel energy (choose a common logarithmic scale in dimension two), and gives no mass to polar sets by 4.1.17. Apply 4.1.26(2) to the family of admissible subharmonic functions defining f_K. It says {f_K<u_K} is polar. Since f_K=-1 on K, u_K=-1 lambda_K-almost everywhere. The first identity follows from 4.1.29. The same argument gives u_L=-1 outside a polar subset of L, hence lambda_K-almost everywhere; the symmetric bilinear identity of 4.1.29 gives the second equality. Expanding the square gives the third. Empty and zero-capacity sets pose no issue.

This also extends decreasing-compact continuity to arbitrary directed nets, with a precise strong energy conclusion. Suppose K_i is decreasing, all compact in B, K=intersection_i K_i. Fix i0 and restrict to its tail; the intersection there remains K and all K_i lie in K_i0. For any open O containing K, compactly contained in B, some K_i is contained in O: otherwise the closed subsets K_i\O of K_i0 have the finite intersection property, contradicting the definition of K. Thus C_B(K)<=C_B(K_i)<=C_B(O) eventually. By outer regularity on compacts (4.1.19(1)), C_B(K_i) tends to C_B(K). The energy identity above gives strong gradient convergence, with squared error exactly the capacity defect. This proof does not interchange a net and a Lebesgue integral or assume sequential compactness.

For contrast 4.1.19(3) states increasing **sequence** continuity; arbitrary increasing nets of sets do not satisfy it. Direct the finite subsets F of a nondegenerate closed ball K compactly contained in B by inclusion: every F has zero capacity (4.1.17, 4.1.21 and finite subadditivity), whereas their union K has positive capacity by the explicit ball formula. No correction to the printed sequence statement is needed.

Proposed addition: replace the final inequality in 4.1.29 by equality as a subsequent corollary (not as a premise of the proof of 4.1.26), add nested energy and directed decreasing compact consequences after 4.1.30, and leave 4.1.19(3) sequential. The existing quasi-continuity estimate 4.1.30 (05AA986C / 6B0925DDDD3A, lines 850–858) remains valid. These are improvements conditional on the cited internal theorems, not complete upstream certification.

## POME-CLASSICAL-CONTINUOUS-CARRIER-STRONG-L1-NET-001

Severity low; status verified conditional deduction, with explicit counterexample to a tempting but false net extension. Target Lemma 4.1.25 (D6D2EBB5 / 59F83B6EAAB7, lines 713–749), dependent Theorem 4.1.26(1) (B7DF3499 / E54414B74C32, lines 754–775).

Under precisely the fixed compactly supported positive measure sigma and finite continuous potential E_d*sigma hypotheses of 4.1.25, let v_i -> v in L1_loc be an arbitrary net of locally integrable subharmonic functions. Then

    integral |v_i-v| d sigma -> 0.

Proof. Use the cutoff and Riesz decomposition in lines 722–732: nu_i=chi Delta v_i and nu=chi Delta v are positive with support in a fixed compact H, and converge vaguely by positivity and distributional convergence (equivalently approximate compactly supported continuous tests uniformly by smooth ones on H, using eventual boundedness of total masses from the cutoff). Their masses are eventually bounded. The local harmonic functions h_i=v_i-E_d*nu_i converge uniformly on the compact S=supp sigma to h=v-E_d*nu. Indeed the distributional and local L1 bounds of the original proof hold on a tail, and the mean-value formula, uniform interior derivative estimates and finite-cover argument apply verbatim to nets.

On S x H the kernel E_d(x-y) has a finite upper bound. For integers N sufficiently large let k_N(x,y)=max(E_d(x-y),-N) with value -N on the diagonal. This is continuous on S x H. The functions F_N(y)=integral_S k_N(x,y) d sigma(x) are continuous on H and decrease to E_d*sigma(y) by monotone convergence after subtracting the upper bound. The limit is finite continuous by hypothesis, so compactness (the decreasing closed-level-set proof of Dini) gives uniform convergence on H. Write epsilon_N=sup_H(F_N-E_d*sigma), tending to zero. Tonelli gives

    integral_S | integral_H k_N(x,y)d nu_i(y) - (E_d*nu_i)(x) | d sigma(x)
       <= epsilon_N nu_i(H),

and the identical estimate for nu. All potentials here are finite sigma-almost everywhere, by this estimate and boundedness of the truncated integral. For fixed N, vague convergence with common compact support and the continuous family {k_N(x,·):x in S} yield uniform convergence of truncated potentials on S: uniform continuity on the product gives finitely many test functions approximating the family in sup norm, and eventual mass boundedness controls the errors. One first chooses N large and then a tail of i; the triangle inequality gives strong L1 convergence of the potentials. Adding the harmonic terms proves the claim.

The printed limsup assertion cannot be extended to arbitrary nets even with a continuous-potential Lebesgue carrier. In dimension two take Omega the unit disk, K the closed disk of radius 1/2, sigma planar Lebesgue measure restricted to K (its logarithmic potential is finite continuous by uniform integrability of the translated logarithmic singularity). Index by pairs (F,m) where F is a finite subset of K and m>=1, ordered by inclusion and increasing m. For F nonempty set

    v_(F,m)(z) = [1/(m |F|)] sum_(a in F) log(|z-a|/2),

and use 0 when F is empty. Each function is nonpositive subharmonic and locally integrable; the integral of |log(|z-a|/2)| on Omega is bounded independently of a in K by the integral of log(2/|w|) on the disk of radius 2. Thus ||v_(F,m)||_L1(Omega)<=C/m, so v_i -> 0 even globally in L1. At each z in K the entire tail with F containing z has v_i(z)=-infinity. Consequently limsup_i v_i=-infinity on K, a positive-area set, which is not polar. This is consistent with strong L1(sigma) convergence; reverse Fatou for arbitrary nets is not available. No error is alleged in the sequential 4.1.25 or 4.1.26(1). Proposed addition: record strong L1 including nets, and preserve the sequence quantifier for the pointwise exceptional-set clause.

## Other directly reviewed material

- Lines 550–623: outer capacity definition, compact outer regularity, strong subadditivity, finite excess estimate and countable continuity, zero-capacity pole construction. The common compact carrier of the Riesz measures justifies testing with one cutoff.
- Lines 628–704: radial ball capacity, equilibrium sphere, finite-intersection proof of capacitability of projected countable intersections of countable compact unions, Borel closure argument, and polar-set characterization. The compact-to-open passage and the countable product witnesses are used with the stated compactness hypotheses.
- Lines 754–799: sequential polar exceptional set, countable Choquet reduction for arbitrary upper-bounded families (not arbitrary net limsup), and Frostman upper bound via the continuous-potential decomposition with shifted nonnegative kernels at each fixed point.
- Lines 808–863: bilinear Green/Dirichlet identity and classical radial convolution, quasi-continuity via the open exceptional sets, common relatively compact carrier, and the exponential truncation bound. This is elementary real subharmonic convolution on a ball, not the excluded Demailly approximation programme.

No newly confirmed false printed theorem or demonstrated proof gap. Two conditional deductions, no full upstream proof certificates. Earlier audit records retained, excluded Demailly approximation/regularization and dedicated Bergman/L2/OT/multiscale/positivity-loss programme remain deferred-by-user, not resolved. No build, tests, CI, source/registry/tag edits or publication performed.
