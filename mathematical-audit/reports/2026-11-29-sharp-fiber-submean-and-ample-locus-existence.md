# Sharp fiber submean and the ample-locus existence interface

Date: 2026-11-29. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272.
Starting audit head: 512b05f8e71a6990edf0ac556073afc64a308beb.
Scope: actual integrated reading edition; no production edits. No Demailly
approximation, Bergman/L2/extension proof-completion, or positivity-loss work.

## POME-FIBER-SUBMEAN-SHARP-GAUSSIAN-CONSTANT-001

Severity: low; status: verified deduction (strengthening, not a printed error).

Anchor: docs/sections/relative-canonical-positivity/index.html, blob
2086034ec824b4e9f54143086fda8d8f7fecd297, lines 12–35,
Lemma 10.105.1, permanent tag 7D9646B80F78, source tag 3C2C311D.

Under all the hypotheses of the printed lemma, its estimate has the following
sharp improvement. Put n=2d, s=|z-a|, v_n=pi^d/d!, and define

    G_C(r) = n v_n integral_0^r exp(-C t^2) t^(n-1) dt.

Then q(a) <= integral_{M intersect B(a,r)} q dV_M / G_C(r).
In fact the assumption that q^k is smooth for some integer k can be deleted
if the logarithmic curvature inequality on {q>0} is understood
distributionally. The constant is optimal for the full class of these
local problems. At C=0, G_0(r)=v_n r^n. For C>0 the improvement over
the printed denominator v_n r^n exp(-Cr^2) is strict.

Proof. Retain the relative closedness, no boundary, smooth complex
submanifold, a in M, and continuity and nonnegativity of q. On {q>0},
log q+C s^2 is plurisubharmonic. For every integer j>0 its maximum
with -j extends by the constant -j across {q=0}: continuity of q
makes the extension locally constant near each zero. These extended
functions are psh, including on any component where q vanishes
identically. Their exponentials are continuous psh and decrease to
w=exp(C s^2)q. Thus w is continuous nonnegative subharmonic on the
induced Kähler manifold M, also in the distributional sense. This
uses only the local maximum and convex increasing composition rules,
not global regularization.

For completeness the printed radial argument extends directly to
continuous w with distributional Delta_M w>=0. Minimality gives
Delta_M(s^2)=2n and |grad_M s|<=1. Set I(r)=integral_{s<r} w.
At every positive regular radius, test Delta_M w>=0 against smooth
nonnegative convex decreasing approximations of (r^2-s^2)_+,
with transition contained in a shrinking neighborhood of r^2
and support compact in M intersect B(a,R). For example convolve
t->(r^2-t)_+ in the real t variable with a nonnegative compactly
supported mollifier; the composition is smooth even at a.
Using Delta_M h(s^2)=2n h'(s^2)+4s^2|grad_M s|^2 h''(s^2),
the first term tends to -2n I(r). By coarea on the regular shell
the second tends to 2r integral_{s=r} w|grad_M s| dA.
Consequently 2n I(r)<=2r integral_{s=r} w|grad_M s| dA<=2r I'(r).
For regular values the derivative exists by coarea; Sard gives this
inequality almost everywhere. I is a nondecreasing distribution
function, so its possible singular derivative is nonnegative.
The distributional derivative of r^(-n) I(r) is therefore nonnegative
on (0,R), and the inequality extends to every radius by continuity
from below (I uses open balls). The smooth point a has density one,
and continuity gives lim_{r downarrow 0} r^(-n) I(r)=v_n w(a).
Thus I(t)>=v_n t^n q(a) at every t.

By the elementary identity
exp(-C s^2)=exp(-C r^2)+integral_s^r 2C t exp(-C t^2) dt
for s<r, Tonelli gives

    integral_{s<r} q
      = exp(-C r^2) I(r) + integral_0^r 2C t exp(-C t^2) I(t) dt
      >= v_n q(a) [exp(-C r^2)r^n
                    + integral_0^r 2C t^(n+1) exp(-C t^2) dt]
      = q(a) G_C(r).

No boundary atom affects the Tonelli formula: the inner integration
is in Lebesgue t and the domain is the open ball. Equality holds
for an affine complex d-plane through a and q=exp(-Cs^2), where
the curvature bound is equality and w=1. This example even
satisfies the original smooth-power hypothesis. Hence no larger
universal denominator is possible.

Proposed correction: optional strengthening of Lemma 10.105.1;
retain its permanent tag and simpler bound as a corollary.
Affected direct application: Theorem 10.105.2, lines 95–123 and
125–140, tag 81245ECD3476/source A05FA85B. The local coefficient
estimate can use G_C(r) instead; the ramification order and the
published conclusion are unchanged. Checked only its local scalar
norm identity: on a regular fiber, the adjunction form satisfies
|eta|^2=J_p^(-2), so q_u dV=J_p^2 times the normalized root density;
in the local multiplicity-m model the constant J_p^2 is
m^2 |z_1|^(2(m-1)). This gives the stated divisorial lower bound
conditional on the already constructed positive current. The
relative variation input PT2014 4.2.2/4.2.7 and the flat-twist
envelope construction are not re-proved; no certification of that
theorem as a whole.

