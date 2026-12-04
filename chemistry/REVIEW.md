# Reagent chemistry: design review

**Date:** December 2026
**Reviewed:** the reagent chemistry design of July 2026 (methods summarised in [README.md](README.md); formulations held privately)
**Against:** the V0.2 hardware as published in this repository and the [wiki](https://github.com/reefmetrics/wavie-hardware/wiki)

This review checks the chemistry design against the hardware it has to run on, and lists what must be resolved or measured before the reagents are made. It does not repeat the design's own internal calculations, which were checked when the design was written; it looks for places where the design and the hardware disagree, and for assumptions that have not yet been measured.

## Summary

The methods are sound and well established: EDTA and acid titrations with photometric endpoints, hydrazine reduction with Griess colour for nitrate, and molybdenum blue for phosphate. The design fits Wavie's cell, valve and three-wavelength photometer, and every test stays within the 3.5 mL cell limit.

Five findings need action before the first reagent batch. Two are mismatches with the hardware as built (the green LED wavelength and the bottle size), one is an internal inconsistency (waste volume), and two are assumptions that only bench measurement can settle (common-line volume and pump precision). Separately, the use of hydrazine needs a product-safety and regulatory decision before the reagents are sold.

## Findings

| # | Finding | Severity | Action |
|---|---|---|---|
| 1 | **Green LED wavelength.** The design assumes a 540 nm LED for the nitrate (Griess) read. The LED fitted to the LED array is the OSRAM LT Q39G, 530 nm dominant and 525 nm peak. The Griess dye absorbs most strongly near 540 nm, so the fitted LED reads it on the short side of the peak, with lower sensitivity. The board silkscreen and the EasyEDA part value also still say 540. | High | Recalculate the low-range nitrate sensitivity and uncertainty for the fitted LED's spectrum, or select a green LED closer to 540 nm for the next LED array revision (the OSRAM part is also marked "not for new design"). Correct the 540 labels on the next revision. |
| 2 | **Bottle size.** The design is sized for 125 mL bottles (70 sets of tests per refill). The Beta Kit uses 150 mL bottles (US Plastic 66370). At the same 1.71 mL per set, plus the 3.0 mL calibration draw and 2.0 mL dead volume, a 150 mL bottle gives about 84 sets. | Medium | Re-size the refill cycle, the waste bottle and the waste-treatment dose for 150 mL bottles, or fill the 150 mL bottles to 125 mL. Make the firmware's bottle estimate use the chosen figure. |
| 3 | **Waste volume.** The design gives about 1.6 L of waste per refill cycle. That figure does not include the cell rinses (2 × 1.0 mL after each test) that the design itself requires. Counting reagents, samples, priming flushes and rinses, one set of tests sends about 32 mL to waste: about 2.2 L per 70-set cycle, or about 2.7 L per 84-set cycle. | Medium | Recalculate the waste per cycle, choose the waste bottle size, and re-check the treatment sachet. The acid and hydrazine amounts are unchanged by the rinses, but the bottle must hold the full volume with room for the treatment and the gas it releases. |
| 4 | **Common-line volume.** The 0.5 mL priming flush clears carry-over only if the shared line between the valve and the cell holds at most 0.10 mL. That volume has not been measured on the manifold, valve and tubing. Carry-over matters most for alkalinity, whose titrant is the weakest. | Medium | Measure the common-line volume on the V0.2 build. Add a carry-over check to the test plan: run alkalinity directly after phosphate on a standard and compare with a clean run. |
| 5 | **Pump precision.** The accuracy figures assume ±0.05 mL per dispense. The test plan's pump targets (coefficient of variation ≤1 % at 1 mL, ≤3 % at 0.1 mL) are tighter, so the real figures may be better, but neither has been measured on the V0.2 pump. | Medium | Run the pump repeatability test first, then recalculate the expected accuracy from the measured figure. |
| 6 | **Hydrazine in a consumer product.** The nitrate reductant is hydrazine sulfate, which is acutely toxic and a suspected carcinogen. The amount per bottle is small and the design treats the waste before disposal, but the reagent will be shipped to and handled by consumers, and the waste treatment depends on the user following it correctly. | High | Before sale: complete safety data sheets and labelling, confirm shipping classification and state requirements (for example California Proposition 65), and decide whether to evaluate a non-hydrazine reduction route for nitrate. Record the decision. |
| 7 | **Calibration standards.** The design calls for calibration against seawater-matrix standards at every refill (3.0 mL per line). Wavie's eight valve ports are all assigned (six reagents, sample, waste), so standards must be presented through the sample line. | Low | Define the calibration procedure: how the standard is presented on the sample line, the volume needed, and how the firmware guides the user. |
| 8 | **Optical path.** The design uses a 10.6 mm path; the published cuvette is 10.5 mm inside. | Low | No change to the chemistry: calibration absorbs a 1 % path difference. Use 10.5 mm in documentation. |
| 9 | **Time per set of tests.** The nitrate reduction holds for 20 minutes and phosphate develops for 15 minutes, on top of three titrations and the rinses. The full set will take on the order of an hour. | Low | Measure the duration on the V0.2 build and set the default schedule from it. |

## What has not been tested

The design has been checked by calculation only. No reagent has been made, and no test has been run on Wavie hardware. The only measured figure the design uses from the hardware is the pump calibration on a prototype (about 2,325 steps per mL). The first bench work for the chemistry should be, in order:

1. Pump repeatability and common-line volume on the V0.2 build (findings 4 and 5).
2. Photometer noise and drift at each LED (test plan section 4), which sets the phosphate low-end figure.
3. One reagent line at a time against reference seawater standards at low, typical and high values (test plan section 5), starting with alkalinity.

## Conclusion

The chemistry can proceed to the bench once findings 1 to 3 are resolved on paper. Findings 4, 5 and 9 are settled by the first V0.2 bench tests. Finding 6 is a product decision that should be made before the reagents are offered for sale.
