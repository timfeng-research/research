# Integral absolute purity for the motivic sphere

Mengzhudong Feng (Instanton AI) and Haoran Yin (University of Illinois Urbana-Champaign) give a proof of Déglise’s integral absolute purity conjecture for the motivic sphere **assuming strict log resolution of singularities**. Their two working drafts, both released December 7, 2026, divide the argument at the prime 2. Paper I identifies the remaining obstruction in mixed characteristic (0, 2). Paper II proves the η-completeness result that removes it. [History of the conjecture and the two papers](https://www.timfeng.com/research/absolute-purity-motivic-sphere)

## What the two papers prove together

Let $i\colon Z\hookrightarrow X$ be a closed immersion of regular Noetherian schemes, with normal bundle $N_i$. Under the resolution hypothesis below, the canonical map

$$
\mathrm{Th}(-N_i)\otimes i^*\mathbf{1}_X \longrightarrow i^!\mathbf{1}_X
$$

is an equivalence in $\mathrm{SH}(Z)$. Here $\mathbf{1}_X$ is the integral motivic sphere spectrum. The result identifies its exceptional inverse image along $Z$ with the twist by the negative normal bundle, retaining the information at every prime. [Paper II, Corollary 6.4](https://www.timfeng.com/research/motivic-moore-specialization#corollary-6-4)

Déglise formulated sphere purity for regular closed pairs in Conjecture B. The rational case was established by Déglise, Fasel, Jin and Khan. The integral statement above also covers mixed-characteristic pairs while retaining the residue-prime information. [Déglise, Conjecture B](https://arxiv.org/pdf/1111.4203#page=22) · [Absolute purity for the rational sphere](https://arxiv.org/abs/2005.10147)

## Which resolution hypothesis is used?

Let $P$ be an integral excellent Noetherian scheme and $B$ a nowhere dense closed subset containing its singular locus. Suppose each positive-characteristic residue field on $B$ is F-finite (finite over its subfield of $p$th powers in characteristic $p$). The authors assume there is a projective birational morphism $Y\to P$, an isomorphism off $B$, with $Y$ regular and the reduced inverse image of $B$ a strict normal-crossings divisor. [Paper I, Hypothesis 1.1](https://www.timfeng.com/research/motivic-absolute-purity#hypothesis-1-1)

The authors trace this assumption to Theorem A and Definition 2.1.4 in §2 of the anonymous Resolution Lean overview. Bhargav Bhatt and János Kollár reported that the Lean code compiled and cautioned that its LLM-generated exposition might differ from the formal statements. Both purity manuscripts use the geometric statement above as a hypothesis. [Release notice](https://www.math.ias.edu/~bhatt/resolutions/) · [Resolution Lean overview, §2](https://www.math.ias.edu/~bhatt/resolutions/overview.pdf#page=17)

## How to read the proof across the two papers

1. **Paper I proves purity away from the remaining case.** Starting with integral motivic cohomology, Feng and Yin prove sphere purity after inverting 2 and integral sphere purity outside mixed characteristic (0, 2). [Paper I, Theorem B](https://www.timfeng.com/research/motivic-absolute-purity/paper-v1.pdf#page=2)
2. **Paper I gives a criterion at 2.** Over the integers localized at 2, Proposition 9.3 reduces sphere purity to η-completeness of the mod-2 Moore spectrum on regular, flat, quasi-projective models of finite type whose reduced special fiber has strict normal crossings. The criterion includes models with empty special fiber. [Paper I, Proposition 9.3](https://www.timfeng.com/research/motivic-absolute-purity#proposition-9-3)
3. **Paper II verifies the criterion.** Using the characteristic-2 resolution input, Theorem 6.3 proves that the η-tower of the mod-2 Moore spectrum has zero inverse limit on every separated finite-type scheme over the integers localized at 2. This includes every model in Proposition 9.3. Corollary 6.4 combines the two papers to obtain integral purity for every regular Noetherian closed pair under strict log resolution. [Paper II, Theorem 6.3](https://www.timfeng.com/research/motivic-moore-specialization#theorem-6-3) · [Paper II, Corollary 6.4](https://www.timfeng.com/research/motivic-moore-specialization#corollary-6-4)

## Cite the two working drafts

1. Mengzhudong Feng and Haoran Yin. *Integral motivic cohomology and the absolute purity conjecture for the sphere*. Working draft, v1, December 7, 2026. [Versioned release and manuscript](https://github.com/timfeng-research/motivic-absolute-purity/releases/tag/v1) · [Citation metadata](https://github.com/timfeng-research/motivic-absolute-purity/blob/v1/CITATION.cff)
2. Mengzhudong Feng and Haoran Yin. *Specialization of the mod-2 motivic Moore spectrum in mixed characteristic (0,2) and absolute purity*. Working draft, v1, December 7, 2026. [Versioned release and manuscript](https://github.com/timfeng-research/motivic-moore-specialization/releases/tag/v1) · [Citation metadata](https://github.com/timfeng-research/motivic-moore-specialization/blob/v1/CITATION.cff)

Contact Mengzhudong Feng at [research@timfeng.com](mailto:research@timfeng.com) or Haoran Yin at [hy42@illinois.edu](mailto:hy42@illinois.edu)
