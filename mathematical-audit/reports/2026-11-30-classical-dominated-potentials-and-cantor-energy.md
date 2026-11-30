# Classical dominated potentials and lacunary Cantor energy

Date: 2026-11-30. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272.
Integrated path: `docs/sections/potentials-energy-and-capacity/index.html`, blob 4962a7cd576a64cb47fa0955dcc80cf87c3da9d1. Source: foundations-of-pluripotential-theory.

Scope: direct selected physical lines 242–546 (new relative to the matrix's 21–241 check); not a whole-section or upstream certificate. Lusin approximation, nearest-point potential comparison, compact decomposition, polar localization, Cantor coding, ball Green function and its sign, flux, capacity monotonicity and strong subadditivity inspected. Internal cited premises (Radon regularity, fundamental potential, subharmonic comparison, Poisson integral, Choquet lemma, etc.) are not re-certified. No excluded Demailly programme was reopened. No builds, tests, CI, registry, source or production changes.

## POME-CLASSICAL-DOMINATED-POTENTIAL-UNIFORM-NET-001

Low / verified conditional deduction; not a printed theorem error. Theorem 4.1.10, source 878C027A, permanent 872A6887585B, lines 260–300, particularly 275–299.

Let K be compact in R^d (d>=2), and let mu be a finite positive measure on K with finite continuous fundamental potential E_d*mu on R^d. If a net of finite positive measures 0<=nu_i<=mu converges weakly on K to nu, then E_d*nu_i converges to E_d*nu uniformly on every compact subset of R^d. This also shows equicontinuity of the entire dominated family on each compact set. No sequential compactness is needed.

Proof. The limit is dominated by mu, since integration of every nonnegative continuous test function preserves the inequality and finite Radon measures are regular. Fix a compact set S of spatial test points; choose a real M bounding E_d on S-K, with M>=0, and set H(x,y)=M-E_d(x-y)>=0 (infinite on the diagonal). For positive integers N put H_N=min(H,N). This is continuous jointly on S x K, including the diagonal, as E_d tends to minus infinity at the origin. The functions int H_N(x,y)dmu(y) are continuous and increase pointwise to M mu(K)-E_d*mu(x), a finite continuous function. Dini's compactness argument (increasing open sets on which the error is < epsilon cover S) gives uniform convergence. Set r_N=sup_{x in S} int(H-H_N)(x,y)dmu(y); thus r_N ->0.

For every dominated measure the omitted tail is at most r_N, so its potential is finite continuous on S as a uniform limit of continuous truncated potentials. For fixed N the family H_N(x,.) is compact in C(K) in the sup norm: the map from compact S to C(K) is continuous by joint uniform continuity. Cover it by a finite sup-norm epsilon net of test functions. Weak convergence of nu_i on those finitely many tests and the uniform bound mu(K) on the masses imply uniform convergence of the truncated integrals for x in S, for arbitrary directed nets. The full difference of the H integrals is at most the truncated difference plus 2r_N. The constant terms M nu_i(K) converge as well. The same joint uniform continuity and uniform tails give equicontinuity.

The continuity hypothesis is also necessary if one asks that all dominated potentials be finite continuous: take nu=mu. In particular every component mu_j of the compact decomposition in 4.1.10(2) has the asserted compact-uniform stability. This does not claim the full series converges uniformly when E_d*mu is only finite mu-a.e. Proposed optional corollary after 4.1.10; no modification of historical attribution or theorem required. Downstream 4.1.17 can use the existing continuous components unchanged.

## POME-CLASSICAL-LACUNARY-CANTOR-ENERGY-THRESHOLD-001

Low / verified conditional deduction; not a printed theorem error. Proposition 4.1.12, source 0189C6BD, permanent EBEA4A14BCD2, lines 333–364; polarity equivalence Theorem 4.1.17, permanent 5B4ACD7E054D, lines 487–515.

The printed example has a_j=exp(-4^j). More generally let 0<a_1<=1/4 and 0<a_{j+1}<=a_j/4 for every j. Put K={sum epsilon_j a_j : epsilon_j in {0,1}}, and let mu be its fair Bernoulli coding measure. Then the following dichotomy is exact:
* if sum_{j>=1} 2^{-j} log(1/a_j)<infinity, the logarithmic potential of mu is finite continuous on all of C, mu has finite logarithmic energy, and K is nonpolar;
* if the sum diverges, the logarithmic potential is minus infinity at every point of K, the energy is infinite and K is polar.

Proof. The tails R_j=sum_{k>j}a_k satisfy R_j<=a_j/3. Thus if x,y have first distinct digit j, (2/3)a_j<=|x-y|<=(4/3)a_j. The coding is continuous and injective by these estimates and compactness of the binary product, as in the printed proof. For fixed x in K, the set of y with first distinct digit j is a cylinder of Bernoulli mass 2^{-j}. The excluded singleton {x} has zero mass. Consequently on each such cylinder log|x-y|^2 differs from 2log a_j by at most the absolute constant C=2 max(log(3/2),log(4/3)). Since diam K<=1/3, all logarithmic integrands are nonpositive. Countable additivity/Tonelli gives, uniformly in x, the extended-value comparison
  -2 sum_j 2^{-j}log(1/a_j)-C <= p(x) <= -2 sum_j 2^{-j}log(1/a_j)+C
in the finite case, and p(x)=-infinity in the divergent case.

For continuity in the finite case, on K the near-diagonal tail restricted to first j>N is bounded in absolute integral by 2 sum_{j>N}2^{-j}log(1/a_j)+C 2^{-N}. For |x-y| < (2/3)a_N the first distinct digit must be >N, so the singular-kernel truncation error tends to zero uniformly in x in K. Hence p|K is the uniform limit of continuous truncated potentials. Apply 4.1.10(1) (E_2=p/(4pi)) at all points of K, and ordinary uniform kernel continuity off K. Finite energy follows by integrating the bounded potential over K; 4.1.17 yields nonpolarity. In the divergent case p is a nontrivial locally integrable subharmonic fundamental potential by the same premise as 4.1.12, and K is contained in its pole locus (indeed equality, since the potential is finite off K). This establishes polarity and infinite energy. Example a_j=exp(-c b^j), c>0, b>1, satisfies the ratio condition if c is sufficiently large, and the threshold is exactly b=2. This provides nonpolar Cantor sets of Hausdorff dimension zero when 1<b<2: the 2^k cylinders have diam<= (4/3)a_{k+1}, and the sum of their diameter^s tends to zero for every s>0. No claim that Hausdorff dimension zero alone implies polarity. The original b=4 example is preserved.

Proposed optional extension after 4.1.12, with 4.1.17 cited for the nonpolar direction. No affected theorem is refuted.

## Coverage and classification

One selected direct current section, two new conditional deductions, no confirmed printed theorem error or demonstrated gap, no fully verified upstream chains. Historical first visit is not asserted. The 747 section coordinates in the durable matrix match the current integrated table of contents, with no duplicates. All excluded programmes remain deferred-by-user, not resolved.
