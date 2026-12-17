# Quadratic dependence on the forbidden dimension in an upper bound

## Original statement

For fixed $m\ge2$ and every $\varepsilon>0$, all sufficiently large $d$ admit a saturated graph with at most $(1+\varepsilon)72m^2 2^d$ edges.

## Source or original work

Morrison, Noel and Scott prove this in Theorem 1.4.

## Definitions and assumptions

For a finite simple graph with edge set $E$, a spanning edge set $F$ is saturated for a family $\mathcal C$ of forbidden edge sets if it contains none of them but adding any one missing host edge creates one. Write $\operatorname{sat}$ for the fewest edges in such an $F$. The cube $Q_d$ has binary words of length $d$ as vertices and edges between words differing in exactly one coordinate. Take all edge sets of copies of $Q_m$ in $Q_d$ as $\mathcal C$. A copy is an injective map of vertices that preserves edges.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Saturation in the Hypercube

https://web.archive.org/web/20260615233059id_/https://openproblemgarden.org/op/saturation_in_the_hypercube

File SHA-256: aedef6b6262ed8bf21410e315ec896aab5bf647105d0ead0f8c8cd32c9a0b50d

Open Problem Garden, node 60002, Discussion, published upper bound

Another open problem is to determine the saturation number of sub-hypercubes in $ Q_d $. This was first considered by Johnson and Pinto [JP] who proved that $ \text{sat}(Q_d,Q_m) = o\left(|E(Q_d)|\right) $ for fixed $ m $ and $ d\to \infty $. This upper bound was improved to $ (1+o(1))72m^2 2^d $ by Morrison, Noel and Scott [MNS]. The best known lower bound on $ \text{sat}(Q_d,Q_m) $ for fixed $ m $ and large $ d $, also due to [MNS], is $ (m-1-o(1))2^d $.
