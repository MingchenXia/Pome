# Finite-energy ray joins and exact cutoff convergence rates

Date: 2026-11-30. Production main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Audit baseline: 7f0d8f739a360a969b3fd0bdc9b13bcf1f4c9df8.

## Scope and provenance

Direct reading of the integrated page `docs/sections/geodesic-rays-in-the-space-of-potentials/index.html` (blob 52bf9e459a0dfb1c8afe79556db037450be06bb3), physical lines 646–690, 692–1315 (repeat of earlier metric-sector audit, not counted as new coverage), 1550–1943 (increasing limits, radial metric, joins, singularity rays). Selected statement interfaces in §16.5, `docs/sections/the-envelope-operators--p-envelopes--relative-full-mass-classes/index.html`, lines 643–656 (16.5.37, 3DA562555236) and 1093–1108 (16.5.53, 322796EE46DE). These are conditional deductions using the integrated premises; no transitive certificate. No historical first-visit claim. No Demailly approximation, weighted Bergman, L2, OT, multiscale or positivity-loss proof is reopened; existing deferred-by-user statuses unchanged.

## POME-FINITE-ENERGY-RAY-JOIN-EXTENSION-001

Low severity; verified conditional deduction, not a printed error. Targets Definition 17.10.85 (source 8D6024B6 / permanent F06EA26AA808), Proposition 17.10.86 (392A645A / B40B93A4363D, lines 1691–1798), Lemma 17.10.90 (0EE8CA48 / 6C6200F67BD7, lines 1803–1833).

The printed results restrict to bounded rays. They extend verbatim to the finite-energy ray space R^1, with the same radial metric comparison constant, without assuming uniformly bounded differences from the reference. Use the positive-mass model reference phi and the connected compact Kähler/big class hypotheses of line 694.

Write e for relative energy, D for radial d1. For ell,m in R^1 and T>0, let h^T be the geodesic on [0,T] with endpoints phi and max(ell_T,m_T). The latter is in E^1 by 16.5.53. Perron monotonicity gives h^T_s >= ell_s,m_s for 0<=s<=T. If T'>T, restriction and endpoint comparison give h^{T'}_s >= h^T_s on [0,T]. By convexity and 17.10.39 (FD1B5378AA06, lines 665–688), sup_X h^T_s <= s max(C_ell,C_m), uniformly in T>=s, since sup phi=0. Set h_s=sup*_{T>=s} h^T_s. For every s this belongs to E^1 by 16.5.53. On [0,S] take the increasing net T>=S; the endpoint suprema are exactly h_0 and h_S (cofinality is ordinary real-order cofinality). Proposition 17.10.77 (8066E44C / 7ADCF3A953E5, lines 1550–1586) makes h a geodesic on every such interval. Restriction gives the ray property on every finite subinterval. If L in R^1 dominates ell and m, L_T dominates max(ell_T,m_T); comparison yields L_s>=h^T_s, hence L_s>=h_s by upper semicontinuity. Thus h is their least upper bound in R^1.

At s=1, 16.5.37 and the almost-everywhere supremum statement used in 17.10.77 give e(h_1)=lim_{T→∞}e(h^T_1). Affineness 17.10.65 (0C8741A27906) and e(phi)=0 give e(h^T_1)=e(max(ell_T,m_T))/T. Consequently radial energy E_rad(h)=e(h_1) is exactly the limit of these normalized maximum energies. By 17.10.83 and the metric formula for ordered slices,
D(ell,h)+D(m,h)=lim_{T→∞}[d1(ell_T,max(ell_T,m_T))+d1(m_T,max(ell_T,m_T))]/T.
The two slice distances sum to at most I_theta(ell_T,m_T) by 17.10.47–48, and I_theta<=C_n d1, C_n=3(n+1)2^{n+2}. Passing to the finite radial limit gives
D(ell,m)<=D(ell,h)+D(m,h)<=C_n D(ell,m).
The first inequality is the radial triangle inequality. This proves the extension, including all unbounded finite-energy slices. The printed bounded version remains valid; its boundedness follows also from 16.5.53 applied with E^infinity. Proposed addition: state the R^1 version, retain the bounded specialization and all tags. Affected dependents: 17.10.87, 17.10.91; any later use of a finite-energy common upper ray can invoke the extension after its prerequisites. No claim about arbitrary rays of infinite energy.

