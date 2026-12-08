# Topological Zero-Mode Chain Reader for Catalytically Metallized Neonatal Sepsis Immunostrips

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Diagnostics](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=diagnostics)

---

### Why We Invented This Technology
Newborns in low- and middle-income countries are dying of sepsis: published estimates range from about 230,000 deaths a year (Global Burden of Disease-based) to 400,000-700,000 (Center for Global Development, which counts the first 90 days of life), or roughly 630 to 1,900 babies a day from 1.3 to 6.3 million cases. The only confirmatory test, blood culture, takes 24-72 hours, needs a lab and more blood than a sick newborn can easily give, and confirmed infection in just 18% of neonates treated for suspected sepsis in LMIC units. With no point-of-care test in wide use, clinicians rely on clinical judgement, so some babies are treated too late while many uninfected babies get broad-spectrum antibiotics that fuel resistance. Existing biomarker and PCR assays fall short on equipment, power and cold-storage needs, and modelling suggests a rapid triage test could avert 28,000-41,000 deaths a year across four high-burden regions and cut hospital sepsis costs by 17-43%.

### The Innovation
## Abstract
This is a heel-prick immunostrip and battery reader in which the diagnostic call is the topological phase of an electrical chain. Each strip lane carries a test zone and a reference zone whose conductances are written by nanoparticle-catalysed, autocatalytic metal deposition. The reader wires these zone pairs as the alternating couplings of a Su-Schrieffer-Heeger (SSH) chain and synthesises its zero mode. The end at which that mode localises equals the sign of a weighted log-ratio score over interleukin-6 (IL-6), procalcitonin (PCT) and C-reactive protein (CRP). The decision is self-referenced and needs no stored calibration, enzymes, optics or cold chain. The design target is an answer in about 20 minutes from ≤100 µL of blood. Clinical accuracy is unproven.

## Background & Prior Work
Blood culture is slow and insensitive in neonates. Neonatal bacteraemia is often reported at about 1–10 CFU/mL or lower, so 100 µL holds on average ≤1 organism. Even at 10 CFU/mL, Poisson statistics leave e⁻¹ ≈ 37% of samples empty, so no direct pathogen test on this volume can reach 90% sensitivity. Host-response proteins are therefore the only sound analyte class. IL-6 rises early, PCT at intermediate times and CRP late, and neonatal PCT needs age-in-hours cutoffs (Chiesa et al., 1998).

