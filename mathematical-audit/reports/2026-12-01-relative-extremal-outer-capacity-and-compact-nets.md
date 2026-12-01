# Relative extremals of arbitrary sets and compact directed nets

Date: 2026-12-01. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272.

## Scope and source anchors

Direct mathematical reading: docs/sections/pluripolar-sets-and-the-plurifine-topology/index.html, blob 1bfa1fc213c9d9cf3db6ec015a10aeb21617aa2c, lines 7–166 (especially 40–73, 77–108, 113–125, 130–166). Previous matrix entry records only lines 275–286; historical first-visit status remains unreconciled. The following are conditional deductions from the integrated local Bedford–Taylor theory, not certification of its entire proof chain.

- 5.47.6 (5292FEC65E83), compact relative extremals and capacity; 5.47.7 (1D1F65765AD9), relatively compact open sets; 5.47.8 (9421BA4DC329), zero outer capacity and global negative poles on a ball; 5.47.4–5 (CA38D8657CFB, 07012084B5F3), Choquet approximation and exceptional set.
- Selected premise statements: docs/sections/bedford-taylor-products-and-local-capacity--increasing-limits-and-exceptional-envelopes/index.html, blob 5e763bdc928794938c37dc3c7a51cc406472d076, lines 11–17, 7.6.1 (A4C45B704647); docs/sections/bedford-taylor-products-and-local-capacity--decreasing-continuity-and-symmetry/index.html, blob 96a9e39e85fab5774ebdac0c6d9d006338a4e42c, lines 134–140, 7.3.7 (D87C13B3250A); docs/sections/bedford-taylor-products-and-local-capacity--weighted-estimates-and-monge-ampere-capacity/index.html, blob 801a6ce8d25a6db19202cbc295937a135a9a208e, lines 90–120, 7.4.3 (97EFDB6FDEE3); docs/sections/bedford-taylor-products-and-local-capacity--quasi-continuity-and-convergence-in-capacity/index.html, blob 464778b7ca6f1a456e36b24ecb4a0c93ab6948d3, lines 172–188, 7.5.8 (42828E3BDDFA). These interfaces are conditional, not transitive proof audits.

## POME-BT-ARBITRARY-SET-OUTER-CAPACITY-CONTACT-001

Severity: low; status: verified conditional deduction, proposed extension after 5.47.7, not a false printed theorem. The printed compact and open proofs remain valid under their cited premises.

Let B be a ball in C^n, n>=1, and E any subset with compact closure in B, with no Borel or capacitability assumption. Use the exact printed competitors and notation h_E, H_E=h_E^*, and write mu_E=(dd^c H_E)^n. Then

    Cap_B^*(E) = mu_E(B),
    mu_E is carried by closure(E) intersect {H_E=-1}.

Moreover S_E={H_E=-1} is a relatively compact Borel set with H_{S_E}=H_E and Cap_B^*(S_E)=Cap_B^*(E). No claim that mu_E is carried by E itself is made.

Proof. The empty case is immediate. Fix a relatively compact open O containing closure(E). From 5.47.4 choose bounded increasing competitors v_j with values in [-1,0] converging to H_E almost everywhere. Choose eps_j in (0,1) tending to zero. By the definition of outer capacity choose open U_j containing E with Cap_B(U_j)<=Cap_B^*(E)+1/j (the right side is finite by comparison with the compact closure of O). Form the decreasing open sets

    G_j= O intersect {dist(z,E)<1/j} intersect
         intersection_{l<=j} (U_l intersect {v_l<-1+eps_l}).

All contain E, are relatively compact and have capacities converging to Cap_B^*(E). The strict sublevel sets are Euclidean open by upper semicontinuity. By 5.47.7 their extremals H_j=H_{G_j} are psh, and H_j increases with j. Since v_j/(1-eps_j) is a competitor for G_j, we have

    v_j/(1-eps_j) <= H_j <= H_E.

Thus H_j tends to H_E almost everywhere, without assuming that an arbitrary preselected sequence of open neighborhoods recovers the extremal. Theorem 7.6.1 gives weak convergence mu_j -> mu_E, as well as H_j mu_j -> H_E mu_E. All mu_j are carried by closure(O), so their total masses converge using a single compactly supported continuous test equal to one on closure(O). Proposition 5.47.7 proves the capacity formula. For each point outside closure(E), a relatively compact neighborhood is disjoint from closure(G_j) for all sufficiently large j. The weak convergence shows that the limit has no mass outside closure(E).

For the contact assertion first prove it for a relatively compact open G. Use the compact exhaustion K_l in the proof of 5.47.7. By 5.47.6, H_{K_l} mu_{K_l}=-mu_{K_l}; by 7.3.7 and decreasing convergence of H_{K_l} to H_G, the limit is H_G mu_G=-mu_G. For G_j this gives H_j mu_j=-mu_j. The weighted increasing convergence above gives H_E mu_E=-mu_E. Since -1<=H_E<=0, the positive measure is carried by {H_E=-1}, proving the assertion.

