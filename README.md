# Equal-Pitch Lenslet Pane Keeping Eye-Test Symbols the Same Size at Any Home Viewing Distance

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Diagnostics](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=diagnostics)

---

### Why We Invented This Technology
Docket: open problem #12280 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
Home acuity tests fail mainly because symbol size on the retina depends on an uncontrolled viewing distance. This design removes that dependence instead of measuring it. A free-standing pane of 12 mm lenslets sits one focal length in front of a photoplotted film. The film repeats a complete library of Landolt rings at exactly the lenslet pitch. Every lenslet therefore sends the same symbol in the same direction, at optical infinity. Moving the head changes which lenslet is used, but not symbol size or focus demand. An ordinary phone behind the film acts only as a coarse light that selects one symbol. The phone chooses and the film measures. The result is a low-cost, camera-checkable distance acuity test that exports to health records.

## Background & Prior Work
Clinics use ETDRS or Snellen charts at a fixed distance under controlled light. Phone apps draw symbols on the screen, so results depend on distance, pixel density and glare. A 40 cm test also presents 2.5 D of vergence, which can hide uncorrected myopia.

The closest prior art found is the [near-eye refractive tool](https://patents.google.com/patent/US8783871B2/en), which places lenslets or a back-illuminated picture one focal length from the optics and is held close to the eye. The [EyeQue virtual chart](https://patents.google.com/patent/US20190125179A1/en) shrinks an on-screen chart and re-images it at 20 feet in a binocular viewer. [Light field testers](https://patents.google.com/patent/US11500461B2/en) synthesize charts from pixels. Collimated charts and moiré magnifiers are also long known.

This design differs in combining a pupil-sized equal-pitch array viewed in free space, a lithographic symbol library in every cell, and a phone used only for addressing.

## Competitive Landscape & Strategic Edge
Competitors include printed home charts, distance-sensing phone apps, clip-on viewers, light-field refractors and clinic chart displays. Most try to measure or police the room using cameras, tape measures or fixed headgear. Their shared blind spot is treating the phone screen as the ruler. A typical phone pixel of about 0.058 mm spans 2 arcmin at 100 mm, too coarse for 20/20 detail of 1 arcmin. Here film supplies the resolution, focal length supplies the scale and the phone supplies only light. Phone models can change without redefining symbol size. Transport offers a useful precedent: airfield approach lights encode information by viewing angle, so a pilot needs no distance estimate to read them.

## Core Concept
**Inverted assumption.** Conventional testing fixes the observer and trusts the chart. This design frees the observer and makes the chart a function of angle alone. In phase-space terms, light leaving a normal chart varies with position. Light leaving this pane is ideally B(x,θ) = T(fθ mod p), where x is position on the pane, θ is ray direction, f is focal length, p is pitch and T is the film pattern. Because x is absent, positional disorder carries no information about symbol size. This is the entropy-management principle: random head position is not eliminated, but confined to a coordinate the test never reads. A symbol of height h subtends h/f at every distance.

**Optical stack, from the user inward:**
- **Lenslet plate:** PMMA, 60 × 120 mm, with square plano-convex lenslets at p = 12.000 mm, f = 100 mm and surface radius about 49 mm. The plate forms two 5 × 5 zones, fine and coarse. Each lenslet is wider than the eye's pupil, so pupil diffraction rather than lenslet diffraction limits resolution. Lens-centre error should be ≤5 µm, limiting doubling at a seam to 0.17 arcmin.
- **Film:** photoplotted at ≤2 µm edge accuracy, bonded to a PMMA carrier and placed 100 mm behind the lenslets. Its cell pitch matches the lenslet pitch within 1 part in 10,000. Matching plate materials keeps the two pitches expanding together. The layout is pre-inverted to offset image reversal.
- **Weak diffuser:** about 10° full width, touching the film. It blurs pixel structure over roughly 0.12–0.17 mm while preserving coarse addressing.
- **Phone:** face-up against the diffuser. A strip of touchscreen stays exposed for four arrow keys, and the front camera remains uncovered.

**Symbol library.** Height follows h = 0.1454 × 10^L mm, where L is logMAR. At L = 0, the ring is 145 µm high with a 29 µm gap.
- **Fine zone:** each cell holds 40 separately lit windows: ten levels from −0.3 to 0.6, in four orientations. Windows sit on a 1.7 mm grid. They are 0.9 mm wide up to L = 0.3 and 1.3 mm above that. Large windows are never adjacent, leaving opaque guards of at least 0.6 mm.
- **Coarse zone:** each cell holds 16 film windows for levels 0.7–1.0, plus a clear 7 × 7 mm area. There the phone directly draws rings from L = 1.1 to 1.6, whose gaps span at least six pixels. This extends testing to about 20/800.

**Addressing and failure behaviour.** To present a symbol, the phone lights the same window behind every cell in a zone. Registration uses four 0.1 mm slits in the rim. A one-pixel line sweeps beneath each slit in both directions, and the user taps at peak brightness. Averaging the two sweeps cancels reaction delay and recovers offset, rotation and pixel scale. The required tolerance is ±0.15 mm. For film symbols, misregistration clips or darkens the window but cannot resize the symbol. The user has a separate "no bright square" key, which distinguishes setup failure from failure to resolve the gap.

**Viewing range.** Each symbol repeats every p/f = 0.12 rad (6.9°). With pane width W at distance D, at least one full symbol is always visible if W/D ≥ p/f + s, where s is its angular width. This gives a usable range of about 0.25–0.40 m through L = 1.3, and up to about 0.33 m at L = 1.6. Farther away, a symbol may disappear until the head shifts, but it does not shrink. Within ±6° of the pane axis, estimated lenslet field error stays below about 0.2 D.

**Camera witness.** Any second phone, focused at infinity from about 0.20 m, photographs a repeated reference window. The film fixes h/p, so symbol angle equals (h/p) × measured repeat angle. The repeat is therefore a built-in ruler for the assembled unit, including focal-length error. A typical main camera at about 1 arcmin per pixel sees roughly 400 pixels between repeats, making a 1% check plausible after camera calibration. The same image checks contrast, blur and seam doubling. Exposure-locked images from characterized phones can also check luminance.

**Test algorithm:**
1. Record the eye tested and spectacle status. The front camera checks occlusion and ambient glare.
2. Set symbol background luminance to 120 cd/m², within an allowed 80–160 cd/m².
3. Start with a uniform prior from −0.3 to 1.6 logMAR.
4. Model P(correct) = 0.25 + (0.75 − λ)F, where F rises with symbol size, λ = 0.02 is the lapse rate and the initial spread is 0.1 logMAR.
5. Present the level with the greatest expected reduction in posterior entropy, with random orientation.
6. Stop when posterior entropy is ≤ −2.3 bits, equivalent to a standard deviation near 0.05 logMAR. Require at least 16 trials and allow at most 40.
7. If the limit is reached first, or repeated easy trials fail, report "not reliable" instead of a score.

The prior contains 0.93 bits of differential entropy, so the test must gain about 3.2 bits.

**Optional embodiment.** A sliding film carriage adds about 0.1 D per millimetre of travel. Moving the film 7.5 mm outward gives a brief fogging view that encourages relaxed accommodation before scoring at the zero stop. Wider travel could help separate refractive blur from disease, but angular size is no longer strictly distance-invariant away from zero. Such readings must not be scored as standard acuity.

## Physics & Logical Feasibility
The geometry follows from thin-lens imaging: a point at offset u in the focal plane leaves as a parallel bundle at angle u/f. Equal pitch makes neighbouring bundles agree. Residual pitch mismatch ε adds only ε/f diopters, or 0.001 D at 10⁻⁴. A 1% focal-length error changes the score by 0.004 logMAR. By comparison, a 20% distance error in an ordinary screen test changes it by 0.08–0.10.

The lenses do not concentrate radiance beyond the phone's output, so étendue is respected. A 400–500 cd/m² phone leaves margin for losses. In a 500 lux room, reflections should reduce contrast by under about 10%, or roughly 0.02 logMAR if acuity follows the square root of contrast (estimate). Direct sunlight is excluded. The method assumes relaxed accommodation and adequate occlusion.

## Implementation Readiness & Key Constraints
- **Months 0–6:** ray-trace tolerances, diamond-turn a small array, plot films and verify angle with a calibrated camera. Intent to participate must be registered by January 15, 2027.
- **Months 6–12:** mould full plates, qualify phones, and compare fixed and varied viewing distances.
- **Months 12–24:** run an ethics-approved agreement and repeatability study against ETDRS, supervised and unsupervised.

Proposed acceptance targets are mean bias within ±0.04 logMAR, 95% agreement limits within ±0.15, and no material distance effect from 0.25 to 0.40 m. Estimated spending is $3.4 million: optics and tooling $0.4 million, software and quality systems $0.9 million, clinical work $1.5 million, and regulatory work, operations and contingency $0.6 million. The hardest dependencies are lenslet centring, moulding shrinkage, seam contrast and varied phone dimensions.

## Utility & Purpose
The pane targets people who miss eye testing because of distance, cost, mobility or staff shortages. It lets a household, school, pharmacy or community worker perform a distance-equivalent test on a table, without a measured lane or a trained examiner. Because the image sits at infinity, uncorrected myopia remains detectable, unlike in many near-screen tests. Repeated results can flag change in people already diagnosed with macular, retinal or corneal disease. Coarse symbols keep people with severe low vision within the same scale. Large arrows and spoken prompts support independent use, while a helper can enter responses when touch is difficult. It does not diagnose the cause of reduced vision.

## Potential Applications & Impact
Clinics could lend panes between visits, trials could collect home endpoints, and screening programmes could use one pane across many phones. Results export as an HL7 FHIR Observation containing eye, correction status, logMAR, uncertainty, trial data, film lot and latest camera-witness result. Offline sites can store results or print a QR code.

As an enabling technology, the pane separates a visual stimulus's metrology from its display electronics. Other films could support contrast sensitivity, vernier or paediatric symbols, each needing its own validation. Longer term, research groups could share an open stimulus standard whose angular scale any calibrated camera can check. That would make home and clinic datasets easier to compare and reduce dependence on proprietary screens.

## Market/Adoption Feasibility (If Applicable)
At volume, the moulded plate, film, diffuser and folding light-tight body are estimated to cost $5–10; prototypes will cost far more. There are no batteries or custom electronics. Trust, the non-physics bottleneck, is addressed in the design. Each unit's geometry can be checked by photograph, so users need not trust the phone or room. Clinical agreement is then established for the design, instead of recertifying every location. Clinics can place a pane beside existing charts and compare paired readings before adoption. In the United States, visual acuity charts are listed at 21 CFR 886.1150 as Class I; whether this combination and its software qualify for exemption needs early FDA confirmation.

## Risk & Counterarguments
The visible pane may trigger "instrument myopia" in younger users, making them focus too near; fogging reduces but may not remove this. Bright windows in a dark surround differ from ETDRS charts and may introduce bias. Lenslet seams can lower contrast or double fine rings. Dirt, scratches and phone cases may disturb viewing, though clean-image checks can catch some faults. Camera checks confirm geometry, not honest responses or complete occlusion. A critic may call this a repeated collimator; its advantage must be shown by distance-tolerant measurements. False reassurance is the main ethical risk, so sudden vision loss or symptoms must trigger referral regardless of score. Images should be processed locally by default.

## Open Questions & Future Research Directions
Key questions include how much accommodation the visible lens borders induce by age, whether a luminous surround improves ETDRS agreement, and how often pupils straddling a seam affect thresholds below 0.0 logMAR. Agreement must be tested separately in macular disease, amblyopia, cataract and severe low vision, because isolated rings and letter rows need not agree. Researchers should compare random and hexagonal lenslet boundaries, crowding bars, eight-orientation rings and tolerance to spectacle tilt. Further work could validate child-friendly symbols, a separate near-vision pane, solar backlighting for sites without phones, and automated detection of worn or contaminated panes.

## Novelty Threshold Justification
**Medium Novelty.** Focal-plane lenslets, collimated targets and phone acuity tests are known individually. The closest reference, [US8783871B2](https://patents.google.com/patent/US8783871B2/en), already covers near-eye lenslets and back-illuminated pictures at infinity, so neither is claimed as new. What appears new is the coupled architecture: a free-space array of pupil-sized lenslets; a complete acuity library repeated at identical pitch; phone illumination that selects symbols without defining film-symbol size; and use of the repeat angle to verify each unit's scale. Together these produce a distance-invariant test whose addressing errors clip film symbols without resizing them. The three searches surfaced no disclosure of this combination. Only search excerpts were reviewed, so this is not a legal novelty opinion.

## References & Prior Art Checks
- [US8783871B2, Near Eye Tool for Refractive Assessment](https://patents.google.com/patent/US8783871B2/en)
- [US20190125179A1, Smart Phone Based Virtual Visual Charts](https://patents.google.com/patent/US20190125179A1/en)
- [US11500461B2, Light Field Vision-Based Testing](https://patents.google.com/patent/US11500461B2/en)
- [US20020114078A1, Microlens Image Reproduction](https://patents.google.com/patent/US20020114078A1/en)
- [View-Dependent Light-Field Display, Display Week 2020](https://ronaldazuma.com/papers/DisplayWeek2020_paper.pdf)
- From recall: ISO 8596; ETDRS charts; moiré magnifiers; 21 CFR 886.1150; HL7 FHIR.

**Prior art searched:**
1. "visual acuity test microlens array OR lenslet array optotype at optical infinity angular size independent of viewing distance integral imaging patent". Used: US8783871B2, US11500461B2, US20020114078A1.
2. "smartphone visual acuity test collimating lens attachment virtual image infinity optotype film mask backlit by phone display patent". Used: US20190125179A1, US8783871B2.
3. "light field display visual acuity measurement compact far-distance eye chart lens array eyebox head position tolerant". Used: Display Week 2020 paper, which uses pupil tracking to steer small viewing zones.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/equal-pitch-lenslet-pane-keeping-eye-test-symbols-the-same-size-at-any-home-viewing-distance)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-equal-pitch-lenslet-pane-keeping-eye-test-symbols-the-same-size-at-any-home-viewing-distance)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-equal-pitch-lenslet-pane-keeping-eye-test-symbols-the-same-size-at-any-home-viewing-distance)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Equal-Pitch-Lenslet-Pane-Keeping-Eye-Test-Symbols-the-Same-Size-at-Any-Home-Viewing-Distance.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Equal-Pitch-Lenslet-Pane-Keeping-Eye-Test-Symbols-the-Same-Size-at-Any.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Equal-Pitch-Lenslet-Pane-Keeping-Eye-Test-Symbols-the-Same-Size-at-A.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/sDAUGIlwVtFAA71K4NZ8j6Xdm-VZHi26rsxIE9biCbY)
- [View Implementation Guide on Arweave](https://arweave.net/WNf04IlL5ewZ1CC-J28a-2I8QHI3migUbjmnm0z0rZY)

**Suggested Citation:**
> Unpatentable.org (2026). *Equal-Pitch Lenslet Pane Keeping Eye-Test Symbols the Same Size at Any Home Viewing Distance.* Defensive Publication Series.
> https://unpatentable.org/innovation/equal-pitch-lenslet-pane-keeping-eye-test-symbols-the-same-size-at-any-home-viewing-distance

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Diagnostics",
  "published": "2026-12-26",
  "arweave_main_tx": "sDAUGIlwVtFAA71K4NZ8j6Xdm-VZHi26rsxIE9biCbY",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "WNf04IlL5ewZ1CC-J28a-2I8QHI3migUbjmnm0z0rZY",
  "value_unlocked": "$1.8B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
