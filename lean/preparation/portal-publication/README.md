# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Ptaszyński’s sharp upper bound on skewness minus kurtosis in a unidirectional cycle

## Original statement

    Let $N\ge 2$ be a finite cycle size and let $k=(k_1,\ldots,k_N)$ be its strictly positive forward rates. Define the ratios of the third to the first and of the fourth to the second scaled cumulants of the winding current by
    
    $$
    R_j(k)=\sum_{i=1}^N k_i^{-j},\qquad
    S(k)=\frac{3R_2(k)^2}{R_1(k)^4}-\frac{2R_3(k)}{R_1(k)^3},\qquad
    K(k)=\frac{15R_2(k)^2}{R_1(k)^4}-\frac{20R_3(k)}{R_1(k)^3}
           +\frac{6R_4(k)}{R_1(k)^2R_2(k)}.
    $$
    Prove that every such rate vector satisfies
    
    $$
    S(k)-K(k)\le B,\qquad B=\frac{3(107+51\sqrt{17})}{2048}.
    $$
    Prove also that $B$ is the least upper bound of the set of all actual values $S(k)-K(k)$ over these rate vectors and all finite cycle sizes.

## Source or original work

    Krzysztof Ptaszyński, Bounds on skewness and kurtosis of steady state currents, Phys. Rev. E 106, 024119 (2022), DOI 10.1103/PhysRevE.106.024119, arXiv:2204.08421v4. arXiv:2204.08421v4, §III E 1, p. 8, Eq. (78), upper branch, and Fig. 6. The ratios are defined in Eqs. (3)–(4) and evaluated using Appendix Eqs. (A.1)–(A.10). Ptaszyński derives the endpoint within the one-exceptional-rate family as $N\to\infty$ with $a=A/N$ and $A=(5-\sqrt{17})/4$. The Appendix describes the proposed extremal topology as numerically conjectured. The sign $S-K$ follows Eq. (78) and Fig. 6. The rounded summary in Eq. (23) reverses the order.

## Definitions and assumptions

    $N$ ranges over all natural numbers at least two. Each forward rate is a strictly positive real number, and repeated rates are allowed. The same vector $k$ supplies both ratios. The two-stage case uses an oriented cycle with one marked winding crossing.