## POME-AMPLE-LOCUS-INTERNAL-EXISTENCE-INTERFACE-001

Severity: low; status: verified conditional deduction / proposed
internal dependency replacement, not a false theorem.

Anchor: docs/sections/bott-chern-classes-and-singular-loci--smooth-equations-on-the-ample-locus/index.html,
blob ad8c9b76967bf2713e5c337cfa0febe71461aeb3, lines 7–54,
Theorem 10.20.1, permanent C4F23D785797/source 5B0AF731.
The printed text points to historical §25.10 for classical existence,
uniqueness and minimal singularities (lines 23 and 28). There is a
more precise internal route for existence of a minimal-singularity
full-mass solution and its regularity, although this does not on
its own establish uniqueness in the full-mass class.

Take the closed big representative theta and positive smooth measure
mu with mu(X)=vol(alpha)>0. By 15.16.7 (permanent B7C31259154B),
applied with f=mu/dV, there exists a normalized minimal-singularity
v and c>0 with MA_theta(v)=c mu. The smooth reference measure
dV may be any positive smooth volume form, so f is in every finite
L^p. Proposition 13.9.2 (44F242B6965F) gives the mass of any
minimal-singularity potential as vol(alpha), and thus
c vol(alpha)=vol(alpha), forcing c=1. This proves existence of
a full-mass normalized minimal-singularity solution without a
separate appeal to the historical existence result.

For regularity, 10.13.2 supplies a strict analytic barrier rho
whose polar set is the non-Kähler locus. Subtract a constant
and rescale the auxiliary Kähler form omega by a sufficiently
small positive constant so that rho<=0 and theta+dd^c rho>=omega,
as required by the exact setup of §15.13. The density
mu/omega^n remains smooth positive and L^p. Because v has
minimal singularities, v>=V_theta-C>=rho-C. The non-pluripolar
measure on the barrier complement agrees with the locally
bounded product, and the barrier complement carries the entire
measure. Corollary 15.18.50 gives smoothness and strict
theta-psh there. Since theta is closed the resulting metric
is Kähler. The same regularity argument applies to any solution
already known to have minimal singularities.

Important limits: 15.16.7 expressly asserts uniqueness only of
the scalar, not the normalized potential (line 199). Do not
substitute it for uniqueness in the whole full-mass class, or
infer that every such solution has minimal singularities without
that additional input. Retain classical uniqueness as an explicit
dependency pending independent internal identification. Do not
reopen 10.13.2's regularization premise or the regularization
premises of 15.16.7: deferred-by-user. This is an internal
conditional interface, not a complete transitive proof. Preserve
historical attribution.

Selected premise anchors at the same main:
- docs/sections/equations-with-prescribed-singularities--minimal-singularities-in-an-arbitrary-big-background/index.html,
  4805502723e87defe8ae12616a3d2d550fb8dd75, lines 63,192–207.
- docs/sections/non-pluripolar-products--maximal-mass-and-comparison/index.html,
  adbc9c739b3694725aa176e8013ac7f3077f035e, lines 7–61.
- docs/sections/bott-chern-classes-and-singular-loci--the-non-kahler-locus/index.html,
  180b31064ee7ac3e71e9d802e698573aa464337c, statement lines 29–32.
- docs/sections/equations-with-prescribed-singularities--comparison-above-a-strict-singular-barrier/index.html,
  db560c935a7d651803427b6243957ea1f957b468, lines 5–13.
- docs/sections/equations-with-prescribed-singularities--interior-smoothness-on-the-regular-locus/index.html,
  92eb0397f5c1a2fb58e2ddfbff378ffd70d95ae2, lines 7–25, 874–897,
  Corollary 15.18.50 permanent AD8A02A6088D/source A9292553.

Proposed change: cite the exact internal existence and mass
statements for this part of the argument, state the rescaling of
the auxiliary metric explicitly, and retain the separate classical
uniqueness input. The local conclusion and downstream use of
10.20.1 in §15.18 remain unchanged.

## Coverage

Whole direct conditional §10.20 (mathematical lines 7–54);
§10.105.1 whole local lemma (12–35), §10.105.2 selected local
coefficient calculation (81–145), not the external variation
proof. Both section rows were LEGACY-UNRECONCILED before this
increment; historical first-visit claims are not made. §16.17
is a smoothing/positivity-loss programme and was not pursued.
All excluded programmes remain deferred-by-user, not certified.

Two deductions, zero newly confirmed false theorems or demonstrated
proof gaps, zero full upstream certificates. No build, tests, CI,
main/source/registry/tag changes or publication.
