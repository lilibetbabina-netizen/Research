# Research notes — 2026-08-24

## Window
- Primary: 2026-08-22 → 2026-08-24 (Europe/Athens Monday run)
- Extended: 2026-08-21 arXiv submissions announced in the Monday cycle; no new arXiv submission dates appeared on 22–24 Aug, and weekend journal listings were thin

## Findings

### 1. A nearly 10¹⁴-fold lower gate-cost estimate for product-formula QCD simulation
- **Field:** physics
- **What changed:** Zohreh Davoudi and Jesse R. Stryker (arXiv:2608.21258, submitted 21 Aug) show that exponentiated Hamiltonian terms in electric-basis lattice gauge simulations need not be split into every apparent combination of ladder-operator subspaces. Their single-splitting construction removes a factor scaling as O(2^(4(Nc²−1))) from an earlier product-formula estimate. For SU(3) quantum chromodynamics, they estimate about 10⁹ fewer subevolutions per Trotter step and a nearly 10¹⁴ reduction in the T-gate cost of a second-order product-formula implementation, independent of lattice size and other simulation parameters.
- **Why it matters:** Real-time QCD is inaccessible to standard Euclidean lattice methods in many collision and nonequilibrium settings. This does not make a full QCD calculation near-term, but it removes a very large fixed overhead from one leading fault-tolerant route.
- **Confidence:** medium
- **Key source:** https://arxiv.org/abs/2608.21258

### 2. Cold-neutron search tightens limits on neutron–sterile-neutron transformation
- **Field:** physics
- **What changed:** Rogers, Broussard, Crawford, DeBeer-Schmitt, Frost and collaborators (arXiv:2608.21120, first arXiv submission 21 Aug; manuscript dated 1 Jul) sent an intense HFIR cold-neutron beam through a 6.6 T magnetic-field gradient and a cadmium absorber, looking for neutrons that transformed into sterile partners and then regenerated downstream. No excess appeared in the ³He detector. The null result tightens the exclusion on the vacuum mixing probability by about an order of magnitude for mass splittings Δm from 0.1 to 1,000 neV.
- **Why it matters:** The experiment directly narrows a baryon-number-violating dark-sector model with a laboratory neutron beam, while demonstrating a higher-flux regeneration search that can be improved further.
- **Confidence:** medium
- **Key source:** https://arxiv.org/abs/2608.21120

### 3. Pressure distinguishes multiple superconducting phases in UTe₂
- **Field:** physics
- **What changed:** Zou, Shi, Qiu, Zhang and collaborators (Nature Communications, VoR 22 Aug; DOI 10.1038/s41467-026-77045-7) use symmetry-sensitive point-contact spectroscopy on the (001) surface of UTe₂ under pressure. Andreev bound states strongly indicate that both ambient- and high-pressure order parameters retain a finite odd-kz pz-wave component; an extended Blonder–Tinkham–Klapwijk analysis distinguishes the pressure-induced phases by the relative pz versus px(y) pairing weight.
- **Why it matters:** UTe₂ is a leading spin-triplet and topological-superconductor candidate. The measurements do not uniquely settle its order parameter, but they sharply constrain the allowed pairing symmetries and supply a spectroscopic marker for its multiple superconducting phases.
- **Confidence:** high
- **Key source:** https://doi.org/10.1038/s41467-026-77045-7

### 4. Bright isolated soft-X-ray pulses compressed to 18 attoseconds
- **Field:** physics
- **What changed:** Gao, Hasan, Liang and collaborators (Nature Communications, VoR 21 Aug; DOI 10.1038/s41467-026-76827-3) use high-order harmonic generation driven by a post-compressed, industrial-grade ytterbium laser to produce isolated 18 ± 2 attosecond pulses. The source runs at 10 kHz, spans 50–320 eV across the carbon K-edge, and exceeds 10¹² photons per second near 150 eV. Angle-resolved helium streaking independently validates both electron-momentum hemispheres, while a quasi-Newton retrieval cuts reconstruction from days to under 20 minutes.
- **Why it matters:** The shortest isolated pulse experimentally characterised to date is also bright and tabletop-scale, giving spectroscopy finer access to electron motion and inner-shell dynamics on their natural timescale.
- **Confidence:** high
- **Key source:** https://doi.org/10.1038/s41467-026-76827-3