To establish saturation, first observe that adjoining any pluripolar N in B leaves H_E unchanged: by 5.47.8 there is a nonpositive psh V with N contained in its pole set. For every competitor v for E and t>0, v+tV is a competitor for E union N. At points with V finite let t decrease to zero, then take the supremum over v. This gives h_{E union N}=h_E there, hence equality of their regularizations by 5.47.5, 7.4.3 (capacity-zero implies Lebesgue-null for Borel supersets), and uniqueness of psh representatives. Equivalently, directly take a countable Choquet approximating sequence for h_E and use the same almost-everywhere argument. By 5.47.5 and 5.47.8, E is contained in S_E union a pluripolar set. Hence H_E>=H_{S_E}. In the other direction H_E itself is a competitor for S_E, so H_E<=H_{S_E}. The barrier (5.47.3) implies S_E lies in a fixed compact subset of B; the capacity formula therefore applies to both sets.

Boundary of the claim: for E a relatively compact open ball of positive radius, H_E=-1 on E and mu_E(E)=0 by locality, while Cap_B(E)>0 by 7.4.3's volume bound. One cannot replace closure(E) by E in the support assertion. Nor does this proof establish Borel capacitability Cap_B(E)=Cap_B^*(E) for all Borel E. For a countable dense subset of a smaller ball, outer capacity vanishes although the closure has positive capacity, so one must not replace E by its closure in the capacity formula.

Affected downstream interfaces: 5.47.8 (zero capacity special case), 7.4.3 and local envelope/capacity arguments; no proposed change of definitions, normalization, permanent tags or original statements.

## POME-BT-DECREASING-COMPACT-DIRECTED-NET-001

Severity: low; status: verified conditional deduction, proposed extension of 5.47.6, not an error. Let (K_i) be any decreasing directed net of compact subsets of B, with intersection K. Then Cap_B(K_i) decreases to Cap_B(K); H_{K_i} increases and converges locally in capacity to H_K; the unweighted and H-weighted Monge–Ampère measures converge weakly, with convergence of total masses for both. No countable cofinal index family is required.

Proof. Restrict to a tail i>=i0, so all K_i are contained in the fixed compact K_i0 and their intersection is still K by directedness. If K is empty, the finite intersection property implies some K_i is empty, so the conclusions are eventual equalities. Otherwise choose compact closed delta/j neighborhoods L_j of K in B decreasing to K, for small delta>0. For every j the open interior of L_j contains K; by the finite intersection property some K_i is contained in it (otherwise the compact sets K_i minus int L_j on the fixed tail would have a common point). Thus eventually

    H_{L_j} <= H_{K_i} <= H_K,
    Cap_B(K) <= Cap_B(K_i) <= Cap_B(L_j).

The capacity squeeze follows from 5.47.6. The increasing sequence H_{L_j} converges to H_K almost everywhere by 5.47.6 and locally in capacity by 7.6.1. For every compact C in B and eps>0 the set C intersect {H_K-H_{K_i}>eps} is eventually contained in C intersect {H_K-H_{L_j}>eps}. This proves local capacity convergence for the whole net.

To apply the sequential theorem 7.5.8 rigorously to the net, fix a countable compact exhaustion C_m of B. If a fixed continuous compactly supported test of the unweighted or weighted measures fails to converge, recursively select an index beyond the previous index and the finitely many tail thresholds for Cap_B(C_m intersect {|H_{K_i}-H_K|>1/k})<1/k for m<=k, where k is the selection step, at which the test error still exceeds a fixed positive number. The chosen sequence converges locally in capacity, all potentials are bounded by [-1,0], and the limiting H_K is quasi-continuous as used in 7.5.8. The theorem contradicts the test error. This is a selection of witnesses, not a cofinal sequence. For total masses use a compactly supported cutoff equal to one on K_i0, which carries all the tail measures by 5.47.6. The same support holds for the weighted measures (indeed each equals minus its unweighted measure).

The increasing-net analogue of capacity continuity is false: direct all finite subsets F of a smaller closed ball L by inclusion. Each F is pluripolar (a finite sum of logarithmic poles shifted to be nonpositive on B suffices), so Cap_B(F)=0 by 5.47.8. Their union L has strictly positive capacity by the volume bound of 7.4.3. Likewise H_F=0, whereas H_L=-1 on its interior. This is not a counterexample to the printed sequential increasing statement in 7.4.3.

Affected interface: 5.47.6 and any later use of decreasing compact outer approximations; no change to the sequence theorem or to 7.4.3.

## Disposition

Two conditional deductions; no newly confirmed printed error or demonstrated proof gap, no complete upstream certificate. Actual new direct interval 5.47 lines 7–166; previous 275–286 retained. Scope excludes the Demailly approximation/regularization and dedicated proof-completion programme entirely (deferred-by-user). No source/body/registry/canonicalization changes, tests, build, CI or publication.
