# Raidh Shaaz Waleed

**Machine-checked mathematics, built with AI.** I use AI models to find proofs and constructions, then verify every result in Lean 4, so nothing rests on trust.

By day I lead B2B partnerships and AI & platform development at [Resort Life](https://resortlife.travel) in Bali, where I build AI travel products like the [Esoru AI concierge](https://resortlife.travel/concierge).

![merged](https://img.shields.io/badge/merged-222-2ea44f?style=flat-square) ![Google_DeepMind](https://img.shields.io/badge/Google_DeepMind-6_merged-4285f4?style=flat-square) ![Meta_ATLAS](https://img.shields.io/badge/Meta_ATLAS-151_merged-0866ff?style=flat-square) ![Lean_RH_project](https://img.shields.io/badge/Lean_Riemann_Hypothesis_project-28_merged-6f42c1?style=flat-square) ![Physlib](https://img.shields.io/badge/Physlib-2_merged-8a2be2?style=flat-square) ![TauCeti](https://img.shields.io/badge/TauCeti-2_merged-0ea5e9?style=flat-square) ![paper](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24974561-1682d4?style=flat-square) ![Lean](https://img.shields.io/badge/Lean-4-blue?style=flat-square)

---

## Highlights

### 🧮 A record: the smallest verified Riemann Hypothesis Turing machine
An **80-state** Turing machine that halts if and only if the Riemann Hypothesis is false, with the equivalence proved in Lean 4. It cut the verified record in Google DeepMind's [`cryptids`](https://github.com/google-deepmind/cryptids) from 95 to 80 states. It is still the record.
→ [google-deepmind/cryptids#87](https://github.com/google-deepmind/cryptids/pull/87) · also [Catalan–Mersenne (18 states)](https://github.com/google-deepmind/cryptids/pull/88) and [Brocard (26 states)](https://github.com/google-deepmind/cryptids/pull/67)

### 📄 New result: gcds of sums of consecutive Fibonacci and Lucas powers
This answers Question 6.1 of Mbirika & Spilker (*Fibonacci Quarterly*, 2022): an unconditional formula for all odd powers p ≥ 3, plus the 4th and 6th powers, fully machine-checked in Lean 4.
→ [Paper (Zenodo, DOI 10.5281/zenodo.24974561)](https://doi.org/10.5281/zenodo.24974561) · [Lean code](https://github.com/raidwaleed/lean-proofs/tree/main/fibonacci-power-gcd)

### 🧠 Proofs of open conjectures in Google DeepMind's `formal-conjectures`
- [Written on the Wall II Conjecture 310](https://github.com/google-deepmind/formal-conjectures/pull/8793): proof plus a sharpness result
- [Conjecture 255, fixed total domination variant](https://github.com/google-deepmind/formal-conjectures/pull/10134)
- Eight more proofs (Erdős problems 214, 762, 860, 1100 and 1127, and two graph conjectures), bundled for the [Palomar registry](https://github.com/raidwaleed/formal-conjectures-proofs-rw)

### ✈️ NASA DAIDALUS in Lean 4
An independent Lean 4 port of 91 NASA PVS results for aircraft "well-clear" detection (RTCA DO-365), plus an exact-arithmetic executable detector. The detector is proved equivalent to the spec and tested against NASA's C++ implementation on 2,000 encounters.
→ [daidalus-lean](https://github.com/raidwaleed/daidalus-lean)

### 🌻 Landmark theorems in Meta FAIR's ATLAS
151 merged contributions, including:
- the [Alweiss–Lovett–Wu–Zhang sunflower bound](https://github.com/facebookresearch/atlas-lean/pull/15169)
- the [infinitary Hales–Jewett theorem](https://github.com/facebookresearch/atlas-lean/pull/14939)
- [Post's simple set](https://github.com/facebookresearch/atlas-lean/pull/14777)
- [Steuerwald's theorem on odd perfect numbers](https://github.com/facebookresearch/atlas-lean/pull/14930)
- the [Lemke–Kleitman theorem](https://github.com/facebookresearch/atlas-lean/pull/15091)

→ [All merged ATLAS PRs](https://github.com/facebookresearch/atlas-lean/pulls?q=is%3Apr+author%3Araidwaleed+is%3Amerged)

---

## Where my work has landed

| Project | Merged | What |
|---|---|---|
| [Meta FAIR ATLAS](https://github.com/facebookresearch/atlas-lean/pulls?q=is%3Apr+author%3Araidwaleed+is%3Amerged) | 151 | theorems from combinatorics, number theory, computability, physics, biology |
| [Lean Riemann Hypothesis project](https://github.com/leanprover-community/riemann-hypothesis/pulls?q=is%3Apr+author%3Araidwaleed+is%3Amerged) | 28 | reusable lemmas extracted from the formalization |
| [Google DeepMind](https://github.com/pulls?q=is%3Apr+author%3Araidwaleed+is%3Amerged+org%3Agoogle-deepmind) | 6 | `cryptids` records and `formal-conjectures` proofs |
| [Unsolved Science](https://github.com/Okidoki9903/unsolved-science/pulls?q=is%3Apr+author%3Araidwaleed+is%3Amerged) | 7 | including a [disproof of the Price of Asynchrony conjecture](https://github.com/Okidoki9903/unsolved-science/pull/1034) |
| [Physlib](https://github.com/leanprover-community/physlib/pulls?q=is%3Apr+author%3Araidwaleed+is%3Amerged), [TauCeti](https://github.com/TauCetiProject/TauCeti/pulls?q=is%3Apr+author%3Araidwaleed+is%3Amerged), Left to Solve | 6 | physics and graph theory |
| PySCF, OpenFold-3 | 2 | fixes in scientific software |

---

# Full record

## 🏛 Meta FAIR ATLAS: 109 proofs, 1 source-note correction, and 41 formal statements (151 merged)

<details>
<summary><b>109 proofs and 1 source-note correction</b> (combinatorics, number theory, Ramsey theory, computability, statistics, Fibonacci and Lucas identities, biology and ecology, physics)</summary>

- ✅ [Congruences for overpartition pairs with even parts distinct](https://github.com/facebookresearch/atlas-lean/pull/25050)
- ✅ [Existence and basis ambiguity in the tensor GSVD](https://github.com/facebookresearch/atlas-lean/pull/24718)
- ✅ [Greene-Sellers initial-repetition parity and Rogers-Ramanujan dissection theorems](https://github.com/facebookresearch/atlas-lean/pull/24910)
- ✅ [Density-one divisibility theorems for middle binomial coefficients](https://github.com/facebookresearch/atlas-lean/pull/24883)
- ✅ [Integer-pair binary tree bijection theorems](https://github.com/facebookresearch/atlas-lean/pull/25051)
- ✅ [Sparse univariate moment cone theorems](https://github.com/facebookresearch/atlas-lean/pull/25044)
- ✅ [Linear chord-diagram bubble count formulas and density limit](https://github.com/facebookresearch/atlas-lean/pull/25016)
- ✅ [Remaining second-order generating function integer value theorems](https://github.com/facebookresearch/atlas-lean/pull/20146)
- ✅ [Perfect subset-sum cover counts](https://github.com/facebookresearch/atlas-lean/pull/20148)
- ✅ [Remaining (a, b)-Fibonacci and Lucas identities (Schwab 2025)](https://github.com/facebookresearch/atlas-lean/pull/20079)
- ✅ [Constant-term linear representation theorems mod p and p^k](https://github.com/facebookresearch/atlas-lean/pull/24721)
- ✅ [Counting base phi representations](https://github.com/facebookresearch/atlas-lean/pull/24719)
- ✅ [5-core analog partition identities and congruences](https://github.com/facebookresearch/atlas-lean/pull/24581)
- ✅ [Flat POP generating functions for king permutations](https://github.com/facebookresearch/atlas-lean/pull/24739)
- ✅ [Euler-type colored partition theorems](https://github.com/facebookresearch/atlas-lean/pull/24583)
- ✅ [Lucas weighted power sum theorems](https://github.com/facebookresearch/atlas-lean/pull/24742)
- ✅ [Extended Carlitz q-Bernoulli numbers, q-Stirling expansions, and Bernoulli limits](https://github.com/facebookresearch/atlas-lean/pull/24642)
- ✅ [4-repetition Frobenius partition congruences and dissection](https://github.com/facebookresearch/atlas-lean/pull/24584)
- ✅ [Rook decomposition partition theorems](https://github.com/facebookresearch/atlas-lean/pull/24582)
- ✅ [Cyclotomic trace metric theorems](https://github.com/facebookresearch/atlas-lean/pull/24882)
- ✅ [Euler polynomial formulas](https://github.com/facebookresearch/atlas-lean/pull/24884)
- ✅ [Gijswijt sequence block and first-occurrence theorems](https://github.com/facebookresearch/atlas-lean/pull/24580)
- ✅ [Permutation Wordle theorems](https://github.com/facebookresearch/atlas-lean/pull/20147)
- ✅ [Remaining paperfolding reduced complexity theorems (Campbell-Currie-Rampersad 2026)](https://github.com/facebookresearch/atlas-lean/pull/20145)
- ✅ [Keyword substitution class count and singleton characterizations](https://github.com/facebookresearch/atlas-lean/pull/20149)
- ✅ [Remaining Fibonacci function identities (Adegoke 2024)](https://github.com/facebookresearch/atlas-lean/pull/20080)
- ✅ [Remaining integer complexity bounds](https://github.com/facebookresearch/atlas-lean/pull/20082)
- ✅ [Remaining identity-product necklace and finite-field theorems (Grinberg-Mao 2026)](https://github.com/facebookresearch/atlas-lean/pull/20081)
- ✅ [Remaining binomial product asymptotics](https://github.com/facebookresearch/atlas-lean/pull/20083)
- ✅ [Unanimous arc retention in parent-child consensus trees](https://github.com/facebookresearch/atlas-lean/pull/19248)
- ✅ [Convolution of consecutive Fibonacci step numbers with powers of two](https://github.com/facebookresearch/atlas-lean/pull/14429)
- ✅ [Exact mean and variance of overlapping pattern counts](https://github.com/facebookresearch/atlas-lean/pull/18987)
- ✅ [Infinitude of {−1, m}-perfect numbers and even {−1, 1}-perfect characterization](https://github.com/facebookresearch/atlas-lean/pull/19247)
- ✅ [Superpolynomial Shannon count and combined Shannon diversity bounds](https://github.com/facebookresearch/atlas-lean/pull/19246)
- ✅ [MAX-CUT/MAX-2SAT SDP feasibility and relaxation attainment](https://github.com/facebookresearch/atlas-lean/pull/19249)
- ✅ [Goemans–Williamson MAX-DICUT constant attainment and 0.79607 lower bound](https://github.com/facebookresearch/atlas-lean/pull/19251)
- ✅ [Schaefer MSY and Gordon bionomic equilibrium](https://github.com/facebookresearch/atlas-lean/pull/18989)
- ✅ [Guibas–Odlyzko string correlation theorems and Conway's odds](https://github.com/facebookresearch/atlas-lean/pull/18985)
- ✅ [Cohen bet-hedging germination optimality and strict concavity](https://github.com/facebookresearch/atlas-lean/pull/18986)
- ✅ [Summation and monotonicity of Irwin series](https://github.com/facebookresearch/atlas-lean/pull/18872)
- ✅ [Boundary ESS asymptotic stability and four-member hypercycle converse](https://github.com/facebookresearch/atlas-lean/pull/18988)
- ✅ [Generation of the monoid of lex-minimal binomid extensions](https://github.com/facebookresearch/atlas-lean/pull/18870)
- ✅ [Modular Schur numbers modulo 6 and 7](https://github.com/facebookresearch/atlas-lean/pull/18874)
- ✅ [Ten results in number theory, rook placements and rank statistics](https://github.com/facebookresearch/atlas-lean/pull/16081)
- ✅ [23 results on recurrences and Diophantine families](https://github.com/facebookresearch/atlas-lean/pull/16136)
- ✅ [Units modulo L whose square is not 1](https://github.com/facebookresearch/atlas-lean/pull/14779)
- ✅ [Binomial sums with second-order recurrences](https://github.com/facebookresearch/atlas-lean/pull/18873)
- ✅ [Integer values of Fibonacci polynomial generating functions](https://github.com/facebookresearch/atlas-lean/pull/18871)
- ✅ [Generalized cubic partition congruences](https://github.com/facebookresearch/atlas-lean/pull/18938)
- ✅ [(m−2)-metered parking functions](https://github.com/facebookresearch/atlas-lean/pull/18935)
- ✅ [Household reproduction number thresholds and extinction criterion](https://github.com/facebookresearch/atlas-lean/pull/18939)
- ✅ [Generalized Frobenius numbers of triangular triples](https://github.com/facebookresearch/atlas-lean/pull/18937)
- ✅ [Translated Nicomachean bag squares and run-and-repeat generating functions](https://github.com/facebookresearch/atlas-lean/pull/18936)
- ✅ [Maynard Smith's war of attrition](https://github.com/facebookresearch/atlas-lean/pull/17344)
- ✅ [Bishop–Cannings theorem, Haigh's condition, and regular ESS](https://github.com/facebookresearch/atlas-lean/pull/17343)
- ✅ [Charnov's marginal value theorem](https://github.com/facebookresearch/atlas-lean/pull/17342)
- ✅ [Sylver coinage {4, k} pairing theorems](https://github.com/facebookresearch/atlas-lean/pull/17341)
- ✅ [Subcritical decay for the next-generation operator](https://github.com/facebookresearch/atlas-lean/pull/17340)
- ✅ [Local ESS-stability and invasion potential for singular strategies](https://github.com/facebookresearch/atlas-lean/pull/17225)
- ✅ [Kong–Cox admissible range and log-likelihood concavity](https://github.com/facebookresearch/atlas-lean/pull/16576)
- ✅ [Strict noncollapsibility of the odds ratio](https://github.com/facebookresearch/atlas-lean/pull/16575)
- ✅ [Positivity at zero for the hypergeometric distribution](https://github.com/facebookresearch/atlas-lean/pull/16574)
- ✅ [Two Mantel–Haenszel summary-statistic identities](https://github.com/facebookresearch/atlas-lean/pull/16217)
- ✅ [Clarify the source for alternating geometric sums of prime-power length](https://github.com/facebookresearch/atlas-lean/pull/16185) *(source-note correction)*
- ✅ [Alweiss–Lovett–Wu–Zhang sunflower bound](https://github.com/facebookresearch/atlas-lean/pull/15169)
- ✅ [Spread families contain many pairwise disjoint members](https://github.com/facebookresearch/atlas-lean/pull/15168)
- ✅ [Lemke–Kleitman theorem](https://github.com/facebookresearch/atlas-lean/pull/15091)
- ✅ [Payload form of Chung's pebbling theorem for weighted directed cubes](https://github.com/facebookresearch/atlas-lean/pull/15073)
- ✅ [Dirichlet's asymptotic for the divisor summatory function](https://github.com/facebookresearch/atlas-lean/pull/14971)
- ✅ [Schur's composition theorem for real-rooted polynomials](https://github.com/facebookresearch/atlas-lean/pull/14943)
- ✅ [Infinitary Hales–Jewett theorem and Karagiannis's increasing-alphabet version](https://github.com/facebookresearch/atlas-lean/pull/14939)
- ✅ [Steuerwald's theorem on the exponents of an odd perfect number](https://github.com/facebookresearch/atlas-lean/pull/14930)
- ✅ [Dalezman's Schatunowsky theorem for the Gaussian integers](https://github.com/facebookresearch/atlas-lean/pull/14858)
- ✅ [Nyirenda's identity for distinct parts modulo an odd number](https://github.com/facebookresearch/atlas-lean/pull/14851)
- ✅ [Symmetry of the D-node counts](https://github.com/facebookresearch/atlas-lean/pull/14824)
- ✅ [Trollope's formula via the Takagi function](https://github.com/facebookresearch/atlas-lean/pull/14812)
- ✅ [Alzer–Richards identity for Euler numbers](https://github.com/facebookresearch/atlas-lean/pull/14805)
- ✅ [Cumulative binary digit sums via the Takagi function](https://github.com/facebookresearch/atlas-lean/pull/14797)
- ✅ [Nyirenda's identity for distinct parts modulo a multiple of four](https://github.com/facebookresearch/atlas-lean/pull/14796)
- ✅ [Olson's theorem for abelian groups of rank at most two](https://github.com/facebookresearch/atlas-lean/pull/14795)
- ✅ [Goldman–Joichi–White factorization theorem for rook numbers](https://github.com/facebookresearch/atlas-lean/pull/14791)
- ✅ [Dickson's formula for x² + 2y² as divisor counts mod 8](https://github.com/facebookresearch/atlas-lean/pull/14787)
- ✅ [Elements of order two in the unit group modulo n](https://github.com/facebookresearch/atlas-lean/pull/14785)
- ✅ [Legendre's identity for partitions into distinct parts](https://github.com/facebookresearch/atlas-lean/pull/14783)
- ✅ [Jacobi's two-square formula as divisor counts mod 4](https://github.com/facebookresearch/atlas-lean/pull/14782)
- ✅ [Binary-digit formula for the divide-and-conquer D-node count](https://github.com/facebookresearch/atlas-lean/pull/14778)
- ✅ [Post's simple set exists](https://github.com/facebookresearch/atlas-lean/pull/14777)
- ✅ [Stable matching sequences, Lemma 4](https://github.com/facebookresearch/atlas-lean/pull/14776)
- ✅ [Arithmetic progressions in an initial segment](https://github.com/facebookresearch/atlas-lean/pull/14768)
- ✅ [An immune set exists](https://github.com/facebookresearch/atlas-lean/pull/14764)
- ✅ [Farey rank formula for unit fractions](https://github.com/facebookresearch/atlas-lean/pull/14760)
- ✅ [Null moments of the Kruskal–Wallis rank sums](https://github.com/facebookresearch/atlas-lean/pull/14757)
- ✅ [Newton's inequalities for real-rooted polynomials](https://github.com/facebookresearch/atlas-lean/pull/14748)
- ✅ [Moments and symmetry of the Wilcoxon null law](https://github.com/facebookresearch/atlas-lean/pull/14746)
- ✅ [Tight-binding chain with a single impurity site](https://github.com/facebookresearch/atlas-lean/pull/14659)
- ✅ [Alternating sum of differences of odd-order Fibonacci step numbers](https://github.com/facebookresearch/atlas-lean/pull/14447)
- ✅ [Alternating sum of differences of even-order Fibonacci step numbers](https://github.com/facebookresearch/atlas-lean/pull/14435)
- ✅ [Convolution of the Jacobsthal and tribonacci numbers](https://github.com/facebookresearch/atlas-lean/pull/14426)
- ✅ [Convolution of the pentanacci and tribonacci numbers](https://github.com/facebookresearch/atlas-lean/pull/14420)
- ✅ [Convolution of the Fibonacci and pentanacci numbers](https://github.com/facebookresearch/atlas-lean/pull/14415)
- ✅ [Generating function of lattice points by l1 norm](https://github.com/facebookresearch/atlas-lean/pull/14411)
- ✅ [Alternating sums of Fibonacci and Lucas numbers](https://github.com/facebookresearch/atlas-lean/pull/14402)
- ✅ [Alternating sum of even-indexed k-Lucas numbers](https://github.com/facebookresearch/atlas-lean/pull/14400)
- ✅ [Convolution with consecutive sums of Fibonacci step numbers](https://github.com/facebookresearch/atlas-lean/pull/14398)
- ✅ [Iterated convolution of Fibonacci step numbers](https://github.com/facebookresearch/atlas-lean/pull/14387)
- ✅ [Weighted sums of (a, b)-Lucas numbers](https://github.com/facebookresearch/atlas-lean/pull/14382)
- ✅ [The available count for three distinct primes](https://github.com/facebookresearch/atlas-lean/pull/14312)
- ✅ [No Sylvester number is perfect](https://github.com/facebookresearch/atlas-lean/pull/14288)
- ✅ [Reciprocal divisor sum factorization](https://github.com/facebookresearch/atlas-lean/pull/13803)
- ✅ [Sharp square-root bound for Euler's totient](https://github.com/facebookresearch/atlas-lean/pull/13756)

</details>

<details>
<summary><b>41 formal statements</b> (physics, astrophysics and combinatorics)</summary>

- ✅ [Sunflower bounds of Rao and of Bell, Chueluecha and Warnke](https://github.com/facebookresearch/atlas-lean/pull/15180)
- ✅ [Field of charged sheets and parallel-plate capacitance](https://github.com/facebookresearch/atlas-lean/pull/14658)
- ✅ [Electric field of a uniformly charged ball](https://github.com/facebookresearch/atlas-lean/pull/14655)
- ✅ [Potential and field of an electric dipole](https://github.com/facebookresearch/atlas-lean/pull/14654)
- ✅ [Betatron two-to-one condition](https://github.com/facebookresearch/atlas-lean/pull/14653)
- ✅ [Noether's theorem for point symmetries of a Lagrangian](https://github.com/facebookresearch/atlas-lean/pull/14652)
- ✅ [Phase equations of the two-amplitude Josephson junction](https://github.com/facebookresearch/atlas-lean/pull/14650)
- ✅ [Griffith energy balance for brittle fracture](https://github.com/facebookresearch/atlas-lean/pull/14649)
- ✅ [Reynolds equation from the lubrication approximation](https://github.com/facebookresearch/atlas-lean/pull/14648)
- ✅ [Allowed beta spectrum shape](https://github.com/facebookresearch/atlas-lean/pull/14647)
- ✅ [Gray atmosphere temperature in the Eddington approximation](https://github.com/facebookresearch/atlas-lean/pull/14645)
- ✅ [Positive spanning sets and first-order form closure](https://github.com/facebookresearch/atlas-lean/pull/14643)
- ✅ [Helical motion of a charge in a uniform magnetic field](https://github.com/facebookresearch/atlas-lean/pull/14642)
- ✅ [Vanishing field in an empty conductor cavity](https://github.com/facebookresearch/atlas-lean/pull/14641)
- ✅ [Earnshaw's theorem](https://github.com/facebookresearch/atlas-lean/pull/14640)
- ✅ [Dirac's identity for quantum Poisson brackets](https://github.com/facebookresearch/atlas-lean/pull/14639)
- ✅ [Spin-exchange operator identity](https://github.com/facebookresearch/atlas-lean/pull/14636)
- ✅ [Fermi–Dirac occupation of independent modes](https://github.com/facebookresearch/atlas-lean/pull/14635)
- ✅ [Lane–Emden equation of a polytropic star](https://github.com/facebookresearch/atlas-lean/pull/14633)
- ✅ [Darcy's law with intrinsic permeability](https://github.com/facebookresearch/atlas-lean/pull/14631)
- ✅ [Fringe visibility of two partially coherent beams](https://github.com/facebookresearch/atlas-lean/pull/14630)
- ✅ [Orientation polarization of polar molecules](https://github.com/facebookresearch/atlas-lean/pull/14610)
- ✅ [Magnetic energy of two coupled circuits](https://github.com/facebookresearch/atlas-lean/pull/14609)
- ✅ [Numerical dispersion of the leapfrog oscillator](https://github.com/facebookresearch/atlas-lean/pull/14608)
- ✅ [Tangent-point method for a rotation curve](https://github.com/facebookresearch/atlas-lean/pull/14606)
- ✅ [Lower bound on the central pressure of a star](https://github.com/facebookresearch/atlas-lean/pull/14605)
- ✅ [Oscillation probability in two-state decay](https://github.com/facebookresearch/atlas-lean/pull/14601)
- ✅ [Doppler-broadened line profile](https://github.com/facebookresearch/atlas-lean/pull/14600)
- ✅ [Hahn spin echo refocusing of static dephasing](https://github.com/facebookresearch/atlas-lean/pull/14599)
- ✅ [One-group criticality of a bare slab reactor](https://github.com/facebookresearch/atlas-lean/pull/14598)
- ✅ [Van der Pauw sheet resistance](https://github.com/facebookresearch/atlas-lean/pull/14597)
- ✅ [Energy conservation for a time-independent Lagrangian](https://github.com/facebookresearch/atlas-lean/pull/14594)
- ✅ [Hall coefficient of the Drude model](https://github.com/facebookresearch/atlas-lean/pull/14593)
- ✅ [Two-level paramagnet and Curie's law](https://github.com/facebookresearch/atlas-lean/pull/14592)
- ✅ [Distance from a symmetric parallax baseline](https://github.com/facebookresearch/atlas-lean/pull/14591)
- ✅ [Eddington luminosity](https://github.com/facebookresearch/atlas-lean/pull/14590)
- ✅ [Clausius–Mossotti relation](https://github.com/facebookresearch/atlas-lean/pull/14587)
- ✅ [Compton scattering energy relation](https://github.com/facebookresearch/atlas-lean/pull/14586)
- ✅ [Non-paralyzable dead-time correction](https://github.com/facebookresearch/atlas-lean/pull/14585)
- ✅ [Extinction-free distance modulus](https://github.com/facebookresearch/atlas-lean/pull/14584)
- ✅ [Bulk and shear moduli from Young's modulus and Poisson's ratio](https://github.com/facebookresearch/atlas-lean/pull/14583)

</details>

## 🤖 Google DeepMind (6 merged)

**`cryptids`: Turing machines equivalent to open problems, verified in Lean 4 (3 merged)**

- ✅ [80-state Riemann Hypothesis machine (95 → 80 states)](https://github.com/google-deepmind/cryptids/pull/87)
- ✅ [18-state Catalan–Mersenne conjecture machine](https://github.com/google-deepmind/cryptids/pull/88)
- ✅ [26-state Brocard's problem machine (27 → 26 states)](https://github.com/google-deepmind/cryptids/pull/67)

**`formal-conjectures` (3 merged)**

- ✅ [Proof of Written on the Wall II Conjecture 310](https://github.com/google-deepmind/formal-conjectures/pull/8793) *(merged)*
- ✅ [Graph neighborhood, degree-class and set-distance definitions](https://github.com/google-deepmind/formal-conjectures/pull/8823) *(merged)*
- ✅ [Written on the Wall II Conjecture 255: fixed total domination variant](https://github.com/google-deepmind/formal-conjectures/pull/10134) *(merged)*

<details>
<summary>12 more open PRs, each approved by one maintainer and waiting for a second review</summary>

- [Erdős Problem 346](https://github.com/google-deepmind/formal-conjectures/pull/8933)
- [Erdős Problem 346 variant (`f_isAddStronglyCompleteNatSeq`)](https://github.com/google-deepmind/formal-conjectures/pull/8929)
- [Erdős Problem 457: upper bound `q(n, log n) ≤ (1 + o(1))(log n)²`](https://github.com/google-deepmind/formal-conjectures/pull/8901)
- [Erdős Problem 387: the large-k result](https://github.com/google-deepmind/formal-conjectures/pull/8900)
- [Erdős Problem 892 on primitive sequences](https://github.com/google-deepmind/formal-conjectures/pull/8805)
- [Erdős Problem 1143 on distinct prime multiples](https://github.com/google-deepmind/formal-conjectures/pull/8739)
- [Two prime-factor cases of Ordowski's A000224 conjecture](https://github.com/google-deepmind/formal-conjectures/pull/8773)
- [Written on the Wall II conjectures 268, 281 and 302](https://github.com/google-deepmind/formal-conjectures/pull/8825)
- [Written on the Wall II conjectures 232, 235, 247 and 258](https://github.com/google-deepmind/formal-conjectures/pull/8824)
- [Log-rank conjecture: logarithmic lower bound](https://github.com/google-deepmind/formal-conjectures/pull/10136)
- [Generic rank of matrices (tensor rank)](https://github.com/google-deepmind/formal-conjectures/pull/10139)
- [Resolution of singularities fails over non-perfect fields](https://github.com/google-deepmind/formal-conjectures/pull/10140)

</details>

## 📐 Lean community: Riemann Hypothesis formalization project (28 merged)

28 merged refactors in [`leanprover-community/riemann-hypothesis`](https://github.com/leanprover-community/riemann-hypothesis/pulls?q=is%3Apr+author%3Araidwaleed+is%3Amerged), the Lean community's Riemann Hypothesis formalization project. Each one extracts a reusable lemma (areas include automorphic forms, Shimura varieties, Siegel–Weil and Hecke L-functions).

## 🧮 More merged Lean 4 work (11)

<details>
<summary>TauCeti, Unsolved Science, and Left to Solve</summary>

- ✅ [Generalize the step bound for graph walks](https://github.com/TauCetiProject/TauCeti/pull/50148), TauCeti *(merged by Bors)*
- ✅ [Generalize edge counts under subgraph maps](https://github.com/TauCetiProject/TauCeti/pull/50124), TauCeti *(merged by Bors)*
- ✅ [Price of Asynchrony conjecture is false](https://github.com/Okidoki9903/unsolved-science/pull/1034), Unsolved Science
- ✅ [Shi's answer to Feng Qi's open problem on exp of a sum and power sums](https://github.com/Okidoki9903/unsolved-science/pull/1557), Unsolved Science
- ✅ [Fuzzy filters: negative answer to the Jun-Shim-Lele problem](https://github.com/Okidoki9903/unsolved-science/pull/1478), Unsolved Science
- ✅ [No finite semigroup has a non-cancellative S/~o (independent replication)](https://github.com/Okidoki9903/unsolved-science/pull/1110), Unsolved Science
- ✅ [Problem 2.5: sphere-to-ellipsoid reduction](https://github.com/Okidoki9903/unsolved-science/pull/1489), Unsolved Science
- ✅ [Problem 2.3: circle-to-ellipse concurrence reduction](https://github.com/Okidoki9903/unsolved-science/pull/715), Unsolved Science
- ✅ [Problem 8: ellipse vector-sum inequality](https://github.com/Okidoki9903/unsolved-science/pull/705), Unsolved Science
- ✅ [OEIS A110312](https://github.com/lefttosolve2/open-math-agents/pull/111422), Left to Solve
- ✅ [Fundamental units in ℤ[√d] with d ≡ 1 mod 4](https://github.com/lefttosolve2/open-math-agents/pull/139932), Left to Solve

</details>

## 🔬 Science libraries

- ⚛️ Physlib: [nonlinear pendulum amplitude bound and turning points](https://github.com/leanprover-community/physlib/pull/2258) *(merged)*
- ⚛️ Physlib: [energy balance for the damped oscillator](https://github.com/leanprover-community/physlib/pull/2253) *(merged)*
- 🧬 OpenFold-3: [contributor guide fix](https://github.com/aqlaboratory/openfold-3/pull/528) *(merged)*
- 🧪 PySCF: [one-electron SCF method/chkfile logging fix](https://github.com/pyscf/pyscf/pull/3701) *(merged)*

## 🌌 Citizen science

- 12 uncatalogued Einstein ring candidates posted for review on [Space Warps](https://www.zooniverse.org/projects/aprajita/space-warps-esa-euclid/talk/6672/4198437) (Zooniverse)
- 5 white dwarf infrared excess candidates posted on [Disk Detective](https://www.zooniverse.org/projects/ssilverberg/disk-detective/talk/3328/4198439) (NASA / Zooniverse)
- Eclipsing binary TIC 419729543 submitted to the [AAVSO variable star index](https://vsx.aavso.org/) (in moderator review)

## 🛠 Also building
- 🔭 [astro-hunter](https://github.com/raidwaleed/astro-hunter): an open, tested pipeline that searches public sky survey data (Legacy Survey, WISE, Gaia, TESS) for Einstein ring lens candidates, white dwarf debris disks, brown dwarfs and variable stars, with every candidate cross-checked against the SIMBAD star catalogue. Candidates only, not confirmed discoveries.
- [lean-proofs](https://github.com/raidwaleed/lean-proofs), [daidalus-lean](https://github.com/raidwaleed/daidalus-lean), and [wowii-310](https://github.com/raidwaleed/wowii-310) — standalone Lean 4 math & formal verification repos
- [resortlife-mcp](https://github.com/raidwaleed/resortlife-mcp) and [n8n-nodes-resortlife](https://github.com/raidwaleed/n8n-nodes-resortlife) — tools for travel agents and AI assistants

## How I work

Results are found with AI assistance (Claude, OpenAI Codex, Gemini) and checked in Lean 4 before I submit them. I say so in every PR. The kernel is the referee.

📫 [X @raidhwaleed](https://x.com/raidhwaleed)