## POME-SINGULARITY-RAY-EXACT-CUTOFF-RATE-001

Low severity; verified conditional deduction. Target Example 17.10.92 (source EE621D7C / permanent 02BD88048323, lines 1838–1943), especially equation 17.10.97 (3AD0B2D5 / 287169AF175C). The original convergence assertion is correct. The same proof actually gives an exact error and a necessary and sufficient finite-moment criterion for O(1/C) convergence.

Use phi=V_theta, u=varphi<=0 in PSH(X,theta), hence u<=V_theta. Write V=V_theta, M=int_X theta_V^n, r=V-u>=0 off the union of the pole sets; assign arbitrary values there since the measures below are non-pluripolar. Define finite positive fixed measures mu_j=<theta_u^j wedge theta_V^{n-j}>, 0<=j<=n, and mu=(sum mu_j)/(n+1). Put u_C=max(V-C,u). For C>0, all mixed masses of u_C with V equal M (same minimal singularity type). On {r<C}, locality identifies the mixed measure with mu_j; on its complement, (u_C-V)/C=-1 outside the pole sets. Thus the split on lines 1922–1931 gives the exact finite-C identity
e(u_C)/C = -M + integral_X (1-r/C)_+ dmu.
At r=C the integrand is zero, so there is no assumption that the level set has zero mass. The printed radial energy is E_rad(ell^u)=mu(X)-M. Subtracting yields
E_rad(ell^u)-e(u_C)/C = integral_X min(1,r/C) dmu.

For fixed 0<t<=C, the approximating geodesic ell^{u,C}_t is below ell^u_t by the monotone construction (lines 1859–1895; for C=t use the same endpoint comparison). Both have finite energy; e(ell^{u,C}_t)=t e(u_C)/C and e(ell^u_t)=t E_rad(ell^u). Therefore the ordered-distance identity 17.10.42 gives the precise error
d1(ell^{u,C}_t,ell^u_t) = t integral_X min(1,r/C) dmu.
It holds also at t=0 (both equal V). In particular, for 0<T<=C the supremum of the slice errors on [0,T] is exactly T times that integral.

For each fixed t>0, (C/t)d1 increases to integral_X r dmu by monotone convergence on the fixed measure, including the possibility +infinity. Thus O(C^{-1}) at one (equivalently every) fixed positive time holds if and only if integral r dmu<infinity. When finite, the exact leading coefficient is t integral r dmu (a zero coefficient is allowed). More generally for 0<p<=1, finite integral r^p dmu gives d1<=t C^{-p} integral r^p dmu, since min(1,x)<=x^p. For 0<p<1, dominated convergence even gives o(C^{-p}): C^p min(1,r/C) tends to zero for each finite r, bounded by r^p. Equivalently the error is (t/C) integral_0^C mu({r>s}) ds by Tonelli. These identities do not replace the varying measure by a limit; the split first removes that measure exactly. No assertion that a general singular potential has a finite first moment or that every ray has a universal algebraic rate.

Proposed addition after 17.10.97; retain the original radial-energy formula and attribution. Affected dependents: the convergence in 17.10.93 and any quantitative use of these particular approximants. No changes to the underlying mathematical text.

## Coverage and status

Two new conditional deductions; zero new false statements or demonstrated proof gaps, zero whole sections or complete upstream proof certificates. Compared the current TOC with the retained coverage matrix (747 coordinates). The prior metric-sector energy Lipschitz and abstract rooftop completeness findings are not repeated as new findings. No builds, tests, CI, publication, source, registry, main or tag edits.
