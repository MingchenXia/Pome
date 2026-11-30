# Contact measures and local balayage margins

Date: 2026-12-01. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272.
Audit parent: 8d0d7910d9052ea188043055a285de399eba103f. This report proposes no production edits.

## POME-NP-CONTACT-MEASURE-WEAK-UPPER-001

Severity low; status **verified conditional deduction** (not an error in the printed corollary).

Anchor: docs/sections/non-pluripolar-products--properties-of-non-pluripolar-products/index.html, blob 4ace6181d3767e6d5ac3a681c36e392e33b717a2, Corollary 13.13.16, source 704896DA, permanent 7CB7A3C51640, physical lines 228–301. Equation 13.13.17, permanent D30B25375476. The scalar mass upper-semicontinuity statement is correct; the same proof establishes a measure-order conclusion for general bounded quasi-continuous obstacles.

Under the standing compact Kähler, big closed background assumptions, let f be a bounded real Borel quasi-continuous obstacle. Let u_i be a net of theta-psh functions with u_i <= f quasi-everywhere and u_i -> u in L1. Write MA for the non-pluripolar top product. Then, for every nonnegative continuous test h,
$$
\limsup_i\int_X h\,\mathbf1_{\{u_i=f\}}\,MA(u_i)
\leq\int_X h\,\mathbf1_{\{u=f\}}\,MA(u).
$$
In particular every weak cluster measure of the contact measures is dominated by the limiting contact measure. No convergence of the complete untruncated MA measures is assumed. The original statement is the case f=0, h=1.

Proof. First use a sequence u_j and its upper tail envelopes a_j=(sup_{k>=j}u_k)^*. The potentials are uniformly bounded above, since each is bounded above by sup f quasi-everywhere and psh representatives satisfy the same constant bound everywhere. The countable supremum agrees with its usc regularization quasi-everywhere; consequently a_j<=f quasi-everywhere. The usual Hartogs tail-envelope lemma used at lines 245–248 implies a_j decreases pointwise to u. Thus u<=f quasi-everywhere as well. Outside a pluripolar exceptional set, {u_j=f} is contained in {a_j=f} and is a contact set of u_j<=a_j. The contact inequality 13.13.14 (source 6959A57D, permanent F56651914DE1, lines 169–223) gives
$$
\mathbf1_{\{u_j=f\}}MA(u_j)
\leq \mathbf1_{\{a_j=f\}}MA(a_j).
$$
Fix C>0 large enough that -C<inf f. Put b_j=max(a_j,V_theta-C), b=max(u,V_theta-C). These have uniformly bounded difference from V_theta, by the uniform upper bound and the definition of minimal singularities. Also V_theta<=0. Hence on {a_j=f} the maximum does not change a_j, and locality gives
$$
\int h\,\mathbf1_{\{u_j=f\}}MA(u_j)
\leq \int h\exp(s\min(b_j-f,0))MA(b_j),\qquad s>0.
$$
The functions b_j decrease to b. For each fixed s the displayed weights are nonnegative, uniformly bounded and quasi-continuous, and converge in capacity to h exp(s min(b-f,0)). This follows from monotone capacity convergence of the potentials (use local bounded truncations outside small-capacity pole neighborhoods, or the monotone capacity premise of the semicontinuity theorem), quasi-continuity, and the continuous bounded extension of exp(s min(t,0)) at t=-infinity. The fixed f is finite and bounded. All b_j and b have the same singularity type, so their total masses agree by 13.13.11. Apply the weighted mass-equality clause of 13.13.9 (permanent B3DC3180FF35, lines 89–104). This bounds the limsup by the same integral for b. Since b<=f quasi-everywhere and all products ignore pluripolar sets, dominated convergence as s->infinity leaves precisely the integral on {b=f}. The strict inequality V_theta-C<f everywhere implies {b=f}={u=f} outside pole exceptions. On this set the truncation is inactive, so locality identifies MA(b) and MA(u) there. This proves the sequential assertion; C was fixed throughout and no C->infinity limit is needed.

For a general net, if the scalar inequality for a fixed h failed by a positive amount, recursively choose an increasing sequence of indices above the previous index and an L1-error threshold 1/j, with the same strict scalar violation. Such indices exist by failure of the limsup inequality and directedness. This sequence converges in L1 and contradicts the sequential result. No cofinal sequence or pointwise tail-envelope statement for arbitrary nets is used. Order of finite Radon measures is characterized by nonnegative continuous tests, giving the cluster conclusion. Contact measures have uniformly bounded masses by 13.13.11 and the mass of V_theta, but no compactness claim beyond the stated cluster implication is required.

Dependencies: 13.13.9 (the DDNL survey is cited as an actual proof input at line 104), 13.13.11 (DDNL18mono, internal extension 16.8.22 not re-certified), 13.11.4 locality, the tail-envelope lemma cited at line 248, and monotone capacity convergence. These are conditional premises, not newly completed dependency chains. Potential downstream use: contact estimates for 13.13.24 and envelope applications; not a replacement for an equality or full MA continuity theorem. Preserve the printed corollary and tags; optional stronger formulation as a proposed addition.

