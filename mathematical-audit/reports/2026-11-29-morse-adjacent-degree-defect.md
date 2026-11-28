# Holomorphic Morse inequalities: adjacent-degree defect and repeated equation displays

Date: 2026-11-29. Production main: `b6933b772f41b45918f7e25ed1afbbb1fd892272`. Starting audit head: `5ef7a329871f0d1fa67ae7ace085ce1cc2341e0a`. Scope: ordinary smooth Hermitian Dolbeault spectral theory and finite-complex algebra; no Demailly approximation/regularization, dedicated Bergman, L2/OT, atlas or positivity-loss work. All excluded programmes remain deferred-by-user.

## Direct review and dependencies

* `docs/sections/dolbeault-spectral-asymptotics/index.html`, blob `8ebaf0d0f3d1254997b019f0a66e8e9848367335`, entire mathematical lines 7–119: Lemma 10.95.2 (source 023C015F, permanent 0EAC1C0027AB), Theorem 10.95.5 (source C1E122A4, permanent 151C621E620C). The gauge removes the constant and symmetric linear connection terms; with A=-alpha x dy the commutator of T=(nabla_x+i nabla_y)/2 and its adjoint is k alpha/2, giving the printed sign of V_J. The frozen connection error squared after division by k is O(k l_k^4+k^-1), and metric variation costs O(l_k^2) times the frozen energy plus norm. With l_k=k^-1/3 and the printed Young parameter all errors vanish. The IMS localization cost k^-1(eta_k l_k)^-2=k^-1/4 with eta_k=k^-1/24. Inner disjoint cubes and the outer isometric partition give the Riesz squeeze; continuity of the model Riesz density and uniform local mass bounds justify the two successive limits in the difference quotients. Strict versus non-strict counts agree in the normalized limit at differentiability points, not at arbitrary atoms.
* `docs/sections/holomorphic-morse-inequalities/index.html`, blob `704bff3556692ef4068fce494ac0ee156a227b4f`, entire mathematical lines 7–44: Theorem 10.96.1 (source 4762DBCB, permanent 778548FB8A37). Finite spectral complexes are stable under differential and adjoint; positive eigenvalues have contracting homotopies. In the model, V_J is bounded above by sum |alpha_j|, with equality exactly for the negative index set on the nondegenerate locus. Zero magnetic pairs have diffuse spectral density, so contribute no atom at the bottom. The volume factor is (2pi)^-n product alpha_j, with the printed orientation sign. First k tends to infinity at an admissible positive t, then t decreases to zero. No index theorem is needed for this deduction.
* Selected repeat dependency `docs/sections/magnetic-models-and-spectral-localization/index.html`, blob `ee89de7d23cc96a8546c736ac7d068546b126f3a`, lines 49–110: 2.24.6 (source 2FD17158, permanent 0F14CB3D46F3), 2.24.8 (source 7DBC83A8, permanent C554004EA447). The constant-field model includes zero fields and uniform shape/energy bounds, exactly as required in 10.95.5. This is a dependency recheck, not a new whole-section visit. Hodge inputs 10.46.1 and 10.46.6 are identified at statement anchors 11 and 153 in `docs/sections/hodge-theory-curvature-and-compact-vanishing--compact-hodge-theory-and-analytic-duality/index.html`, blob `b7001303a35ddd5c91f40e81cfc93523e8d6b8ab`; no complete upstream proof-chain certification.

## POME-MORSE-ADJACENT-DEGREE-DEFECT-001

Severity low; status **verified conditional deduction**, not a printed theorem error. Hypotheses exactly those of 10.95.1 and 10.96.1: compact Hermitian complex n-manifold, smooth Hermitian holomorphic line L, fixed Hermitian holomorphic bundle F of rank r. Use h_k^q and I_q as defined at 10.96 lines 7–13. Set I_-1=I_(n+1)=0.

For each q,

    max(0,I_q-I_(q-1)-I_(q+1))
      <= liminf k^(-n) h_k^q
      <= limsup k^(-n) h_k^q <= I_q.

In particular whenever both adjacent curvature-index integrals vanish, k^(-n) h_k^q converges to I_q, even if some nonadjacent integrals are positive. No curvature nondegeneracy everywhere or Kähler assumption is needed. This is not a claim of exact vanishing at finite k.

Proof: weak inequalities imply boundedness of the finite vector (k^-n h_k^j) and nonnegative deficits delta_j=I_j-H_j along every convergent subsequence with limit H. Strong inequalities (10.96.3) imply

    a_(q+1) = sum_(j=0)^q (-1)^(q-j) delta_j >= 0.

Set a_0=0. Euler equality (10.96.4) yields a_(n+1)=0. Subtract successive prefix formulas to obtain the unique decomposition

    delta_j=a_j+a_(j+1),  a_j>=0.

In particular a_q<=delta_(q-1)<=I_(q-1), and a_(q+1)<=delta_(q+1)<=I_(q+1), using endpoint zeros when necessary. Thus delta_q<=I_(q-1)+I_(q+1), and also delta_q<=I_q by H_q>=0. Every cluster vector obeys these bounds; boundedness in finite dimension gives the asserted full liminf and limsup. Equivalently the printed weak and strong inequalities and Euler equality impose exactly the nonnegative adjacent-rank defect cone with H>=0: conversely any such decomposition gives all these algebraic constraints. This does not characterize geometrically realizable curvature/cohomology data.

The lower bound is optimal from these algebraic constraints alone. At fixed I, take all a's zero except possibly a_q and a_(q+1); choose them with 0<=a_q<=I_(q-1), 0<=a_(q+1)<=I_(q+1) (endpoint terms forced zero), and sum min(I_q,I_(q-1)+I_(q+1)). All deficits then lie between 0 and their I_j. The resulting vector attains the lower bound; it can even be modeled by finite abstract complexes with differential ranks floor(k^n a_j) and cohomology dimensions floor(k^n H_j), using direct sums of two-term identity complexes and zero-differential summands. This proves only algebraic sharpness, not sharpness for holomorphic bundles. Proposed addition: corollary after 10.96.1. Affected dependents: any application of the holomorphic Morse inequalities that uses leading cohomology growth; no existing theorem invalidated. Dependence on 10.95.5 and its upstream inputs remains conditional.

## POME-MORSE-REPEATED-EQUATION-DISPLAY-001

Severity low; status **genuine duplication (display only)**. At 10.96 line 20, the strong inequality and Euler equality already occur in the theorem's align environment, labeled 10.96.3 and 10.96.4. Line 44 repeats both exact formulas in standalone reading chunks with permanent tags D6DA1926A1BC (source BE49D869) and 8AE70D2D36EE (source 7C37CBC7), respectively. They have identical hypotheses and conclusions, not alternative versions. Both occurrences contain the same reader equation numbers; the standalone text also nests align within aligned. This is a source-HTML observation, not a browser-tested rendering failure. Proposed correction: associate both existing permanent equation tags and their source anchors with the theorem's corresponding displayed lines and suppress the duplicate visible formula only after verifying cross-reference and numbering preservation. No mathematical error and no automatic edit to registry or main. Any links to those equation tags must remain valid.

## Coverage and limitations

Two whole direct conditional sections (10.95, 10.96); selected repeat dependency 2.24 and statement-level Hodge anchors. Historical first visits not asserted; both chapter-10 matrix rows were legacy-unreconciled. No new false theorem, demonstrated mathematical proof gap, or complete upstream certificate. One optional deduction and one duplicate display. No tests, builds, CI, website publication or production edits.
