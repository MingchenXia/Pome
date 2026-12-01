# Rooted-tree mass bounds and arbitrary model rooftop infima

Date: 2026-12-01. Production main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Audit parent: 17e9bf10ad823fd74b388b981da6666b5ab79c2a.

## Scope and anchors

- Re-read integrated §16.23, `docs/sections/envelopes-and-model-potentials--rooftops-and-mass-inequalities/index.html`, blob e6a5d5222b356a650b3834f30f8d597efb15d052, mathematical lines 7–177. Proposition 16.23.1 (source foundations-of-pluripotential-theory:399D14C6, permanent 3499B9FD713C, lines 11–42), Proposition 16.23.2 (E9818AE3/E33C504A684F, 47–54), Lemma 16.23.4 (29AEFF78/F4294ED919CC, 102–126), Theorem 16.23.5 (578DB8C4/641CB44C78E9, 131–177).
- New selected direct reading in §16.8, `docs/sections/comparison-of-singularities--the-p-and-mathcal-i-preorders/index.html`, blob 99e301ceb84460dc9bfeff03280d517dc8890ea5, lines 588–698: Proposition 16.8.28 (sgpt:30130F48/1C6DED516857), Proposition 16.8.29 (sgpt:BD95B46E/8C181599D520), Corollary 16.8.30 (21CC5153F56F). The intervening lines 189–587 were inspected for context, not claimed as certified coverage; 16.8.9's valuative/regularization inputs are not reopened. In 16.8.28 the countable selection is of functions with the same USC envelope, not a countable cofinal set of an arbitrary index poset. The positive-mass condition in 16.8.29 is essential to the given proof.
- Contact concentration interface: Proposition 16.21.3, source 38793463, permanent 5ADA09DD223E, actual entry `docs/tag/5ADA09DD223E/index.html`, read the statement and concluding proof paragraph. This is a conditional premise, not an upstream certificate.
- Earlier 2026-11-19 finite-family rooftop report and 2026-11-13 countable normalized-model Hermitian report noted in the existing ledger/README. The new claim uses edge-specific deficits and exact mass of arbitrary model infima; it does not recount the uniform finite-family bound.

## POME-ROOFTOP-TREE-EDGE-MASS-001

Severity low; verified conditional deduction, no printed error. Suggested addition after 16.23.5; related interface 16.8.29.

Let X be compact connected Kähler, theta smooth closed and big, and M(u) the non-pluripolar top mass of a theta-psh function. Let a finite rooted tree have vertices i, root o, potentials u_i, and parent p(i) for nonroot i. Define

\[
d_i=M(\max(u_i,u_{p(i)}))-M(u_i)\geq0,\qquad
B=M(u_o)-\sum_{i\ne o}d_i.
\]

If B>0, the common rooftop r exists and M(r)>=B. Even if B<=0, the inequality holds whenever r exists. Equivalently the lower bound is the sum of vertex masses minus the sum of edge-maximum masses. One may maximize this bound over the spanning trees, equivalently minimize the total edge-maximum mass. The bound is root-independent.

Proof. Order vertices with every parent preceding its children. Starting with r_0=u_o, let r_k=P_theta(r_{k-1},u_i) on adjoining vertex i. If the current partial bound is positive, monotonicity and r_{k-1}<=u_{p(i)} give
\[
M(r_{k-1})+M(u_i)-M(\max(r_{k-1},u_i))
\geq M(r_{k-1})-d_i.
\]
The partial bound after adding i is at least B, since all edge deficits are nonnegative. Proposition 16.23.1 therefore gives a nontrivial rooftop and 16.23.5 gives M(r_k)>=M(r_{k-1})-d_i. Induct. If the final rooftop exists irrespective of B, all intermediate rooftops exist by the common-minorant property, and the same mass inequality applies without the positivity test. Associativity identifies the iterated rooftop with the simultaneous one. Since each edge maximum is at most the global maximum in the potential order, this improves or equals the older global-maximum bound.