## POME-NP-BALAYAGE-LOCAL-BACKGROUND-MARGIN-001

Severity low; status **proof gap / verified conditional repair**. The lemma statement remains correct under its printed hypotheses.

Anchor: same file/blob; Lemma 13.13.21 (source 7C47C63A, permanent 2904B26253E2), lines 326–372; problematic step lines 346–362, eq 13.13.23 permanent BB745DB26624. It claims that after u=P_theta(f)<f(x)-epsilon on a small ball B, the theta-psh balayage v also satisfies v<=f(x)-epsilon on B by the local psh domination principle. The constant comparator need not have zero theta-MA; in local psh coordinates the actual comparator is a varying local potential plus a constant. The indicated deduction from the displayed bounds alone is false.

Counterexample to the local deduction, not to the lemma: take P1 with Fubini–Study theta, u=0, the affine chart with g(z)=log(1+|z|^2), dd^c g=theta in the standing normalization. On B={|z|<R}, the balayage is g(R)-g(z), and equals 0 outside B. It is theta-psh: inside, u_replaced+g is the constant g(R); near the boundary it is max(g(R),g(z)), a psh function. Its MA is zero inside B and it matches u outside. Uniqueness is that of Proposition 5.17.9. For c=g(R)/2>0, u<c everywhere on B, but v(0)=g(R)>c. This does not assert that u is the envelope of an obstacle with the local gap; it disproves the specific comparison implication used in the proof.

Repair: retain a quantitative margin for the local potential. At x in U choose epsilon>0 with u(x)<f(x)-4 epsilon. Choose a coordinate neighborhood with smooth g, dd^c g=theta, and shrink concentric B compactly contained in B' compactly contained in U so that on closure B, u<=f(x)-3 epsilon, f>=f(x)-epsilon, and osc_{closure B} g<epsilon. This is possible by upper semicontinuity of u, lower semicontinuity of f, and smoothness of g; the local boundedness needed for balayage was already proved at lines 336–344. If v is the balayage, v+g is psh on B' and matches u+g on the boundary of B. The maximum principle on the relatively compact ball gives
$$
v(y)+g(y)\leq\sup_{\partial B}(u+g)
\leq f(x)-3\epsilon+\sup_{\overline B}g.
$$
Therefore v<=f(x)-2 epsilon<f on B. Outside B, v=u<=f quasi-everywhere. Thus v is an admissible competitor and v<=u; Proposition 5.17.9 gives v>=u. Equality implies the claimed MA vanishing on B. These balls cover U, and countable subcover/locality gives the conclusion.

The internal interface is Proposition 5.17.9 (source C2EEAB25, permanent 5F9E17A436E9), docs/sections/plurisubharmonic-functions--quasi-plurisubharmonic-functions/index.html, blob 8891129803a9c17d6a779d0944614e111b414a52, lines 109–120, explicitly translating by a local potential g. Its premise Proposition 5.14.21 (permanent 3EDBDD31B3F1), docs/sections/plurisubharmonic-functions--properties-of-plurisubharmonic-functions/index.html, blob e7d871122eca3eb7416ab8a993063cdc8d3987f3, lines 368–373, cites BT82 Proposition 9.1 for existence/uniqueness; this remains an unresolved external proof input in this run. The local maximum principle is the elementary psh/subharmonic maximum principle, not domination against an arbitrary constant theta-psh comparator. Proposition 5.14.22 at lines 377–391 has psh hypotheses and does not by itself justify the printed comparison. Affected dependent: Theorem 13.13.24, Step 2 lines 547–553. Replace lines 346–363 by the margin argument while retaining lemma statement and attribution. This is a conditional local proof repair, not a proof of the external balayage theorem.

## Coverage and limits

- New selected direct review of 13.13 physical lines 169–573: maximum/contact inequality, sequential and directed-net contact mass proof, envelope definition, lower-semicontinuous obstacle balayage, and the quasi-continuous obstacle truncation/approximation argument. The latter still relies on weighted capacity continuity, capacity comparison, and balayage; no entire upstream proof certification is asserted. The use of decreasing open exceptional sets at line 533 can be achieved by choosing summable initial capacities (or adjusting the harmless geometric factor). No new full-chain claim.
- Selected premise rereads 13.13 lines 78–165 and 5.17.9 / 5.14.21–22 at the exact paths above. Previously documented 13.13 lines 7–165 and 578–626 are not recounted as new.
- The 747-row coverage matrix was read, and the Chapter 13 coordinates checked against the current chapter index. Historical coverage is not fully reconciled. The rest of the existing matrix is retained.
- Other reconnaissance of previously recorded sections is not credited as new proof coverage. The excluded Demailly regularization/approximation, Bergman, weighted L2/OT, multiscale and positivity-loss programme remains deferred-by-user. No work on its completion, no source, registry, production edits, publication, builds, tests or CI. Zero full upstream certificates.