### 5. Erdős’s lower-bound conjecture for two-colour van der Waerden numbers
- **Field:** maths
- **What changed:** Marcelo Campos, Jacob Fox and Carl Schildkraut (arXiv:2608.20824, 21 Aug) prove that the two-colour van der Waerden number satisfies w(k) ≥ (1−o(1))k2^(k−1) for every positive integer k, extending Berlekamp’s 1968 prime-case construction and verifying a conjecture of Erdős. The authors disclose that an AI system produced the initial colouring and proof; the paper presents the authors’ own modified proof.
- **Why it matters:** The result supplies the first general multiplicative-k improvement over the exponential lower bound for the least interval length that forces a monochromatic k-term arithmetic progression. Because the preprint is new and has unusual proof provenance, independent checking remains important.
- **Confidence:** medium
- **Key source:** https://arxiv.org/abs/2608.20824

### 6. Sharp space-filling maps from squares to cubes
- **Field:** maths
- **What changed:** Matthew Badger and Kevin Palmer (arXiv:2608.21246, 21 Aug) construct, for every m ≥ 2, surjections from the m-dimensional unit cube onto the (m+1)-dimensional unit cube that are Hölder continuous at the dimensionally optimal exponent m/(m+1). In particular, they obtain a 2/3-Hölder space-filling map from a square onto a cube, attaining the endpoint and solving Arnold’s problem 1988–5.
- **Why it matters:** Space-filling curves showed that continuity alone can bridge dimensions; this result identifies and attains the least-distorting regularity possible for the higher-dimensional analogue.
- **Confidence:** medium
- **Key source:** https://arxiv.org/abs/2608.21246

### 7. Exact degree thresholds for perfect matchings in uniform hypergraphs
- **Field:** maths
- **What changed:** Jie Han, Hongliang Lu, Bin Wang and Feihong Yuan (arXiv:2608.21347, 21 Aug) determine the sharp minimum d-degree threshold that forces a perfect matching in every sufficiently large k-uniform hypergraph, for all fixed k ≥ 3 and 1 ≤ d ≤ k−1. Their formula shows that the larger of the known space and divisibility obstructions is always the only extremal barrier, resolving a conjecture of Treglown and Zhao and its earlier d = 1 case.
- **Why it matters:** Perfect matching in hypergraphs is computationally hard in general; an exact extremal threshold gives a complete structural answer in the dense, large-system regime.
- **Confidence:** medium
- **Key source:** https://arxiv.org/abs/2608.21347

## Discarded / out of scope
- No papers with arXiv submission dates of 22–24 Aug were available in the scanned physics or maths categories; the Monday announcement cycle exposed Friday’s 21 Aug submissions, so the window was widened explicitly rather than padded with older press coverage.
- Items already covered on 20–23 Aug, including squeezed/cat/GKP preparation, fusion CBET suppression, magnonic pairs and combs, thousand-atom tweezers, AFQMC bulk limits, and Tarski’s linear-order problem.
- **Watchlist:** Ultralow-field triplon condensation in Henmilite at 0.17 T (arXiv:2608.21316); a resolution of the Vanishing Mass Conjecture for every first-order constant-coefficient linear differential operator (arXiv:2608.20899); attosecond transient polarimetry validated in helium (arXiv:2608.20821); “magic” velocity selection for suppressing atom-interferometer systematics (arXiv:2608.21350); a primal accelerated Newton method claiming O(1/k³) global convergence with one linear solve per iteration (arXiv:2608.21359); and a classification of a broad chain-complex family of translation-invariant quantum codes in any dimension (arXiv:2608.20981).