Sharp strict improvement on P^1 with normalized Fubini–Study form of mass 1. Let g_p be the nonpositive logarithm of the squared Fubini–Study norm of a suitably scaled section of O(1) vanishing at p, so theta+dd^c g_p=delta_p. Take distinct p,q and u_1=u_2=a g_p, u_3=b g_q, with 0<a,b and a+b<1. The maximum across the distinct points is bounded and has mass 1. The tree with edges (1,2),(2,3) has bound 1-a-b, whereas the global maximum bound is 1-2a-b. The sum a g_p+b g_q is a theta-psh common minorant of mass 1-a-b. Every common minorant has Lelong numbers at least a,b at p,q, so its non-pluripolar mass in dimension one is at most 1-a-b. Thus the tree bound is exact. At a=b=2/5 it is 1/5, while the older bound is -1/5 and does not guarantee existence. No numerical experiment is needed.

## POME-ROOFTOP-ARBITRARY-MODEL-INFIMUM-MASS-001

Severity low; verified conditional deduction, not a false printed theorem. Suggested addition after 16.23.4–5 and a reference from 16.8.29.

Let (phi_i) be any nonempty family of normalized ordinary P-model potentials in the same big class, i.e. P_theta[phi_i]=phi_i. Suppose each nonempty finite subfamily has a rooftop r_F and
\[
b=\inf_{F\ \mathrm{finite,\ nonempty}} M(r_F)>0.
\]
Then the simultaneous rooftop r is a normalized model, and exactly M(r)=b. In particular, if an arbitrary rooted tree on the index set has finite parent-paths to its root and M(phi_o)-sum_{i ne o}d_i>0, the conclusion applies, with that lower bound for M(r). The nonnegative sum over arbitrary indices means the supremum of finite partial sums.

Proof. Finite rooftops are models by repeated application of 16.23.2; every r_F is nonpositive and has maximum zero (also follows from positive mass and 16.21.3). The nonempty closed zero sets have the finite intersection property since r_{F union G}<=r_F,r_G. Compactness gives a common point x. The pointwise decreasing directed infimum r=inf_F r_F is upper semicontinuous and r(x)=0. To verify it is theta-psh without a cofinal-sequence assumption, for each rational c cover the open set {r<c} by the open sets {r_F<c}. A countable subcover exists by second countability. Take the countably many selected F from all rational c, adjoining any fixed finite set if necessary. Their successive finite unions G_j give a decreasing sequence r_{G_j} with precisely the same pointwise infimum r. (A finite selection can be repeated.) This sequence cannot collapse identically to minus infinity, so the usual decreasing-limit theorem gives r theta-psh. For every i, r<=r_{ {i} }=phi_i. Conversely a theta-psh common minorant lies below every r_F and hence below r. It follows that r is the simultaneous rooftop. By monotonicity P_theta[r]<=P_theta[phi_i]=phi_i for every i, hence P_theta[r]<=r; r<=0 makes r a competitor for its own P-envelope. Thus r is a model. Each mu_{r_{G_j}} is carried by its zero set by 16.21.3; Lemma 16.23.4 applied to this sequence gives
\[
b\leq\limsup_j M(r_{G_j})\leq \mu_r(\{r=0\})\leq M(r).
\]
Monotonicity gives M(r)<=M(r_F) for every F and hence equality. This is not a general decreasing continuity theorem for non-pluripolar mass.

For the tree corollary, every finite F lies in a finite rooted connected subtree (include its finitely many parent paths). The preceding tree bound gives a rooftop of that subtree of mass at least the positive global bound. It is a common minorant for F, so r_F exists and has at least this mass. Apply the result. No separability of the index set or countable cofinality assumed.

Normalization cannot be deleted: constant potentials -j have all finite rooftop masses equal to the full volume, but no simultaneous minorant. This illustrates the scope, not a new counterexample to a printed theorem. The earlier countable Hermitian model FIP result is not recounted as new; here the exact mass identity uses zero-contact semicontinuity in the closed big setting, with an arbitrary family and edge-specific bound.

## Remaining dependencies and status

Conditional on printed mass monotonicity, rooftop existence and contact concentration, decreasing psh limits, and Lemma 16.23.4 (including bounded weighted Bedford–Taylor convergence). The original theorem statements and permanent tags remain unchanged. The regularization/positivity-loss programme, dedicated Bergman, L2, OT and multiscale-atlas programme remain deferred-by-user. No new false theorem or proven gap, no transitive certification, no build/test/CI or production edits. §16.23 is a re-review, not newly first-covered. §16.8 lines 588–698 constitute newly recorded selected coverage; no whole-section claim.