Lateral-flow assays with silver or gold enhancement are established but read optically. Electrical reading of nanoparticle-catalysed silver bridges dates to Park, Taton and Mirkin (2002). Topological sensors exist: the non-Hermitian topological ohmmeter ([arXiv:2308.11367](https://arxiv.org/pdf/2308.11367)) measures one resistor, and SSH photonic biosensors ([arXiv:2408.04944](https://arxiv.org/pdf/2408.04944)) shift one optical resonance. None makes every coupling of the chain an immunoassay zone, or uses the chain's topological phase as a multi-marker classifier.

## Competitive Landscape & Strategic Edge
Incumbents are benchtop or handheld quantitative readers for single markers, visual CRP and PCT cassettes, and emerging host-response panels. Each depends on optical readers with stored lot calibration curves, refrigerated enzyme reagents, or a single marker with a narrow diagnostic time window. The blind spot is that catalytic signal amplification drifts strongly with ambient temperature, development time and reagent age. Absolute readouts therefore fail in hot clinics without controls. Meanwhile, topological-sensor research treats topology as a way to magnify one perturbation, not as a way to compute a decision. This design makes the cutoff a symmetry point (test conductance equals reference conductance) and the decision an integer invariant. Catalyst drift then cancels, provided the two zones in each lane are matched.

## Core Concept
**Principle.** Consider an SSH chain with A sites 1…N+1 and B sites 1…N. Its intracell couplings are t1ₙ and its intercell couplings are t2ₙ. Its zero mode lives only on A sites and obeys ψₙ₊₁ = −(t1ₙ/t2ₙ)·ψₙ. Hence |ψ_{N+1}/ψ₁| = exp(S), with S = Σₙ ln(t1ₙ/t2ₙ). The mode sits at the right edge if S > 0 and the left edge if S < 0. For disordered chains this is the known topological transition at ⟨ln t1⟩ = ⟨ln t2⟩ (Mondragon-Shem et al., 2014).

The invention assigns t1ₙ = G_T,n, the conductance of a test zone, and t2ₙ = G_R,n, the conductance of the co-located reference zone. With n_k cells for marker k, S = Σ_k n_k·ln(G_T,k/G_R,k). This is a log-linear multi-marker classifier with integer weights set by cell count. The topological phase is the classifier output.

**Strip.** The strip takes 60–100 µL of capillary blood onto a plasma-separation membrane. An estimated 25–35 µL of plasma enters a radial manifold feeding 8–9 lanes of about 3 µL each. Each lane contains:
- **Conjugate:** dried detection antibody on 20–40 nm Pd or Au@Pd nanoparticles in a trehalose/sucrose glass.
- **Test zone:** capture antibody.
- **Reference zone:** immobilised antigen at a lot-set density, which captures free conjugate through the same antibody–antigen bond and so shares its temperature dependence.
- **Electrodes:** each zone lies in the gap of an electrode pair (laser-ablated gold or carbon on PET, 10–50 µm gap, 2 mm wide), the roll-to-roll format of glucose strips.

Reference density is set so that G_T = G_R at the clinical cutoff. Starting cutoffs come from the ranges typical in the literature and must be fixed by clinical study: IL-6 about 30–100 pg/mL, PCT 0.5–2 ng/mL age-adjusted, CRP about 10 mg/L. A suggested allocation is three IL-6 lanes, three PCT lanes and two or three CRP lanes. CRP is abundant and hook-prone, so it uses a competitive format with the two zone roles swapped in the wiring.

**Catalytic transduction.** After a blister-released chase wash, two dry pads rehydrate into an electroless developer. One pad holds the metal salt (silver acetate, HAuCl₄ or copper tartrate) and the other the reductant (hydroquinone, hydroxylamine or dimethylamine borane). A ppm-level bath stabiliser borrowed from electroless plating, such as 2,2′-bipyridyl or a thiourea-class agent, poisons sub-critical self-nuclei. Captured nanoparticles seed autocatalytic growth for 4–8 minutes until deposits bridge the gap. Conductance rises from the electrolyte baseline (about 10⁻⁵ S, estimate) to 10⁻³–10⁻¹ S (estimate).

Both zones in a lane share geometry, developer, temperature and time, so they share one monotone transduction function g. Therefore G_T = G_R exactly when the captured label amounts are equal, whatever the shape of g. The threshold survives Arrhenius drift and percolation nonlinearity. Only the weights away from threshold are distorted.

**Reader (primary embodiment, sublattice-nulled chain).** Each B node is the inverting input of an op-amp, which holds V_B = 0. This is the defining property of the zero mode. The op-amp output is the next A node. The test zone is the input element and the reference zone is the feedback element, so V_{n+1} = −(G_T,n/G_R,n)·V_n. Stated plainly, this is the unidirectional non-Hermitian limit of the SSH chain, and electrically it is a cascade of ratio stages.

Design values (estimates):
1. Excitation is a 1 kHz sine with V₁ ≈ 0.3 mV rms. Node amplitudes are soft-limited to ≤300 mV to avoid faradaic stripping of deposits.
2. Fixed series and parallel clamp resistors on each zone bound the stage gain to [0.5, 2.5]. A failed zone then casts a bounded vote. The asymmetric bounds bias the rule towards sensitivity.
3. Cells are interleaved by marker so that partial products stay within range. Saturation at the limiter is a valid positive.
4. One bias stage has a fixed resistor ratio chosen by a four-position postnatal-age switch (<12 h, 12–36 h, 36–72 h, >72 h). It multiplies by e^b for the PCT nomogram.
5. A synchronous detector compares |V_{N+1}| with |V₁| through a window comparator. Above e^{+δ} the red lamp shows (treat or refer). Below e^{−δ} the green lamp shows. In between, amber means retest in 6–12 hours.
6. In a validity pass, fixed resistors replace the test zones. The product must then show that every reference zone developed, or the result is void.

Nine stages need three quad op-amps, one comparator IC and two AA cells. A microcontroller is optional and may emulate the chain digitally; that variant is disclosed too.

**Optional embodiment (passive reciprocal SSH, higher risk).** The A-sublattice zero mode survives exactly whenever the A-site on-site admittance is uniform, regardless of B-site loading. With capacitive couplings this holds if C_T + C_R is constant per lane. Label conservation between bound and free conjugate would supply this constant, given a linear transduction. One candidate is the length of a metallized bar in distance-format lanes over insulated rails, resonated near 1–13.56 MHz at ω₀ = [L(C_T+C_R+C_g)]^(−1/2). A purely resistive passive version is impossible, because positive real couplings cannot cancel the on-site admittance. The risks are that the wet electrolyte also bridges the rails, so a dry read or low-conductivity wash is needed, and that linear metallized-length transduction is unverified.

## Physics & Logical Feasibility
The zero-mode recursion is exact linear algebra. The op-amp realisation is ordinary feedback. At 1 kHz with 1 MHz gain-bandwidth parts, the per-stage ratio error is about 0.3% (estimate). Metallic bridges conduct electronically, so 1 kHz reading avoids double-layer artefacts, and the bridge exceeds the parallel electrolyte path by an estimated two to four orders of magnitude. With a 10 Hz detection bandwidth, amplifier noise sits below 0.1 µV against signals of about 1 µV or more (estimate).

The demanding case is IL-6. At 30 pg/mL, 3 µL holds about 3×10⁶ molecules. Captured over a 2 mm × 20 µm gap, that gives of order 10 seeds/µm² (estimate). These must grow to bridge the gap, which is why narrow gaps and nucleation poisoning are specified. The timing budget is 6–8 minutes of flow, 2 minutes of wash, 4–8 minutes of development and seconds to read, for 15–20 minutes in total (estimate). Critical assumption: paired zones develop identically.

## Implementation Readiness & Key Constraints
- **Months 0–6:** single-lane electrode strips; a metallization dose-response for IL-6, PCT and CRP in spiked plasma; and a stabiliser screen for background bridging at 15–40 °C.
- **Months 6–12:** multi-lane manifold, dry-reagent stability at 40 °C and 75% RH, and a nine-stage reader with clamps.
- **Months 12–24:** cutoff and weight setting on banked neonatal samples, then prospective multi-site validation against culture plus clinical adjudication.

Dependencies are antibody pairs with ambient-stable drying, electrode gap tolerance, plasma yield from high-haematocrit neonatal blood, and matched fluid arrival at the paired zones. Estimated cost through validation is USD 15–40 million, far below the ceiling.

## Utility & Purpose
The device addresses the rule-in and rule-out decision for suspected neonatal sepsis where no laboratory exists. It tells a health worker whether to start antibiotics and refer now, or to observe and retest. Beneficiaries are newborns in primary clinics and district hospitals, the nurses and community health workers who must decide without culture, and antimicrobial stewardship programmes burdened by empirical over-treatment. Operation is: apply blood, close the lid, set the age switch, read a lamp. The strip contains no enzymes and the reader no optics, which suits storage and use without cold chain or mains power.

## Potential Applications & Impact
The same chain architecture serves any decision defined by several biomarkers relative to cutoffs. Examples are bacterial versus viral fever in children, maternal sepsis, cardiac rule-out panels, and veterinary or food-safety screens. Changing the lane chemistry and the cell counts reprograms the classifier without firmware.

For topological-circuit research this is a concrete use beyond sensitivity enhancement. Chemical measurements program the couplings and the topological phase is read as a decision. For catalysis, it brings electroless-plating stabiliser chemistry into immunoassay signal generation. Open publication of the pairing rule (cutoff at coupling equality), the clamped-vote chain and the digital emulation should keep a broad design space free for low-cost manufacturers.

## Market/Adoption Feasibility (If Applicable)
The strip uses glucose-strip electrode manufacturing, standard conjugate and striping lines, and commodity salts. Estimated cost of goods is USD 1–2 per strip. The reader is a handful of analog ICs with an estimated bill of materials under USD 15, and is reusable for thousands of tests. Barriers are regulatory clearance as a multi-marker in vitro diagnostic, WHO prequalification, antibody supply and clinical-evidence generation. Enablers are existing IL-6, PCT and CRP antibody pairs, global-health procurement channels, and the absence of software calibration in the primary embodiment. That absence simplifies verification, although a logging microcontroller may be wanted for surveillance programmes.

## Risk & Counterarguments
- **Sensitivity ceiling:** host markers may not deliver ≥90% sensitivity with acceptable specificity in the first hours of life. The amber retest band mitigates this but does not solve it.
- **Sparse seeding:** metallization bridging at IL-6 seed densities may be unreliable or dominated by self-nucleation.
- **Zone mismatch:** reference and test zones may develop unequally if flow differs.
- **Obviousness:** the active chain is functionally a cascade of ratio amplifiers, and a multiplexed digital reader can compute the same statistic. The contribution is the mapping and self-referenced architecture, not new circuit physics.
- **Passive embodiment:** it is unverified.
- **Clinical harm:** false negatives are dangerous, so labelling must keep clinical danger signs as an override.

## Open Questions & Future Research Directions
- Which reference-zone chemistry best tracks test-zone kinetics across 15–40 °C?
- What gap width and stabiliser concentration give the best bridging yield at single-digit seed densities?
- Should the weights be integer cell counts or tuned clamp asymmetries, and how should either be learned from neonatal cohorts?
- Do added markers such as presepsin, serum amyloid A or IP-10 improve early-onset performance?
- Can label conservation and a linear capacitive transduction make the passive resonant chain practical, perhaps read by NFC?
- Does a reciprocal chain with partial non-reciprocity give useful analog gain without the saturation limits?
- Can strips be multiplexed by lane substitution for regional pathogen ecology?

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is the non-Hermitian topological ohmmeter ([arXiv:2308.11367](https://arxiv.org/pdf/2308.11367)), which senses one resistance, and the non-Hermitian sensing work reviewed in [arXiv:2502.18563](https://arxiv.org/pdf/2502.18563). Also close are topological photonic biosensors ([arXiv:2408.04944](https://arxiv.org/pdf/2408.04944); [Frontiers 2025](https://www.frontiersin.org/journals/bioengineering-and-biotechnology/articles/10.3389/fbioe.2025.1732804/full)) and electrical reading of silver-enhanced nanoparticles (Park et al., 2002). Three things are new:
- every chain coupling is a catalytically metallized test or reference immunozone;
- the cutoff is placed at the topological transition, where test and reference conductance are equal;
- the zero-mode localisation edge is used as a clamped, age-biased multi-marker classifier.

My three searches found no immunoassay-programmed topological circuit. That is limited evidence, not proof of absence.

## References & Prior Art Checks
From recall:
- Su, Schrieffer and Heeger, Phys. Rev. Lett. 42, 1698 (1979).
- Lee et al., "Topolectrical circuits", Commun. Phys. 1, 39 (2018).
- Mondragon-Shem et al., Phys. Rev. Lett. 113, 046802 (2014).
- Budich and Bergholtz, Phys. Rev. Lett. 125, 180403 (2020).
- Park, Taton and Mirkin, Science 295, 1503 (2002).
- Chiesa et al., Clin. Infect. Dis. 26, 664 (1998).

**Prior art searched:**
1. Query: "topolectrical circuit biosensor SSH edge state immunoassay biomarker detection". Results used:
   - [arXiv:2408.04944](https://arxiv.org/pdf/2408.04944)
   - [arXiv:2402.05261](https://arxiv.org/pdf/2402.05261)
   - [Frontiers 2025 topological edge-state albumin sensor](https://www.frontiersin.org/journals/bioengineering-and-biotechnology/articles/10.3389/fbioe.2025.1732804/full)
   - No topolectrical immunoassay was found.
2. Query: "\"non-Hermitian topological ohmmeter\" OR \"non-Hermitian topological sensor\" Hatano-Nelson circuit exponential sensitivity experiment". Results used:
   - [arXiv:2308.11367](https://arxiv.org/pdf/2308.11367)
   - [arXiv:2502.18563](https://arxiv.org/pdf/2502.18563)
   - [Enhanced sensitivity via non-Hermitian topology](https://www.nature.com/articles/s41377-024-01667-z)
3. Query: "conductometric lateral flow immunoassay silver enhancement gold nanoparticle interdigitated electrodes test line control line resistance ratio". Results used:
   - [Silver and gold enhancement review](https://www.researchgate.net/publication/284113074_Silver_and_Gold_enhancement_methods_for_lateral_flow_immunoassays)
   - [Comparison of enlargement techniques, PMC8301938](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8301938/)
   - All hits were optical readouts. No conductance-ratio strip was found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/topological-zero-mode-chain-reader-for-catalytically-metallized-neonatal-sepsis-immunostrips)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-topological-zero-mode-chain-reader-for-catalytically-metallized-neonatal-sepsis-immunostrips)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-topological-zero-mode-chain-reader-for-catalytically-metallized-neonatal-sepsis-immunostrips)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Topological-Zero-Mode-Chain-Reader-for-Catalytically-Metallized-Neonatal-Sepsis-Immunostrips.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Topological-Zero-Mode-Chain-Reader-for-Catalytically-Metallized-Neonat.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Topological-Zero-Mode-Chain-Reader-for-Catalytically-Metallized-Neon.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/ueBLbE-CuyioFURWUn6uiPUti47Xp8dITxCPKdC_VB0)
- [View Implementation Guide on Arweave](https://arweave.net/qzmmcmnzXs2aFxcQfrohCKVqq_oZXU89DUN774HPonI)

**Suggested Citation:**
> Unpatentable.org (2026). *Topological Zero-Mode Chain Reader for Catalytically Metallized Neonatal Sepsis Immunostrips.* Defensive Publication Series.
> https://unpatentable.org/innovation/topological-zero-mode-chain-reader-for-catalytically-metallized-neonatal-sepsis-immunostrips

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Diagnostics",
  "published": "2026-12-08",
  "arweave_main_tx": "ueBLbE-CuyioFURWUn6uiPUti47Xp8dITxCPKdC_VB0",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "qzmmcmnzXs2aFxcQfrohCKVqq_oZXU89DUN774HPonI",
  "value_unlocked": "$44B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
